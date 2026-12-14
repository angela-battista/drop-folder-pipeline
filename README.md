# Drop-Folder Data Pipeline
A Python script checks a drop folder each time it is run. When a CSV file lands there, the script checks it, sorts it into processed or rejected folders, loads completed files into a SQLite database, and writes a log line for all steps. 

**Status:** Stages 1–7 complete. 

## How it works

1. **Extract:** Finds CSV files in drop folder and reads each one into pandas. 
2. **Validate:** Checks if file name is known; if the file contains rows; if the required columns are present.
3. **Clean:** Check & remove duplicates. Standardize data:
    - convert dates
    - fill missing customer IDs with 0
    - standardize region names
    - remove duplicate rows
4. **Load:** Cleaned tables are loaded into a SQLite database.
5. **Log and archive:** Writes a log file containing steps processed. Processed files are moved to processed folder.
 
## Folder structure

- `drop/` folder to check for new files before processing
- `processed/` folder that contains cleaned and processed files
- `rejected/` folder to contain rejected files and the reasons why they are rejected
- `logs/` folder for logs that show each step processed
- `sample_data/` folder that contains original data

## How to run it

    1. Download or clone this repository
    2. Install Python 3 and pandas (`pip install pandas`)
    2. Copy the CSV files from `sample_data/` folder into `drop/` folder
    3. In a terminal from the project folder, run `python pipeline.py`
    4. Check the results:
        - `pipeline.db` is the SQLite database with the cleaned tables
        - `logs/pipeline.log` shows what happened
        - Processed files move to `processed/`. Bad files move to `rejected/`, with a description


## What it rejects, and why

Files will be checked for the correct file name otherwise it will be rejected: FAILED: ['unknown file name']
Files will be checked if empty. If empty, it will be rejected as such and will not be processed: FAILED: ['file has no rows']
Files are validated for the correct columns and if the columns do not match, the file will be rejected: FAILED: ['missing columns']

## Decisions I made

- Files are checked for correct naming before processing, otherwise the file will be rejected.
- Empty files get rejected and are not processed.
- If columns headers are missing or incorrect, a file will not be processed.
- 25 orders contained a null customer ID. I decided to not delete them due to the fact that the order could be valid. Instead I set the customer number to 0 so they are flagged for review. A null customer number could indicate there is an error in the new customer creation process, or the online order system could allow for an order without being a customer.


## Limitations and what I'd improve

- Check each table with most current file before processing. Currently a file history is not created.
- Currently duplicate files are not checked

## About the data

All data is synthetic. I had Claude AI create the sample data for me
