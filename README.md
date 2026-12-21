# cmd_line_args

A small Python practice project for building command-line tools that look up quotes stored in a SQLite database.

## What it does

The repo loads a quotes dataset (`quotes.json` / `updated_quotes.json`, with quotes, authors and tags) into SQLite and lets you query it from the terminal in a few different ways:

| Script | What it shows |
| --- | --- |
| `add_id_to_quotes.py` | Adds an `id` to every quote in the JSON file and queries the JSON directly using `sys.argv` |
| `store_quotes.py`, `sqlite_quotes.py` | Create the `Author`, `Quote`, `Tag` and `Quote_Tag` tables and insert the data |
| `argparse_quotes.py` | Query CLI built with `argparse` |
| `click_quotes.py` | The same queries exposed as `click` commands |

You can look up a quote by id, list quotes by author or by tag, or search quote text.

## Tech stack

Python 3, `sqlite3`, `argparse`, `click`

## How to run

```bash
pip install click

# query the bundled database (updated_quotes.db)
python argparse_quotes.py --quote 1
python argparse_quotes.py --author "Albert Einstein"
python argparse_quotes.py --tag life
python argparse_quotes.py --search love
```

## Status

Learning exercise for working with command-line arguments and SQLite in Python.
