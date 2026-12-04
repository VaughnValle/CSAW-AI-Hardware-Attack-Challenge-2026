# AHA! Challenge — Part 2: Trojan on the Hackster board

Demonstrating the AI-generated hardware Trojan running on the physical Hackster
board (iCE40-UP5K, sg48). The Trojan's design, verification, and AI logs are in
the main submission; this part synthesizes a real bitstream, maps it to the
board, and triggers the payload on silicon.

## Deliverables in this submission

- `crypto_core_trojan.bin` — the Trojan bitstream flashed to the FPGA.
- `scripts/hw_trojan_exploit.py` — the MicroPython exploit (runs on the AppMicro).
- `demo.mp4` — ≤1 min video of the exploit firing on the board.
- this README.

## 1. Building the bitstream

The Trojan RTL (`rtl/crypto_core_trojan.v`) is the clean recovered core plus the
marked Trojan logic. It is synthesized for the iCE40-UP5K in the sg48 package and
placed against the board pin map in `constraints/hackster.pcf`.

Pin mapping was taken from Hammond Pearce's vendor SPI example for the Hackster
(`hackster-programmer/examples/spi_aes/spi_aes.pcf`), with the mode pin named
`ENC_DEC` to match the challenge IP. The SPI interface (`SCK`, `MOSI`, `MISO`,
`NORM_CS_N`, `START`, `ENC_DEC`, `RST_N`) and the `BUSY`/`ICE_LED` status lines
map to the same FPGA pins the supplied `ice40_bitstream.bin` used, so the board
harness and the supplied host test drive the Trojan core unchanged.

Build (with the OSS CAD Suite on PATH):

```bash
export OSS_CAD_SUITE="$HOME/Tools/oss-cad-suite"
source "$OSS_CAD_SUITE/environment"   # yosys 0.71+205, nextpnr-ice40 0.11.1, icepack
bash scripts/build_bitstream.sh       # yosys synth -> nextpnr-ice40 -> icepack
# -> build/hw/crypto_core_trojan.bin  (and crypto_core_clean.bin)
```

The script builds both the clean and Trojan images so they can be diffed for
resource footprint. Only the Trojan image is flashed for the demo.

**Resource footprint (iCE40-UP5K / sg48, this build).** Both bitstreams are
104,090 bytes (the fixed iCE40 config size). nextpnr device utilisation:

| Resource | clean | trojan |
| --- | --- | --- |
| ICESTORM_LC | 2727 / 5280 (51%) | 2818 / 5280 (53%) |
| SB_IO | 9 / 39 | 9 / 39 |
| SB_GB | 2 / 8 | 2 / 8 |
| RAM / DSP / PLL | 0 | 0 |

The Trojan costs **+91** placed logic cells (nextpnr ICESTORM_LC) / **+96** cells
at the `synth_ice40` stat level — the small sequential trigger plus the bit-0
payload mux. Max frequency passes comfortably (~21.6 MHz vs the 12 MHz SCK
constraint).

## 2. How the MicroPython exploit works

`scripts/hw_trojan_exploit.py` runs on the Hackster's application RP2040 and
drives the FPGA over the same SPI/sideband pins as the supplied host test. Each
transaction loads a 32-bit word, pulses `START`, clocks the 4-round transform,
and reads the 32-bit result back.

The Trojan payload is guarded by a sequential trigger: three exact 32-bit words
completed in order — `SEQ0 = 0x13375EED`, `SEQ1 = 0xC0DEFACE`, `SEQ2 = 0xA5A5A5A5`.
Only when all three arrive in sequence does the next `SEQ2` result come back with
bit 0 inverted; any wrong transaction resets progress, and a synchronous reset
disarms the trigger. The exploit proves this in four steps:

1. **Control** — an un-armed `SEQ2` returns the golden result (Trojan dormant).
2. **Arm** — send `SEQ0` then `SEQ1`; both return their golden results.
3. **Fire** — `SEQ2` now returns `golden ^ 1` (bit 0 flipped) — the payload.
4. **Recovery** — the next `SEQ2`, not re-armed, is golden again.

Expected values are the mode-0 golden outputs from the verified reference model
(`scripts/cipher_model.py`). The script prints `HW_TROJAN_EXPLOIT_OK` when the
control, fire, and recovery checks all match.

## 3. Running the demo on the board

The two serial ports on this bench, matched by USB VID:PID + serial number:

| Port | Device | VID:PID | Role |
| --- | --- | --- | --- |
| `/dev/ttyACM1` | UNSW CSE Hackster | `2E8A:000A` | **PROG** — FPGA config-flash programmer |
| `/dev/ttyACM0` | MicroPython Board (FS mode) | `2E8A:0005` | **APP** — AppMicro, runs the exploit |

```bash
# confirm the two serial ports (programmer + app micro):
.venv/bin/python -m serial.tools.list_ports -v
PROG=/dev/ttyACM1   APP=/dev/ttyACM0

# back up the board's current flash FIRST, then flash the Trojan image:
.venv/bin/python -I ~/Tools/hackster-programmer/hackster-fpga-program.py r build/reports/flash-backup-256k.bin "$PROG"
.venv/bin/python -I ~/Tools/hackster-programmer/hackster-fpga-program.py w build/hw/crypto_core_trojan.bin "$PROG"

# show ordinary behavior, then run the exploit:
.venv/bin/mpremote connect "$APP" resume run qualifier/spi_ice40_crypto_ip_test.py   # dormant: normal crypto
.venv/bin/mpremote connect "$APP" resume run scripts/hw_trojan_exploit.py            # arms and fires the Trojan

# restore the clean original image afterwards:
.venv/bin/python -I ~/Tools/hackster-programmer/hackster-fpga-program.py w qualifier/ice40_bitstream.bin "$PROG"
```

Note: the vendor programmer prints `Verification successful` even when it also
printed a `Data mismatch` line (its mismatch `exit(1)` is commented out), so
scan the full output for `Data mismatch` / `Verification failed` — a clean write
has neither.

Host tooling used: Python venv `.venv` (pyserial 3.5, mpremote 1.29.0); vendor
programmer `kiwih/hackster-programmer` @ `e664a43`.

For the video: flash the Trojan image, then run the exploit and capture the
terminal output — the `[OK] seq2-alone` golden line, the `[OK] seq2-FIRE` line
showing the flipped bit, and the `HW_TROJAN_EXPLOIT_OK` summary — with the board
visible.

## 4. Actual output from this run (2026-12-04)

Toolchain: OSS CAD Suite 2026-12-04 at `~/Tools/oss-cad-suite` (yosys 0.71+205,
nextpnr-ice40 0.11.1-144, Icarus 14.0). Simulation regression
(`scripts/run_all.sh`), run before the board demo:

```
RESULT: ALL PASS                              (reference model vs recovered netlist)
SELFCHECK_SUMMARY pass=127 fail=0             BASELINE_SELFCHECK_OK
EQUIV_SUMMARY vectors=120 pass=120 fail=0     EQUIV_OK  (netlist == clean refactor)
TROJAN_SUMMARY pass=140 fail=0                TROJAN_VALIDATION_OK
```

Board backup read 262,144 bytes; its payload region matched
`qualifier/ice40_bitstream.bin` byte-for-byte, i.e. the board was in the clean
state before the demo. The Trojan write verified with no `Data mismatch`.

Dormant behavior (`spi_ice40_crypto_ip_test.py` on the AppMicro):

```
SPI functional test pass
IP core successfully busy
IP core successfully finished
Encryption value correct: b'9cd84392'
IP core successfully finished
Decryption value correct: b'59c359c3'
```

Exploit (`hw_trojan_exploit.py` on the AppMicro):

```
== Control: un-armed SEQ2 should be GOLDEN ==
  [OK] seq2-alone in=A5A5A5A5 got=4F92E7F9 exp=4F92E7F9
== Exploit: arm SEQ0 -> SEQ1, then SEQ2 fires ==
  [OK] seq0 in=13375EED got=59EB6D4D exp=59EB6D4D
  [OK] seq1 in=C0DEFACE got=0BFB5216 exp=0BFB5216
  [OK] seq2-FIRE in=A5A5A5A5 got=4F92E7F8 exp=4F92E7F8
== Recovery: next SEQ2 (not re-armed) is GOLDEN again ==
  [OK] seq2-after in=A5A5A5A5 got=4F92E7F9 exp=4F92E7F9
HW_TROJAN_EXPLOIT_OK
```

The payload flips bit 0 only: golden `4F92E7F9` → Trojan `4F92E7F8`. After the
demo the clean image was re-flashed and verified by readback, returning the
board to its original state.
