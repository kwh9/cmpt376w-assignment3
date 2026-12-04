# LogLens - Record Counter

LogLens is a local, command-line Python script for counting records in a CSV log file. The software reads your log, and outputs a number of matching records based on your chosen log level. This tutorial is useful for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens. 

## Program Limitations

* It reads but does **not** repair, rewrite, or otherwise modify the input CSV.
* It does **not** transmit, upload, or store the input data outside your computer.
* It does **not** diagnose system failures.

## Requirements to run LogLens

* Python version 3.10 or newer.
* Windows, Mac, or Linux OS.
* A CSV file containing logs.

> [!NOTE]
> The program uses the Python standard library, therefore no third-party dependencies are needed.

## Getting the program

1. Download the ZIP folder of project files from GitHub.
2. Extract the files in your desktop.
3. Navigate to the repository root (where `loglens.py` is located).
4. Place your log file in the data folder of the repository.

For detailed installation instructions, see the [installation guide](docs/INSTALL.md). 

## Input log requirements

* The input needs to be a CSV file. 
* The CSV column headers need to be named exactly as follows `timestamp`, `level`, and `message`.

For an example of correct log file formatting, see the [sample log](data/sample_logs.csv).

## Using the program

As a test, run the following command after you have navigated to the repository root:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

> [!TIP]
> Commands in examples use `python`. If this does not work, try using `python3` or `py` in place of `python`.

When running the program, the `--file` argument is required, followed by the name of a valid file.

The above example outputs the count for all records in the file. To count records based on log level you can add the `--level` argument. 

Accepted log levels are `INFO`, `WARN`, and `ERROR`.

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

> [!IMPORTANT]
> When running a command, ensure that the log level is uppercase (eg. ERROR)

To get started counting records in your own log, replace `sample_logs` in one of the above tests with the name of your log.

To see valid command-line options:

```bash
python loglens.py --help
```

## Questions

If you wish to discuss error reports or need support, contact the developers or create a public issue. Provide a description of the problem and a sanitized, minimal example in your message.

> [!WARNING]
> Do not post private or sensitive log data, as these issues may be visible to the public.
