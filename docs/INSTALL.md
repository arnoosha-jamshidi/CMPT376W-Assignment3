# LogLens installation and setup guide

This guide takes you from no LogLens files on your computer to a working first run. It also explains how to check your own log files and what to do when something goes wrong.

For an overview of what LogLens does and a summary of its options, see the [LogLens README](../README.md).

## Contents

1. [Before you begin](#before-you-begin)
2. [Step 1: Check your Python version](#step-1-check-your-python-version)
3. [Step 2: Get the LogLens files](#step-2-get-the-loglens-files)
4. [Step 3: Open the repository root in your terminal](#step-3-open-the-repository-root-in-your-terminal)
5. [Step 4: Run LogLens on the sample file](#step-4-run-loglens-on-the-sample-file)
6. [Step 5: Check your own log file](#step-5-check-your-own-log-file)
7. [Troubleshooting](#troubleshooting)
8. [Reporting a problem](#reporting-a-problem)

## Before you begin

You need:

- **Python 3.10 or newer.** You do not need `pip` or any other packages; LogLens uses only the Python standard library.
- **A terminal** that you can use to change folders and run commands.
- **A CSV log file** (optional for now). The repository includes a sample file, so you can test LogLens before using your own data.

LogLens runs entirely on your computer. It reads your CSV file but does not change it, and it does not upload or send your data anywhere. You do not need a network connection to run it, only to download the files in Step 2.

> **Note:** This guide uses the command `python`. On some computers, the Python command is `python3` or `py` instead. If `python` does not work in Step 1, try those, and use the one that works in every later step.

## Step 1: Check your Python version

Run:

```bash
python --version
```

The output should show `Python 3.10` or a later version (for example, `Python 3.12.4`). If the version is older than 3.10, or no Python command works, install Python 3.10 or newer before you continue.

## Step 2: Get the LogLens files

1. Open the LogLens repository page on GitHub.
2. Select the green **Code** button, then select **Download ZIP**.
3. Extract (unzip) the downloaded file. This creates a folder whose name ends in `-main`.

Remember where the extracted folder is saved. You will need its location in the next step.

If you use Git, you can instead clone the repository: select **Code**, copy the HTTPS URL, and run `git clone` followed by that URL.

## Step 3: Open the repository root in your terminal

The **repository root** is the top-level folder of the extracted files. It contains `loglens.py`, `README.md`, and the `data` and `docs` folders. You must run LogLens from this folder, because the example commands use paths relative to it.

1. Open your terminal.
2. Use `cd` to move into the extracted folder. Replace the example path with the real location of your folder:

   ```bash
   cd path/to/extracted-folder
   ```

3. List the contents of the folder and confirm that you can see `loglens.py`. If you see only one folder instead, `cd` into that folder; some unzip tools add an extra folder level.

## Step 4: Run LogLens on the sample file

Running the sample file first confirms that Python and LogLens work before you use your own data.

1. Count the `ERROR` records in the sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

2. Count all records by leaving out `--level`:

   ```bash
   python loglens.py --file data/sample_logs.csv
   ```

   Expected output:

   ```text
   Records matching ALL: 6
   ```

If you see these results, LogLens is set up correctly. If you see an error instead, go to [Troubleshooting](#troubleshooting).

## Step 5: Check your own log file

1. Make sure your CSV file's first row contains these column headers, spelled exactly as shown: `timestamp`, `level`, and `message`.
2. Make sure the values in the `level` column are `INFO`, `WARN`, or `ERROR`, in uppercase.
3. From the repository root, run LogLens with the path to your file. You can choose any one level, or leave out `--level` to count all records:

   ```bash
   python loglens.py --file path/to/your-log.csv --level WARN
   ```

Replace `path/to/your-log.csv` with the location of your file. The file does not need to be inside the repository. If the path contains spaces, put it in quotation marks.

LogLens prints one line, such as `Records matching WARN: 3`. Your CSV file is not changed.

To see all available options, run:

```bash
python loglens.py --help
```

## Troubleshooting

LogLens prints error messages that start with `loglens.py: error:`. Find the message you see in the table below.

| Error message or symptom | Likely cause | How to fix it |
| --- | --- | --- |
| `the following arguments are required: --file` | The command did not include `--file`. | Add `--file` before the path, for example `--file data/sample_logs.csv`. |
| `File not found: data/sample_logs.csv` (or your file's path) | The path is wrong, or the terminal is not in the repository root. | Check the spelling of the path. For the sample file, follow [Step 3](#step-3-open-the-repository-root-in-your-terminal) again to move into the repository root. |
| `argument --level: invalid choice: 'error'` | The level was not typed in uppercase, or is not a supported level. | Use exactly `INFO`, `WARN`, or `ERROR`. |
| `CSV must contain timestamp, level, and message columns` | The file's header row does not contain all three required column names. | Rename the headers in your file to `timestamp`, `level`, and `message`. |
| `Cannot read file: ...` | Your user account does not have permission to read the file. | Check the file's permissions, or copy it to a folder you can read. |
| The count is lower than expected | Some values in the `level` column are not uppercase (for example, `error`), so they do not match `--level`. | Make sure the level values in your file are `INFO`, `WARN`, or `ERROR`. |
| The terminal does not recognize `python`, or the version is older than 3.10 | Python uses a different command name on your computer, or the installed version is too old. | Try `python3` or `py`. If none shows Python 3.10 or newer, install a newer version (see [Step 1](#step-1-check-your-python-version)). |

## Reporting a problem

If the troubleshooting steps do not solve the problem, open an issue in the LogLens repository on GitHub.

> **Warning:** GitHub issues in a public repository can be read by anyone. Do not attach or paste your original log file. Logs can contain private or sensitive information, such as usernames, IP addresses, file paths, or customer data.

Include:

- The exact command you ran.
- The full error message or output.
- Your Python version (the output of `python --version`) and your operating system.
- If the problem depends on the file's contents, a **minimal, sanitized example**: a few rows that still cause the problem, with any private details replaced by placeholder values.
