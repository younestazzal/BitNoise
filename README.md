# BitNoise
emphasizes bit-level corruption and recovery
Core source files live in [`files/`](files):
| File | Role |
| :--- | :--- |
| [`files/client1.py`](files/client1.py) | IoT sensor node: generates or prompts readings, computes control fields, sends framed packets |
| [`files/server.py`](files/server.py) | Noisy gateway: lets you pick an error method, corrupts `DATA` only, logs to `server_log.txt`, forwards to Client 2 |
| [`files/client2.py`](files/client2.py) | Monitoring center: recalculates all 3 algorithms and reports detection/correction results |
| [`files/algorithms.py`](files/algorithms.py) | Shared binary conversion, Even Parity, CRC-16 (`0x1021`), and Extended Hamming (SEC-DED) |
| [`files/error_injection.py`](files/error_injection.py) | Error-injection methods: No Error, Bit Flip, Character Substitution, Burst Error |
| [`files/protocol.py`](files/protocol.py) | 4-byte length-prefixed TCP framing, packet builder/parser, ASCII table renderer |
| [`files/run_tests.py`](files/run_tests.py) | Automated test suite (4 live TCP scenarios + 2,000-trial statistical benchmark) |
| [`files/requirements.txt`](files/requirements.txt) | No external dependencies (Python 3.8+ standard library only) |
---
## Error-Control Algorithms
1. **Even Parity Bit** — Sets the parity bit to `bits.count("1") % 2` so total `1`s (data + parity) is even. Detects any **odd** number of bit flips; misses **even** counts. No correction.
2. **CRC-16 (CCITT-FALSE)** — 16-bit shift register with polynomial `0x1021` and initial value `0xFFFF` (verified against `"123456789"` -> `0x29B1`). Detects single-bit, double-bit, and all burst errors up to 16 bits. No correction.
3. **Extended Hamming Code (SEC-DED)** — Places `r` check bits at power-of-two codeword positions (`r = 8` for 184 data bits) plus `1` overall parity bit (`9` bits total). Detects 1- and 2-bit errors and corrects single-bit errors via syndrome + overall parity. *(Limitation: 3+ bit errors can mimic a single-bit error and be mis-corrected.)*
---
## How to Run
No `pip install` is required. Requires **Python 3.8+** (on this Windows setup, use `python3.15`).
### Option 1: Automated Test Suite
```powershell
cd files
python3.15 run_tests.py
```
Useful options:
- `python3.15 run_tests.py --seed 7 --trials 5000` — custom RNG seed and trial count
- `python3.15 run_tests.py --base-port 6000` — use ports `6000`/`6001` if `5000`/`5001` are busy
- `python3.15 run_tests.py --skip-network` — run algorithm statistics only
Per-node transcripts are saved under `files/test_output/`.
### Option 2: Interactive 3-Terminal Mode
Open **three terminals** inside `files/` and start them **in this exact order**:
1. **Terminal 1 (Monitoring Center — start first):**
   ```powershell
   python3.15 client2.py
   ```
2. **Terminal 2 (Noisy Gateway — start second):**
   ```powershell
   python3.15 server.py
   ```
3. **Terminal 3 (Sensor Node — start third):**
   ```powershell
   python3.15 client1.py
   ```
In Terminal 3, choose `1` (random reading) or `2` (manual input, e.g., `28.5`, `65`, `42`). Then switch to Terminal 2 and pick an injection method (`1`–`5`) to forward the packet and inspect the report in Terminal 1.
