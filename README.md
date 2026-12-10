# Stock Portfolio Tracker

A terminal-based stock portfolio calculator built in Python as **Task 2** of the CodeAlpha Python Programming Internship.

You choose stocks and quantities, and the program calculates the value of each holding and your total investment in Indian Rupees (₹). You can then save the report as a `.txt` or `.csv` file.

> **Note:** Stock prices are hardcoded sample values for practice. They are **not** live market prices.

## Features

- Hardcoded price dictionary of 5 Indian stocks (RELIANCE, TCS, INFY, HDFCBANK, ITC)
- Case-insensitive stock names (`tcs` and `TCS` both work)
- Input validation: unknown stocks and non-positive or non-numeric quantities are rejected without crashing
- Buying the same stock twice merges into one row
- Neatly aligned summary table with the total investment
- Save the report as `.txt` or `.csv` (opens as a table in Excel)
- Saved files never overwrite each other (`stock_portfolio_1`, `stock_portfolio_2`, ...)
- Prints the full path of the saved file
- Clean exit on Ctrl+C / Ctrl+D (no traceback)

## Concepts used

dictionaries, functions, loops, input/output, string formatting, file handling (`open`, `with`), `csv` and `os` modules

## How to run

You need Python 3.6 or newer.

```bash
python stock_portfolio_tracker.py
```

## Sample output

```
AVAILABLE STOCKS
-----------------------------------
RELIANCE     ₹1,250.00
TCS          ₹3,500.00
INFY         ₹1,800.00
HDFCBANK     ₹1,700.00
ITC          ₹450.00
-----------------------------------

Enter stock name: reliance
Enter quantity: 10

Do you want to add another stock? (yes/no): y

Enter stock name: tcs
Enter quantity: 5

Do you want to add another stock? (yes/no): y

Enter stock name: itc
Enter quantity: 20

Do you want to add another stock? (yes/no): n

===============================================================
                    STOCK PORTFOLIO SUMMARY
===============================================================
STOCK            QUANTITY             PRICE               VALUE
---------------------------------------------------------------
RELIANCE               10         ₹1,250.00          ₹12,500.00
TCS                     5         ₹3,500.00          ₹17,500.00
ITC                    20           ₹450.00           ₹9,000.00
---------------------------------------------------------------
TOTAL INVESTMENT:                                    ₹39,000.00
===============================================================
```

## Project structure

```
CodeAlpha_StockPortfolioTracker/
├── stock_portfolio_tracker.py
└── README.md
```

## Author

Built by Aditi Jadhav during the CodeAlpha Python Programming Internship.
