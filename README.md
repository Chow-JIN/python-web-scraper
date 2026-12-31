# Python Web Scraper

## Overview

A Python web scraper that extracts quotes, authors,
and tags from a public website and saves the collected
data to a CSV file.

## Features

- Extract quotes, authors, and tags.
- Parse HTML using BeautifulSoup.
- Export collected data to a CSV file.
- Handle HTTP request errors.

## Technologies

- Python 3
- Requests
- BeautifulSoup4
- CSV

## Installation

Clone the repository:

```bash
git clone https://github.com/Chow-JIN/python-web-scraper.git
cd python-web-scraper
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the scraper:

```bash
python scraper.py
```

The extracted data will be saved to `output.csv`.

## Project Structure

```text
python-web-scraper/
├── scraper.py
├── requirements.txt
├── README.md
└── output.csv
```

## Target Website

https://quotes.toscrape.com/

## Contributing

1. Fork the repository.
2. Create a new feature branch.
3. Make and commit your changes.
4. Push your branch to GitHub.
5. Submit a pull request for review.
6. Wait for approval before merging.

## Responsible Scraping

Respect website terms of service, robots.txt,
and rate limits.

## Author

Shijin Zhou (Chow-JIN)
