# LogLens Setup Guide

LogLens is a standalone and platform-independent Python script that does not require installation or third-party dependencies. This guide explains how to obtain the project files and run LogLens for the first time.

## System Requirements

LogLens has the following minimum requirements for all platforms:
- Python 3.10+

## Obtain the project files

1. Navigate to the [project repository](https://github.com/stokelyd/CMPT376W-A3) on GitHub.
2. Select the green *Code* button, then *Download ZIP*.
3. Extract the downloaded archive to the desired location on your computer.

## Quickstart

In your terminal, navigate to the root of the repository:

```bash
cd "path/to/project"
```

Replace `"path/to/project"` with the actual path to the extracted project.

Now, the correct operation of LogLens can be verified by running:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

## Running LogLens with your own data

Copy a CSV file into the project directory. By convention we recommend storing these files in `data/`. This CSV file *must* be properly formatted as described in the [README](https://github.com/stokelyd/CMPT376W-A3/blob/main/README.md), with column headers named exactly `timestamp`, `level`, and `message` and log levels limited to `INFO`, `WARN`, and `ERROR`. A sample input file is included at [data/sample_logs.csv](http://github.com/stokelyd/CMPT376W-A3/blob/main/data/sample_logs.csv).

```bash
python loglens.py --file "path/to/your/log/file.csv"
```

For a full description of supported arguments and log levels, see the [ README](https://github.com/stokelyd/CMPT376W-A3/blob/main/README.md).

## Troubleshooting

| Problem | Solution |
| :--- | :--- |
| `File not found:` | Verify that the relative path to the CSV file is correct, and that your terminal is in the repository root. |
| `Cannot read file:` | Verify file permissions and relative path. |
| `command not found: python` | On some computers, the python launcher is `python3` or `py` instead of `python` as used in the examples. |

For further support, please open an issue as specified in the [README](https://github.com/stokelyd/CMPT376W-A3/blob/main/docs/INSTALL.md#troubleshooting).

