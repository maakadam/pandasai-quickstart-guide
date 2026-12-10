# Notes

Quick notes from trying PandasAI.

## 1. Asking for data that isn't there

- Asked the `users` table (1000 rows: `user_id`, `signup_date`, `country`, `device_type`):
  "What is the average revenue per user by month?"
- Got `MaliciousQueryError: Query uses unauthorized table: columns.`
- There's no revenue column. The model's first code failed, and on the retry it tried to
  look up the table's columns (probably `information_schema.columns`). PandasAI only lets
  generated SQL use the tables it was given, so it blocked the query.
- For the Slackbot: good that it stays inside the given tables, but "malicious" is the wrong
  message for a question the data can't answer. The bot should catch that and reply in
  plain words.

## 2. Sample vs full table

- Same question, "most popular device type per country": on the first 1000 rows (cell 12)
  and on the full table via `pai.create()` (cell 17). 3 of 4 countries got a different answer.
- PandasAI was right both times, for the data it got. The `LIMIT 1000` decides the answer.
- For the Slackbot: answer from the full table (or say it's a sample), not a quick preview.

## 3. Getting the chart out

- The course's chart cell only works by accident: `ChartResponse` has no `.path` in this
  version, so `hasattr(response, 'path')` is false and it falls back to `str(response)`.
  That returns the path, but also opens the chart in the system image viewer.
- The path is in `response.value` (it can also be a `data:image` string).
- For the Slackbot: use `response.value` to get the image file and send it to Slack.

## 4. A chart that looks fine but is wrong

- "Signups per month, one line per device_type" (experiments, chart 2) ran without errors,
  but 2022-11 ends up after 2025-09 on the x-axis and lines jump back across the chart.
- Cause: months are plotted as text, and one device had no signups in 2022-11, so that
  month was added to the axis last. Missing months weren't filled with 0.
- The stacked share chart (chart 3) did fill gaps with 0, so it's correct. Same model,
  different handling.
- For the Slackbot: a chart that runs isn't a correct chart. Show the code or the numbers
  with it, or check generated charts for things like missing periods.

Charts (on the 1000-row sample): [chart 1](docs/chart1_signups_per_month.png),
[chart 2](docs/chart2_signups_by_device.png), [chart 3](docs/chart3_device_share.png).

## 5. Where the SQL runs

- PandasAI doesn't send the data to the model. The model writes SQL plus pandas/matplotlib
  code, and PandasAI runs the SQL on the DataFrame under a hashed table name
  (`table_d7cd...`), in DuckDB syntax, not Postgres.
- That's also why note 1 failed: the hashed table is the only one the SQL may use.
