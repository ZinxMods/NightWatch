# NIGHTWATCH

**A clean, read-only system inspector for Windows 10 and 11.**

NIGHTWATCH gives you a quick view of your PC: CPU load, memory use, disk space, running processes, and common startup entries. Export a local JSON or TXT snapshot when you need to troubleshoot or share system information.

![NIGHTWATCH](https://placehold.co/1200x650/0b1020/75e0d1?text=NIGHTWATCH+%E2%80%94+System+Inspector)

## Features

- **Overview dashboard:** CPU, RAM, disk and device profile.
- **Process viewer:** process ID, name, user, status and memory use.
- **Startup inventory:** common Windows Run registry entries and Startup folders.
- **Report export:** JSON and plain-text reports.
- **Privacy-first:** no analytics, telemetry, network requests, or uploads.
- **Read-only:** never kills processes, disables startup entries, edits registry values, or changes system settings.

## Requirements

- Windows 10/11 recommended (overview and process list also work on macOS/Linux).
- Python 3.10 or newer.
- `psutil` (installed from `requirements.txt`).

## Run from source

```powershell
git clone https://github.com/YOUR-USERNAME/nightwatch.git
cd nightwatch
py -m pip install -r requirements.txt
py app.py
```

If `py` is unavailable, use `python` instead.

## Exporting a report

Click **Export report** and choose JSON or TXT. The report can contain your computer name, process names, usernames, installed software process names, and startup commands. Review it before sharing publicly.

## Safety notes

NIGHTWATCH is a system-inspection utility, not an antivirus. It does not determine whether a process is malicious and does not guarantee that a computer is safe. Process names and startup entries can be legitimate or suspicious depending on context. Do not remove items solely because they look unfamiliar.

The application is read-only by design. It does not request administrator privileges. Some system processes or startup entries may be hidden by Windows permissions.

## Tests

```powershell
py -m unittest discover -s tests -v
```

## Contributing

Issues and pull requests are welcome. Keep the app read-only, local-first, and transparent about what data is collected.

## License

MIT — see [LICENSE](LICENSE).
