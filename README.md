# LogLens v1.0 - Rapid and Secure Record Counting

LogLens is a command-line Python script for counting the records in CSV log files. It runs fully locally, and does not modify files or transmit data in any way.

## System Requirements

LogLens has the following minimum requirements for all platforms:
- Python 3.10+


## Quick Start

For detailed instructions on obtaining the project files and running LogLens for the first time, see the [Setup Guide](http://github.com/stokelyd/CMPT376W-A3/blob/main/docs/INSTALL.md).


## Usage

Run the following commands from the repository root directory.

To count records with the `ERROR` log level in the included sample file, run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

To instead count *all* records, omit the `--level` argument:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

## Command-line arguments

| Argument | Optional | Description |
| :--- | :---: | :--- |
| --file FILE | No | Path to a CSV log file |
| --level {INFO, WARN, ERROR} | Yes | Limit to a specific log level |
| --help, -h | Yes | Show help |


## Input format

LogLens expects a CSV file with exactly the following headers:
- `timestamp`
- `level`
- `message`

Accepted log levels are:
- `INFO`
- `WARN`
- `ERROR`

A sample input file is included at [data/sample_logs.csv](http://github.com/stokelyd/CMPT376W-A3/blob/main/data/sample_logs.csv).


## Troubleshooting and Support

For help resolving common issues, see the [Setup Guide](https://github.com/stokelyd/CMPT376W-A3/blob/main/docs/INSTALL.md#troubleshooting).

For further support, please open an issue including a desciption of the problem, the command ran, and any error messages. Do *not* post private or sensative log data publically - if example data is required to reproduce the issue, provide a sanitized minimal example.
