# CSV Cleaner

A browser-based CSV cleaning tool. Drop in a CSV and get a **cleaned CSV** back,
plus the equivalent **Python (pandas)** and **SQL** code for the same cleaning.

**Live site:** https://neko0530.github.io/csv-cleaner/

## Features
- Standardize column names to `snake_case`
- Trim whitespace from cells
- Drop empty rows and empty columns
- Remove duplicate rows
- Before/after preview + a summary of what changed
- Download or copy the cleaned CSV
- Auto-generated **Python** and **SQL** code matching the steps you chose

## Privacy
100% local — the whole thing runs in your browser. Your CSV is **never uploaded**,
there are **no accounts or API keys**, and the page has **no external dependencies**,
so it works fully offline. Just open `index.html`.

## Run locally
Download `index.html` and double-click it, or:
```bash
# optional: serve it locally
python -m http.server
```
