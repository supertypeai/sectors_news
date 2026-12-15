# Code standard

Code that already exists keeps its own names unless you are rewriting it.

## Names

- No one-character names anywhere: variables, loop variables, lambda and callback arguments, generics.
- Name things for what they hold: `article`, `search`, `entry`, `ticker`. Not `x`, `i`, `e`, `t`, `df2`.
- API query parameters get full names: `question`, not `q`.

```python
# no
for a in articles:
    t = a["title"]

# yes
for article in articles:
    title = article["title"]
```

## Comments and docstrings

- No module docstring at the top of a file.
- A function docstring says why the function exists, not a line-by-line account of what it does.
- An inline comment says why the code is there. Leave it out if it only repeats the code.
- No semicolons in comments, docstrings or UI copy. They read as AI-written. Use two sentences, or a comma.
- A docstring never sits on one line. The opening `"""` and the closing `"""` each go on their own line, with the text between them.

```python
# no
def is_weekly_report(report: dict) -> bool:
    """Only the weekly report is read."""

# yes
def is_weekly_report(report: dict) -> bool:
    """
    The same list also carries monthly reports with a different layout,
    so only the weekly one is read
    """
```

```python
# no: says what the code does
# loop over the rows and skip the ones without a price
for row in rows:
    ...

# yes: says why
# Rows without a price come from delisted companies, so they are skipped
for row in rows:
    ...
```

## Layout of a line

- Keep lines short. Break with real newlines, not long lines.
- Every comprehension is multi-line, never one line.
- Long calls, tuples and lists break one argument per line.

```python
# no
names = [company["name"] for company in companies if company["listed"]]

# yes
names = [
    company["name"]
    for company in companies
    if company["listed"]
]

result = build_answer(
    question=question,
    stories=stories,
    news_until=news_until,
)

#no
try:
    response = requests.get(url, timeout=30)
    body = response.json()
    return parse_article(body)
except Exception:
    return None

#yes 
try:
    response = requests.get(url, timeout=30)
    body = response.json()
    return parse_article(body)

except Exception:
    return None
```

## Functions

- No nested functions, no closures inside functions. Lift them to module level and pass what they need.

## Imports

Three groups, in this order:

1. `from ... import` lines for the standard library and third-party packages
2. `from ... import` lines for the repo's own files and utils
3. plain `import x` lines

```python
from datetime import datetime
from requests import Session

from config.env import DATABASE_URL
from utils.dates import parse_date

import json
import logging
```

## Error handling

Use `try`/`except` only where something can actually fail and the code can do something useful about it: retry, skip one item, fall back, or log with context and re-raise. Do not wrap every function in it.

- Keep the `try` block small: only the line or lines that can fail, not the whole function.
- Catch the specific exception you expect (`requests.Timeout`, `KeyError`, `json.JSONDecodeError`), not bare `except:` or a blanket `except Exception`.
- Never swallow an error silently. No `except ...: pass` unless a comment says why ignoring it is safe.
- Let unexpected errors propagate. A crash with a traceback is easier to fix than a run that quietly produced nothing.
- `except Exception` belongs only at a real boundary, such as one item in a batch loop or the top of a scheduled job, and it must log what failed.

```python
# no: hides every bug, including typos, behind one return
def fetch_article(url):
    try:
        response = requests.get(url, timeout=30)
        body = response.json()
        return parse_article(body)
    except Exception:
        return None

# yes: only the network call and the parse can fail, each handled for a reason
def fetch_article(url: str) -> dict | None:
    try:
        response = requests.get(url, timeout=30)
        response.raise_for_status()

    except requests.RequestException as error:
        # One dead source should not stop the whole run
        LOGGER.warning("Fetch failed for %s: %s", url, error)
        return None

    try:
        body = response.json()

    except json.JSONDecodeError:
        LOGGER.warning("Non-JSON body from %s", url)
        return None

    return parse_article(body)
```

## Where code goes

The entry point runs the job as a list of numbered stages. Read top to bottom, it should show the steps and nothing else. Each step lives in its own file, and only small shared helpers go in `utils/`.

- **Entry point** (`cli.py`, or the scheduled job): reads its input, sets up logging, and runs the stages in order, passing results between them. No parsing, cleanup, request building or retry loops inline.
- **`pipeline/`**: one file per step, named for the step (`extract_data.py`, `table_rows.py`, `publish.py`). A step's own logic stays in its file. It does not move into `utils/`.
- **`utils/`**: helpers that are not a step and are shared or generic, grouped by topic (`run_report.py`, `run_output.py`, `supabase_helper.py`). Constants go in their own file.
- **An external source** (an API or site the job reads from) gets its own folder with the client in it, apart from the steps.

```
job_name/
    cli.py                  runs the stages
    source_name/api.py      talks to the external source
    pipeline/
        extract_data.py     step: download and parse
        table_rows.py       step: clean into table rows
        publish.py          step: write to the database
    utils/
        run_report.py       run summary
        run_output.py       files the run writes
```

```python
# no: the entry point does the work itself
def run(date: str):
    rows = []
    for source in SOURCES:
        response = requests.get(source["url"], timeout=30)
        for item in response.json()["items"]:
            name = item["name"].strip().lower()
            if name and item["date"] == date:
                rows.append({"name": name, "value": item["value"]})
    ...

# yes: the entry point runs the stages, each step is a call into pipeline/
with stage(1, 3, "LIST", LOGGER):
    reports = list_reports(
        session,
        start_date,
        end_date,
    )

with stage(2, 3, "PARSE", LOGGER):
    results = process_reports(session, reports)

with stage(3, 3, "UPSERT", LOGGER):
    write_rows(results, dry_run)
```

## Logging

Log per stage, the way `sectors_sg_my_data_updater` does (`institutional_flow/cli.py`, with `stage` and `setup_logging` in `future_analyst_report/utils/log_setup.py`). A run log should read as numbered stages, each with a header, a few outcome lines and its duration, then one summary at the end.

- Every module gets `LOGGER = logging.getLogger(__name__)`. No `print` for logging.
- Logging is set up once, in the entry point (`setup_logging()`), which also quiets noisy libraries like `httpx`, `urllib3` and `requests`.
- The entry point wraps each step in a numbered stage: `with stage(1, 4, "PARSE", LOGGER):`. It logs `=== [1/4] PARSE ===` at the start and `PARSE took 12s` at the end, and becomes a collapsible group in GitHub Actions.
- Every line inside a stage starts with the stage tag in brackets: `[List]`, `[Parse]`, `[Clean]`, `[Upsert]`.
- Log outcomes, not activity: one line per item or per stage with the counts (`[Parse] week of 2026-11-02: 12 sector rows, 40 stock rows`). Per-call detail goes to `DEBUG`.
- Use `%s` arguments, not f-strings: `LOGGER.info("[Upsert] %d rows written to %s", len(rows), table)`.
- Warnings and errors are collected during the run, and the run ends with one `RUN SUMMARY` block: counts per status, rows written, and how many warnings need a look.

```
09:12:01 INFO  === [1/4] LIST ===
09:12:03 INFO  [List] 9 reports on SGX
09:12:03 INFO  LIST took 2s
09:12:03 INFO  === [2/4] PARSE ===
09:12:05 INFO  [Parse] week of 2026-11-02: 12 sector rows, 40 stock rows
09:12:06 WARN  [Parse] week of 2026-11-09: layout changed, missing sheet
09:12:06 INFO  PARSE took 3s
...
09:12:09 INFO  RUN SUMMARY  2026-10-30 to 2026-11-30
    reports 9 | parsed 8 | failed 1
    warnings 1
```
