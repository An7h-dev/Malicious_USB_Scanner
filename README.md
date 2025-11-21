# USB Malware Scanner (Windows)

Educational, defensive USB scanner for Windows. Monitors for newly mounted removable drives, scans files using hashing, signatures (ClamAV/YARA), and simple heuristics, logs results, and quarantines risky files. It never executes files.

## Safety
- Run in a Windows VM or sandbox.
- Do not execute quarantined files.

## Requirements
- Python `3.10+`
- Windows `10/11`
- Optional: ClamAV (`clamd` service or `clamscan` CLI), YARA.

Install Python dependencies:

```
pip install -r usb_malware_scanner/requirements.txt
```

## Quick Start
- Double‑click `Run-USB-Scanner.bat` to launch.
- Or run PowerShell: `powershell -ExecutionPolicy Bypass -File .\Launch-USB-Scanner.ps1`.
- Or run directly: `python usb_malware_scanner\usb_scan.py`.

The PowerShell launcher detects `usb_malware_scanner` automatically, activates `.venv` if present, and runs `usb_scan.py` (`Launch-USB-Scanner.ps1:40-43`). The batch file simply starts the launcher (`Run-USB-Scanner.bat:4-6`).

## Usage
Common CLI flags (run with `python usb_malware_scanner\usb_scan.py`):

```
--dry-run                    Simulate without copying/deleting
--quarantine-dir <path>      Set quarantine folder
--poll-interval <sec>        Change polling interval
--no-clam                    Disable ClamAV
--no-yara                    Disable YARA
--no-hash-check              Disable known good/bad hash checks
--delete                     Delete malicious originals after quarantine (dangerous)
--config <path>              YAML config path (default: config.yaml)
```

Examples:

```
python usb_malware_scanner\usb_scan.py --dry-run
python usb_malware_scanner\usb_scan.py --quarantine-dir C:\usb_quarantine
python usb_malware_scanner\usb_scan.py --poll-interval 3 --no-yara
```

## Configuration
- Edit `usb_malware_scanner\config.yaml` to change defaults.
- CLI flags override config values (`usb_malware_scanner/usb_scan.py:67-76`).

Key options:
- `poll_interval`: seconds between checks
- `quarantine_dir`: destination folder for copies
- `logs_file`: JSONL events file
- `use_clamav`, `use_yara`, `use_hash_db`: enable/disable scanners
- `size_limit_bytes`: optional per‑file size cap
- `skip_hidden_system`: skip hidden/system files
- `known_good_csv`, `known_bad_csv`: hash lists
- `rules_yara`: path to YARA rules

## How It Works
- Monitoring: Lists Windows removable drives, using `psutil.disk_partitions` and `GetDriveTypeW` to classify as removable (`usb_malware_scanner/scanner/monitor.py:19-29`). The main loop polls and reacts to newly seen drives (`usb_malware_scanner/usb_scan.py:109-118`).
- Scanning: For each new drive, iterates files, skipping special folders (`usb_malware_scanner/scanner/scanner.py:52-56` and `scanner.py:47-50`). Hidden/system entries can be skipped (`scanner.py:38-45`).
- Hashing: Computes SHA‑256 per file (`usb_malware_scanner/scanner/scanner.py:27-35`) and checks against known good/bad sets loaded from CSV (`scanner.py:59-75`, `scanner.py:152-158`).
- Signatures:
  - ClamAV via `clamd` when available; falls back to `clamscan` CLI (`usb_malware_scanner/scanner/scanner.py:237-261`). Detection adds reasons and score (`scanner.py:160-168`).
  - YARA rules compiled from `rules.yar` if available (`usb_malware_scanner/scanner/scanner.py:96-113, 170-178`).
- Heuristics:
  - Path‑based: executable extensions, double extensions, random names, `autorun.inf`, executables in root (`usb_malware_scanner/scanner/heuristics.py:44-68`). Applied in scanning (`scanner.py:181-185`).
  - Content‑based: simple regexes for suspicious script behaviors (PowerShell/VBS/JS) (`usb_malware_scanner/scanner/heuristics.py:71-78`) used when reading up to 200KB of text (`scanner.py:186-195`).
- Classification: Aggregated score → `clean`/`suspicious`/`malicious` (`usb_malware_scanner/scanner/heuristics.py:81-86`).
- Quarantine: Suspicious/malicious files are copied to `quarantine/` with a timestamped name (`usb_malware_scanner/scanner/quarantine.py:12-23`, used in `scanner.py:199-208`).
- Deletion Prompt: For `malicious` files, optionally remove the original after quarantine (`usb_malware_scanner/scanner/scanner.py:209-223`).
- Logging & Console: Each event is appended to JSONL (`usb_malware_scanner/scanner/logger.py:19-21`), and a colored summary is printed (`usb_malware_scanner/scanner/logger.py:34-45`).

## Auto‑Start (Optional)
Create a Windows scheduled task to start the scanner at user logon:

```
powershell -ExecutionPolicy Bypass -File .\Install-AutoStart.ps1
```

This registers a task that runs the launcher script at logon (`Install-AutoStart.ps1:17-26`).

## Testing
Run unit tests (heuristics and logger):

```
python -m pytest -q -C usb_malware_scanner
```

Key tests:
- Heuristic thresholds and detections (`usb_malware_scanner/tests/test_heuristics.py`).
- JSONL logging (`usb_malware_scanner/tests/test_logger.py`).

## EICAR Test (Safe Signature Validation)
To validate detection end‑to‑end, place the standard EICAR string in a file on a test USB. ClamAV should flag it if signatures are available. Do not execute the file.

EICAR string:

```
X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*
```

## Project Structure
- `usb_malware_scanner/usb_scan.py`: CLI entrypoint and polling loop.
- `usb_malware_scanner/scanner/monitor.py`: removable drive detection.
- `usb_malware_scanner/scanner/scanner.py`: file iteration and scanning pipeline.
- `usb_malware_scanner/scanner/heuristics.py`: path/content heuristics and classification.
- `usb_malware_scanner/scanner/quarantine.py`: quarantine copy logic.
- `usb_malware_scanner/scanner/logger.py`: JSONL logger and console formatting.
- `usb_malware_scanner/rules.yar`: example YARA rules.
- `usb_malware_scanner/config.yaml`: default configuration.
- `Launch-USB-Scanner.ps1`: PowerShell launcher with `.venv` activation.
- `Run-USB-Scanner.bat`: convenience wrapper to start the launcher.
- `Install-AutoStart.ps1`: registers a scheduled task to auto‑start at logon.

## Notes
- The scanner only copies suspicious/malicious files to quarantine by default. Deletion requires `--delete` and user confirmation.
- Hash lists `known_good.csv` and `known_bad.csv` are simple single‑column CSVs of SHA‑256 values.