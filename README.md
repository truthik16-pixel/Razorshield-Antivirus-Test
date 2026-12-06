# Razorshield Antivirus Test

Razorshield is a small, report-only heuristic scanner and assistant. It does
not remove or modify files and is not a replacement for a reputable antivirus
product. Its findings are heuristic indicators, not a malware verdict.

## Requirements

- Python 3.9 or newer on macOS or Windows.
- Install the optional speech and process-inspection dependencies:

```sh
python3 -m pip install -r "Razorshield Antivirus Backup/requirements.txt"
```

On Windows, use:

```powershell
py -m pip install -r "Razorshield Antivirus Backup\requirements.txt"
```

## Run the browser dashboard

On macOS:

```sh
python3 "Razorshield Antivirus Backup/Razorshield Backup"
```

If you are using the macOS system Python directly, replace `python3` with
`/usr/bin/python3`.

On Windows:

```powershell
py "Razorshield Antivirus Backup\Razorshield Backup"
```

The app serves its dashboard on a random localhost port and attempts to open
your default browser. Keep the terminal open while using it; press `Ctrl+C` in
that terminal to stop the app.

The dashboard offers a selected-file scan, a full scan of accessible local
drives, and a lightweight chatbot. A selected-file scan reads only the first
64 KB. Full scans may take a long time and can skip protected or inaccessible
items. Full scan reports are saved as `razorshield_scan_<timestamp>.json` in
the current working directory.

## Terminal mode

Add `--cli` to use the original terminal assistant:

```sh
python3 "Razorshield Antivirus Backup/Razorshield Backup" --cli
```

On Windows:

```powershell
py "Razorshield Antivirus Backup\Razorshield Backup" --cli
```
