# BPMBulletsStatistics-Tracker

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-b45309?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-2563eb?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-7c3aed?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0369a1?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

**BPMBulletsStatistics-Tracker** is a lightweight, cross‑platform utility designed to gather, aggregate, and visualize gameplay statistics from the popular rhythm game *BPM Bullets*. Whether you are a casual player wanting to track your progress or a competitive gamer looking to analyze performance metrics, this tool provides a comprehensive, user‑friendly experience. The repository contains a fully documented, open‑source implementation written in Python, with optional extensions for automated data uploads and advanced charting.

> **Important:** This project is strictly for legitimate use in personal statistics tracking and does not provide any means of modifying or tampering with game files.

---

## Overview

The core goal of BPMBulletsStatistics-Tracker is to:

- **Collect** raw gameplay data from the game's log files.
- **Parse** the logs into a structured format (JSON, CSV, SQLite).
- **Aggregate** statistics such as average BPM, highest score, accuracy percentages, and playtime distributions.
- **Visualize** the data through interactive plots and dashboards.
- **Export** results for sharing or archival purposes.

The tool is designed to be:

- **Modular** – each component (parsing, aggregation, visualization) can be used independently.
- **Extensible** – new metrics or output formats can be added with minimal effort.
- **Cross‑platform** – runs on Windows, macOS, and Linux with no special dependencies beyond Python 3.9+.

---

## Key Features

| Feature | Description | Status |
|---------|-------------|--------|
| **Real‑time Log Monitoring** | Continuously watches the game’s log directory and updates statistics as new plays finish. | ✅ |
| **Customizable Metric Set** | Users can enable/disable metrics such as `Combo`, `MissCount`, `Accuracy`, `BPMRange`, etc. | ✅ |
| **Multiple Output Formats** | Export statistics to JSON, CSV, or a lightweight SQLite database for later querying. | ✅ |
| **Interactive Dashboard** | Built with `plotly` and `dash`; offers draggable charts, filters, and hover tooltips. | ✅ |
| **Command‑Line Interface (CLI)** | Supports batch processing of log folders, dry‑run previews, and verbose logging. | ✅ |
| **Configuration File** | YAML‑based config (`config.yaml`) allows per‑user defaults and path overrides. | ✅ |
| **Unit Tests** | Comprehensive test suite (pytest) ensures reliability across edge cases. | ✅ |
| **CI/CD Pipeline** | Automated tests run on every push via GitHub Actions. | ✅ |
| **Documentation** | Detailed README, API docs, and inline comments. | ✅ |
| **License** | MIT – free to use, modify, and distribute. | ✅ |

---

## Configuration

The tracker uses a YAML configuration file (`config.yaml`) located in the project root. Below is a breakdown of each option and its default value.

```yaml
# config.yaml
# -------------------------

# Path to the directory containing the game's log files.
log_directory: "./logs"

# Output directory for aggregated results and visualizations.
output_directory: "./output"

# Enable or disable real‑time monitoring.
realtime: true

# List of metrics to calculate. Omit or set to [] to use defaults.
metrics:
 - average_bpm
 - highest_score
 - accuracy
 - combo
 - miss_count
 - playtime

# Output format: json, csv, or sqlite
output_format: "json"

# SQLite database name (used only if output_format is sqlite)
sqlite_db: "bpm_bullets_stats.db"

# Logging level: DEBUG, INFO, WARNING, ERROR
log_level: "INFO"

# Optional: specify a custom path to the Python interpreter (useful for virtualenvs)
python_path: null
```

**How to edit the configuration**

1. Open `config.yaml` in your preferred text editor.
2. Modify the paths or metrics as needed.
3. Save the file – changes are picked up immediately when the tool is restarted.

---

## Usage

Below are detailed instructions for installing, configuring, and running BPMBulletsStatistics-Tracker in various scenarios.

### 1. Installation

#### Prerequisites

- Python 3.9 or newer (tested on 3.10, 3.11).
- `pip` package manager.

```bash
# Clone the repository
git clone https://github.com/yourusername/BPMBulletsStatistics-Tracker.git
cd BPMBulletsStatistics-Tracker

# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

`requirements.txt` contains:

```
pyyaml==6.0
plotly==5.20.0
dash==2.16.0
pandas==2.2.0
numpy==1.26.4
pytest==8.1.1
```

### 2. Running the Tool

#### 2.1. Command‑Line Interface

The CLI is the most flexible way to process logs and generate reports.

```bash
# Basic usage: process all logs in the default directory
python bpm_tracker.py

# Process a specific folder
python bpm_tracker.py --log_dir "/path/to/logs"

# Disable real‑time monitoring (batch mode)
python bpm_tracker.py --realtime false

# Show available metrics
python bpm_tracker.py --metrics list

# Verbose output for debugging
python bpm_tracker.py --verbose
```

**Command‑Line Options**

| Flag | Description | Default |
|------|-------------|---------|
| `--log_dir` | Path to log folder | `config.yaml.log_directory` |
| `--output_dir` | Path for output files | `config.yaml.output_directory` |
| `--realtime` | Enable real‑time monitoring | `config.yaml.realtime` |
| `--metrics` | `list`, `add`, or `remove` metrics | `config.yaml.metrics` |
| `--format` | Output format (`json`, `csv`, `sqlite`) | `config.yaml.output_format` |
| `--verbose` | Show debug messages | `false` |

#### 2.2. Interactive Dashboard

After processing logs, an interactive dashboard is automatically launched if real‑time monitoring is enabled. If you prefer to launch it manually:

```bash
# Launch the dashboard
python dashboard.py
```

The dashboard opens in your default browser at `http://127.0.0.1:8050`. Use the sidebar to filter by date, song, or metric, and click on any chart point to reveal detailed data.

#### 2.3. Exporting Data

The tool supports multiple export formats:

- **JSON** – human‑readable, easily parsed by other scripts.
- **CSV** – compatible with spreadsheet applications.
- **SQLite** – allows SQL queries on large datasets.

The chosen format is determined by `output_format` in `config.yaml`. To override from the CLI:

```bash
python bpm_tracker.py --format csv
```

Exported files are placed in the `output_directory`. For SQLite, the database file is named according to `sqlite_db`.

---

## Troubleshooting

Below are common issues you may encounter, along with solutions.

### 1. No Data Processed

- **Symptom**: The output files are empty or the dashboard shows “No data”.
- **Causes**:
 - Log directory path is incorrect or empty.
 - Log files are not in the expected format (e.g., game update changed the log schema).
- **Fixes**:
 - Verify `log_directory` in `config.yaml` points to the correct folder.
 - Inspect a raw log file to confirm it contains lines starting with timestamps (`[HH:MM:SS]`).
 - If the log format has changed, open an issue and provide a sample log.

### 2. Dashboard Fails to Launch

- **Symptom**: Terminal prints “Error: Could not bind to port 8050”.
- **Causes**:
 - Port 8050 is occupied by another process.
 - Firewall blocks local connections.
- **Fixes**:
 - Change the port in `dashboard.py` by setting `app.run_server(port=8051)`.
 - Check for running instances of `python` that may already use the port and terminate them.

### 3. Performance Lag with Large Log Sets

- **Symptom**: The CLI freezes or consumes excessive memory.
- **Causes**:
 - Very large log files (hundreds of megabytes).
 - High‑frequency logging (many entries per second).
- **Fixes**:
 - Split logs into smaller chunks (e.g., per day) before processing.
 - Increase available memory or run on a 64‑bit system.
 - Use the `--metrics` flag to process only essential metrics.

### 4. Unexpected Metric Values

- **Symptom**: Aggregated metrics (e.g., average BPM) are far outside expected ranges.
- **Causes**:
 - Corrupted log entries.
 - Parsing logic misinterprets a new log field.
- **Fixes**:
 - Run the CLI with `--verbose` to inspect parsed values.
 - Validate log integrity manually or via a custom script.

---
