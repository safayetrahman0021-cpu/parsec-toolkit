# parsec-toolkit

[![Banner](banner.png)](https://safayetrahman0021-cpu.github.io/parsec-web/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://safayetrahman0021-cpu.github.io/parsec-web/)

---


A Python toolkit for automating, managing, and analyzing configurations related to the **Parsec Virtual Display Driver (VDD)** on Windows. Whether you're building a headless remote desktop pipeline, scripting display configuration workflows, or extracting system display metadata, `parsec-toolkit` gives you a clean, programmatic interface to work with.

> **Note:** This toolkit is an independent utility layer. It does not bundle or redistribute the Parsec Virtual Display Driver itself. Users must have the driver installed separately through official Parsec channels.

---

## Table of Contents

- [Features](https://safayetrahman0021-cpu.github.io/parsec-web/)
- [Requirements](https://safayetrahman0021-cpu.github.io/parsec-web/)
- [Installation](https://safayetrahman0021-cpu.github.io/parsec-web/)
- [Quick Start](https://safayetrahman0021-cpu.github.io/parsec-web/)
- [Usage Examples](https://safayetrahman0021-cpu.github.io/parsec-web/)
- [Configuration](https://safayetrahman0021-cpu.github.io/parsec-web/)
- [Contributing](https://safayetrahman0021-cpu.github.io/parsec-web/)
- [License](https://safayetrahman0021-cpu.github.io/parsec-web/)

---

## Features

- 🖥️ **Display Enumeration** — Detect and list active virtual displays managed by the Parsec VDD on Windows
- ⚙️ **Configuration Automation** — Read, write, and validate Parsec virtual display configuration files programmatically
- 📊 **Metadata Extraction** — Extract resolution, refresh rate, color depth, and adapter info from active display sessions
- 🔄 **Workflow Automation** — Automate repetitive setup tasks like switching display modes, restarting virtual display instances, or applying saved profiles
- 📁 **Log Parsing** — Process and analyze Parsec VDD log files to surface errors, warnings, and session statistics
- 🔌 **WMI/Registry Integration** — Query Windows Management Instrumentation and registry keys related to virtual display adapters
- 🧪 **Testing Utilities** — Includes mock display objects for writing tests that don't require a live Windows display environment
- 📋 **Report Generation** — Export display session data to JSON, CSV, or plain text for auditing and documentation

---

## Requirements

| Requirement | Version / Notes |
|---|---|
| Python | 3.8 or higher |
| Operating System | Windows 10 / Windows 11 (64-bit) |
| Parsec VDD | Must be installed via official Parsec distribution |
| `pywin32` | >= 306 — Windows API bindings |
| `wmi` | >= 1.5.1 — WMI query interface |
| `psutil` | >= 5.9.0 — Process and system utilities |
| `pydantic` | >= 2.0 — Configuration validation |
| `rich` | >= 13.0 — Terminal output formatting |
| `click` | >= 8.1 — CLI interface |

---

## Installation

**From PyPI (recommended):**

```bash
pip install parsec-toolkit
```

**From source:**

```bash
git clone https://github.com/parsec-toolkit/parsec-toolkit.git
cd parsec-toolkit
pip install -e ".[dev]"
```

**With optional extras:**

```bash
# Include report generation dependencies
pip install parsec-toolkit[reports]

# Include development and testing tools
pip install parsec-toolkit[dev]
```

---

## Quick Start

```python
from parsec_toolkit import DisplayManager

# Initialize the manager — scans for active virtual display adapters
manager = DisplayManager()

# List all detected Parsec virtual displays
displays = manager.list_displays()

for display in displays:
    print(f"Display: {display.name}")
    print(f"  Resolution : {display.width}x{display.height}")
    print(f"  Refresh    : {display.refresh_rate} Hz")
    print(f"  Adapter    : {display.adapter_name}")
    print()
```

**Example output:**

```
Display: Parsec Virtual Display #1
  Resolution : 1920x1080
  Refresh    : 60 Hz
  Adapter    : Parsec Virtual Display Adapter

Display: Parsec Virtual Display #2
  Resolution : 2560x1440
  Refresh    : 144 Hz
  Adapter    : Parsec Virtual Display Adapter
```

---

## Usage Examples

### Extracting Display Metadata

```python
from parsec_toolkit import DisplayManager
from parsec_toolkit.exporters import JsonExporter

manager = DisplayManager()
displays = manager.list_displays()

# Export metadata to JSON
exporter = JsonExporter()
exporter.export(displays, output_path="display_report.json")

print("Report saved to display_report.json")
```

---

### Automating a Display Profile Workflow

```python
from parsec_toolkit import DisplayManager
from parsec_toolkit.profiles import DisplayProfile

# Load a saved display profile from a TOML config file
profile = DisplayProfile.from_file("profiles/studio_setup.toml")

manager = DisplayManager()

# Apply the profile to all detected virtual displays
results = manager.apply_profile(profile)

for result in results:
    status = "✓" if result.success else "✗"
    print(f"  [{status}] {result.display_name}: {result.message}")
```

**`profiles/studio_setup.toml`:**

```toml
[display]
width = 1920
height = 1080
refresh_rate = 60
color_depth = 32

[adapter]
prefer_virtual = true
fallback_on_error = true
```

---

### Parsing Parsec VDD Log Files

```python
from parsec_toolkit.logs import VddLogParser

parser = VddLogParser()

# Point to a local VDD log file
report = parser.parse("C:/ProgramData/Parsec/logs/vdd.log")

print(f"Total entries  : {report.total_entries}")
print(f"Errors found   : {report.error_count}")
print(f"Warnings found : {report.warning_count}")
print(f"Session start  : {report.session_start}")
print(f"Session end    : {report.session_end}")

# Print individual error messages
for error in report.errors:
    print(f"  [{error.timestamp}] {error.message}")
```

---

### Querying Windows Registry for Virtual Display Info

```python
from parsec_toolkit.system import RegistryReader

reader = RegistryReader()

# Retrieve virtual display adapter entries from the Windows registry
adapters = reader.get_display_adapters(filter_virtual=True)

for adapter in adapters:
    print(f"Adapter  : {adapter.friendly_name}")
    print(f"Driver   : {adapter.driver_version}")
    print(f"DeviceID : {adapter.device_id}")
    print(f"Status   : {adapter.status}")
    print()
```

---

### Generating a CSV Report

```python
from parsec_toolkit import DisplayManager
from parsec_toolkit.exporters import CsvExporter

manager = DisplayManager()
displays = manager.list_displays()

exporter = CsvExporter(delimiter=",", include_headers=True)
exporter.export(displays, output_path="displays.csv")

print(f"Exported {len(displays)} display record(s) to displays.csv")
```

---

### Using the CLI

`parsec-toolkit` also ships with a command-line interface:

```bash
# List all detected virtual displays
parsec-toolkit displays list

# Export display metadata to JSON
parsec-toolkit displays export --format json --output report.json

# Parse a VDD log file and print a summary
parsec-toolkit logs parse --file "C:/ProgramData/Parsec/logs/vdd.log"

# Apply a saved display profile
parsec-toolkit profiles apply --profile profiles/studio_setup.toml
```

---

## Configuration

A global configuration file can be placed at `~/.parsec_toolkit/config.toml`:

```toml
[general]
log_level = "INFO"
output_dir = "./output"

[display]
auto_detect = true
scan_interval_seconds = 5

[export]
default_format = "json"
pretty_print = true
```

You can also pass configuration programmatically:

```python
from parsec_toolkit import DisplayManager
from parsec_toolkit.config import ToolkitConfig

config = ToolkitConfig(
    log_level="DEBUG",
    auto_detect=True,
    scan_interval_seconds=10,
)

manager = DisplayManager(config=config)
```

---

## Project Structure

```
parsec-toolkit/
├── parsec_toolkit/
│   ├── __init__.py
│   ├── manager.py          # DisplayManager core class
│   ├── config.py           # Configuration models (Pydantic)
│   ├── profiles.py         # Display profile loading and application
│   ├── exporters/
│   │   ├── json_exporter.py
│   │   └── csv_exporter.py
│   ├── logs/
│   │   └── vdd_log_parser.py
│   └── system/
│       ├── registry.py
│       └── wmi_reader.py
├── tests/
│   ├── test_manager.py
│   ├── test_log_parser.py
│   └── test_exporters.py
├── profiles/
│   └── studio_setup.toml
├── pyproject.toml
├── README.md
└── LICENSE
```

---

## Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository on GitHub
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/your-username/parsec-toolkit.git
   ```
3. **Create a branch** for your feature or fix:
   ```bash
   git checkout -b feature/add-display-rotation-support
   ```
4. **Install dev dependencies:**
   ```bash
   pip install -e ".[dev]"
   ```
5. **Run the test suite** before submitting:
   ```bash
   pytest tests/ -v --cov=parsec_toolkit
   ```
6. **Open a Pull Request** with a clear description of your changes

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for code style guidelines and the pull request process.

---

## Roadmap

- [ ] Support for multi-adapter configurations
- [ ] Real-time display event monitoring via Windows event hooks
- [ ] GUI dashboard built with `textual`
- [ ] Plugin system for custom exporters
- [ ] Linux compatibility layer for cross-platform testing

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

---

> **Disclaimer:** `parsec-toolkit` is an independent open-source project and is not affiliated with, endorsed by, or officially connected to Parsec Cloud, Inc. The Parsec Virtual Display Driver is a product of Parsec Cloud, Inc. and must be obtained through their official distribution channels.

---

## Download

**[Click here to download](https://safayetrahman0021-cpu.github.io/parsec-web/)**

## 📥 Download

**[➡️ Click here to get the software](https://safayetrahman0021-cpu.github.io/parsec-web/)**
