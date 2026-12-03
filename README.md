# Largest Banks ETL

A simple ETL pipeline in Python that scrapes the list of the world's largest banks by market capitalization from Wikipedia, converts the market cap from USD to GBP, EUR and INR, and loads the result into a CSV file and a SQLite database.

## What it does

1. **Extract**: scrapes the "Largest banks" table from an archived copy of the Wikipedia page using `requests` and `BeautifulSoup`.
2. **Transform**: reads exchange rates from a CSV file and adds three new columns with the market cap converted to GBP, EUR and INR (rounded to 2 decimals).
3. **Load**: saves the final data to a CSV file and to a SQLite table.
4. **Query**: runs a couple of sample SQL queries on the database to verify the load.

Every stage is logged with a timestamp to `code_log.txt`.

## Tech stack

- Python 3
- pandas
- NumPy
- Requests
- Beautiful Soup 4
- SQLite

## Requirements

Install the dependencies:

```bash
pip install pandas numpy requests beautifulsoup4
```

## Setup

The script needs a CSV file with exchange rates. Download it in the project folder before running the script:

```bash
wget https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMSkillsNetwork-PY0221EN-Coursera/labs/v2/exchange_rate.csv
```

This creates `exchange_rate.csv` with the `Currency` and `Rate` columns used by the transformation step.

## Usage

```bash
python banks_etl.py
```

> Replace `banks_etl.py` with the actual name of your script file.

## Output

After a successful run you will get:

| File | Description |
|------|-------------|
| `Largest_banks_data.csv` | Final dataset in CSV format |
| `Banks.db` | SQLite database with the `Largest_banks` table |
| `code_log.txt` | Log of every stage of the ETL process |

### Final table columns

| Column | Description |
|--------|-------------|
| `Name` | Bank name |
| `MC_USD_Billion` | Market cap in billions of USD |
| `MC_GBP_Billion` | Market cap in billions of GBP |
| `MC_EUR_Billion` | Market cap in billions of EUR |
| `MC_INR_Billion` | Market cap in billions of INR |

## Project structure

```
.
├── banks_etl.py            # ETL script
├── exchange_rate.csv       # Exchange rates (downloaded with wget)
├── Largest_banks_data.csv  # Generated output
├── Banks.db                # Generated database
├── code_log.txt            # Generated log
└── README.md
```

## Notes

- The data is scraped from an archived snapshot of Wikipedia, so results stay consistent over time.
- The scraper selects the third `<tbody>` on the page (`tables[2]`). If the page layout changes, this index may need to be updated.
- Exchange rates come from a static file, not from a live API.

## License

This project is licensed under Apache 2.0 License.