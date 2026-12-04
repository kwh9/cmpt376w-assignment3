# LogLens Installation Guide

These instructions are to help with installing LogLens on your desktop.

## Requirements to run LogLens

* Python version 3.10 or newer.
* Windows, Mac, or Linux OS.
* A CSV file containing logs.

> [!NOTE]
> The program uses the Python standard library, therefore no third-party dependencies are needed.

## Getting the program

1. Navigate to the LogLens page on the GitHub website. 
2. Look for the green button labeled [<> Code] and click [download ZIP] from the dropdown menu. 
3. Once the folder is downloaded onto your desktop, navigate to your file explorer and extract the files from the ZIP folder. 
4. In your terminal, navigate to the repository root. The repository root is the folder where `loglens.py` is located. 
5. Place your log file in the data folder of the repository.

Once these steps are complete, you should be ready to run commands.

## Running a check

To run a test, run the following command:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

To use the program on your own logs, replace sample_logs in the above test with your log filename.

For further information on using the program see [README.md](../README.md)

## Frequent problems and fixes

* If you see a "file not found" error, check to make sure the file is in the data folder of the repository.
* If you see an error regarding the CSV, make sure the column headers are named exactly `timestamp`, `level`, and `message`.
* If you see a "Python not found" error, try replacing `python` with `py` or `python3` when running your command.

## Questions

If you wish to discuss error reports or need support, contact the developers or create a public issue. Provide a description of the problem and a sanitized, minimal example in your message.

> [!WARNING]
> Do not post private or sensitive log data, as these issues may be visible to the public.
