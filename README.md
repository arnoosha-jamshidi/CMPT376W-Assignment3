# LogLens

LogLens is a command-line Python script that counts the records in a CSV log file, either all records or only those at one log level (`INFO`, `WARN`, or `ERROR`).

This README explains what LogLens does and how to run it. For step-by-step setup instructions and help with errors, see the [LogLens installation and setup guide](docs/INSTALL.md).

## Contents

- [Who this is for](#who-this-is-for)
- [What LogLens does and does not do](#what-loglens-does-and-does-not-do)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Command-line options](#command-line-options)
- [Input file format](#input-file-format)
- [Key files](#key-files)
- [Getting help](#getting-help)

## Who this is for

This documentation is written for computing students and new technical interns who have opened a terminal and worked with CSV files before, but have not used LogLens. You do not need to know anything about this repository in advance.

## What LogLens does and does not do

LogLens **does**:

- Read one CSV log file from your computer.
- Count every record, or only the records that match one log level.
- Print the count in the terminal.

LogLens **does not**:

- Change, repair, or rewrite your CSV file. It only reads it.
- Upload, send, or store your log data anywhere outside your computer.
- Diagnose system failures or explain why an error happened. It only counts records.

## Requirements

- **Python 3.10 or newer.** LogLens uses only the Python standard library, so you do not need `pip` or any other packages.
- **A terminal** (also called a command prompt or shell).
- **A CSV log file** with the columns described in [Input file format](#input-file-format). A sample file, `data/sample_logs.csv`, is included so you can try LogLens first.

## Quick start

These steps assume you already have the repository files on your computer. If you do not, or if any step fails, follow the [installation and setup guide](docs/INSTALL.md).

1. In your terminal, move into the **repository root**, the folder that contains `loglens.py`.
2. Count the `ERROR` records in the sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

3. Count all records by leaving out `--level`:

   ```bash
   python loglens.py --file data/sample_logs.csv
   ```

   Expected output:

   ```text
   Records matching ALL: 6
   ```

> **Note:** The examples use `python`. On some computers, the Python command is `python3` or `py` instead. Use whichever one starts Python 3.10 or newer on your computer.

## Command-line options

| Option | Required? | What it does | Example |
| --- | --- | --- | --- |
| `--file` | Yes | Path to the CSV log file to read. | `--file data/sample_logs.csv` |
| `--level` | No | Counts only records at this level. Must be `INFO`, `WARN`, or `ERROR`, in uppercase. If you leave it out, LogLens counts all records. | `--level WARN` |
| `--help` | No | Shows the available options and exits. | `python loglens.py --help` |

To check your own log file, replace the sample path with the path to your file:

```bash
python loglens.py --file path/to/your-log.csv --level ERROR
```

## Input file format

LogLens reads a CSV file whose first row contains these column headers, spelled exactly as shown:

| Column | Contains |
| --- | --- |
| `timestamp` | When the event happened |
| `level` | The log level: `INFO`, `WARN`, or `ERROR` (uppercase) |
| `message` | A description of the event |

If any of these headers is missing or spelled differently, LogLens stops and prints an error instead of a count.

Example (the first three rows of `data/sample_logs.csv`):

```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
```

## Key files

| Path | Description |
| --- | --- |
| `loglens.py` | The LogLens program |
| `data/sample_logs.csv` | Sample log file with six records, used in the examples |
| `docs/INSTALL.md` | [Installation and setup guide](docs/INSTALL.md), including troubleshooting |
| `docs/FACT_SHEET.md` | Verified facts about LogLens v1.0 |

## Getting help

- For setup problems and common error messages, see [Troubleshooting](docs/INSTALL.md#troubleshooting) in the installation guide.
- To see the available options, run `python loglens.py --help`.
- To report a problem, open an issue in this repository on GitHub. Follow the guidance in [Reporting a problem](docs/INSTALL.md#reporting-a-problem), and **do not post private or sensitive log data publicly**.
