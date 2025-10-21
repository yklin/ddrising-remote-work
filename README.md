# AAPL Historical Data Crawler

A Python web crawler that fetches historical stock data for Apple Inc. (AAPL) from investing.com and exports it to JSON format.

## Features

- Fetch AAPL historical stock data (date, open, close, high, low, volume, change percentage)
- Customizable date range
- JSON output format
- Simple command-line interface

## Prerequisites

- Python 3.x
- pip package manager

## Installation

1. Clone this repository or download the files

2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

### Basic Usage

Run with default settings (last 10 days):

```bash
python web-crawler.py
```

This will create an `output.json` file with the data.

### Custom Date Range

Specify start and end dates:

```bash
python web-crawler.py -s "2021/09/01" -e "2021/09/30"
```

### Custom Output File

Specify a custom output file:

```bash
python web-crawler.py -o my_data.json
```

### All Options Combined

```bash
python web-crawler.py -s "2021/09/01" -e "2021/09/30" -o september_data.json
```

## Command-Line Arguments

```
usage: web-crawler.py [-h] [-s START] [-e END] [-o OUTPUT]

AAPL crawler

optional arguments:
  -h, --help            show this help message and exit
  -s START, --start START
                        start date: default: 10 days ago
  -e END, --end END     end date, default: today
  -o OUTPUT, --output OUTPUT
                        output file (default: output.json)
```

## Output Format

The crawler outputs a JSON array with the following fields for each trading day:

```json
[
  {
    "日期": "2021/09/21",
    "收盘": "143.50",
    "开盘": "143.80",
    "高": "144.84",
    "低": "143.10",
    "交易量": "123.45M",
    "涨跌幅": "1.23%"
  }
]
```

Field meanings (Chinese):
- 日期 (Date)
- 收盘 (Close)
- 开盘 (Open)
- 高 (High)
- 低 (Low)
- 交易量 (Volume)
- 涨跌幅 (Change %)

## Data Source

Data is fetched from: https://cn.investing.com/equities/apple-computer-inc-historical-data
