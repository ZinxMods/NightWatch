# NIGHTWATCH

**A free, open-source Windows system inspector.**

NIGHTWATCH is a privacy-focused desktop application designed to help you understand what's happening inside your PC through a clean, modern dark interface.

## Features

- **CPU Monitoring** - View CPU usage and core information.
- **Memory Monitoring** - Check RAM usage and availability.
- **Disk Monitoring** - View disk space, used storage and available space.
- **Process Inspector** - Browse running processes, memory usage, PIDs and users.
- **Startup Inventory** - View common Windows startup applications and entries.
- **Report Exporting** - Generate detailed JSON and TXT system reports.
- **Privacy Focused** - No telemetry, analytics or data uploads.
- **Read Only** - Does not terminate processes, modify registry settings or change system configuration.

## Screenshots

Add screenshots of NIGHTWATCH here.

## Requirements

- Windows 10 or Windows 11
- Python 3.10 or newer
- Internet connection for initial dependency installation

## Installation

1. Download or clone this repository.
2. Extract the project files.
3. Open Command Prompt inside the project folder.
4. Install the required dependency:

```bash
py -m pip install -r requirements.txt
```

5. Launch NIGHTWATCH:

```bash
py app.py
```

## Exporting Reports

NIGHTWATCH supports two report formats:

- JSON
- TXT

Click the Export Report button inside the application to generate a report.

Review reports before sharing them because they may contain computer names, usernames, process names and startup commands.

## Privacy and Security

NIGHTWATCH is designed to operate locally on your computer.

- No telemetry.
- No tracking.
- No automatic uploads.
- No unnecessary background services.
- No administrator privileges required.

NIGHTWATCH is a system inspection utility, not an antivirus. It does not guarantee that processes or files are safe.

## Running Tests

Run the automated tests with:

```bash
py -m unittest discover -s tests -v
```

## Contributing

Contributions, suggestions, bug reports and improvements are welcome.

Feel free to fork this repository, make improvements and submit pull requests.

## License

NIGHTWATCH is released under the MIT License.

See the LICENSE file for more information.

---

**NIGHTWATCH**

*Know what's happening inside your PC.*
