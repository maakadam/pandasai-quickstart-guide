# Notes

Quick notes from trying PandasAI.

The notebook is committed without outputs. Results are written here and charts are in `docs/`.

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

- A chart comes back as a `ChartResponse`. The file path is in `response.value` (it can
  also be a `data:image` string).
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

- PandasAI sends the model the table name, column names and descriptions, the size, and the
  first 5 rows, not the whole table. The model writes SQL plus pandas/matplotlib code, and
  PandasAI runs the SQL locally on the DataFrame under a hashed table name
  (`table_d7cd...`), in DuckDB syntax, not Postgres.
- That's also why note 1 failed: the hashed table is the only one the SQL may use.

## 6. Semantic layer: better, not right

- Same two questions on the full subscriptions table (30,747 rows): plain, and with rules
  from my Week 2 semantic layer as `pai.create(columns=...)` descriptions. Reference answers
  computed in pandas.
- Active today: plain 27,028 (counted `status = 'active'`, which my layer says never to
  use). With rules 8,340 (pandas: 8,374; a 34-row gap that could be a date boundary on
  either side): paid subscriptions only, which matches my established metric, so
  defensible. But the question didn't say paid, and it chose without saying so. All
  subscriptions would be 25,641.
- Churn per paid plan: correct monthly 37.6%, annual 6.4%. Plain 29.5% / 5.2% (only
  `status = 'expired'`). With rules 39.4% / 6.7% (read `end_date`, but also counted end
  dates after the last day of data, 2026-09-24, as churned).
- For the Slackbot: the semantic layer fixed the obvious trap but isn't a guarantee. An
  unclear question should get a question back ("all or paid?"); if the user doesn't know,
  use the established metric and say which one. Known metrics should follow a well-tracked
  path in the semantic layer, with the work shown next to the answer.

## Reflection

PandasAI looked like a good tool for the Slackbot and with my semantic layer rules it even
picked a sensible path (only paid plans). The catch is that it doesn't say what it did and
it can still be wrong, so the bot has to make it show its work and confirm with the user.
It also needs different guard rails per mode, like a lighter set for verified answers from
the semantic layer and a stricter one for exploratory answers.

## For later: ideas for the Slackbot

Not tested here, partly general practice and partly my own thinking.

- At least two modes, maybe more later. Well-tracked questions are covered by the semantic
  layer (its metrics and rules) and get labelled "verified". Everything else gets labelled
  "exploratory". Each mode has its own guard rails, lighter for verified and stricter for
  exploratory.
- The user might be a stakeholder with a business question and not a data person. So show
  the work in plain words first: what was counted, which filters and the data date (like
  "paid subscriptions active on 2026-09-24"). The code is one click away for whoever wants
  it (it's in `response.last_code_executed`).
- Unclear question: ask back and suggest a default, then confirm before answering.
- Feedback: a "not what I meant" or "looks wrong" button. Flagged answers get reviewed.
  Exploratory questions that keep coming back become defined metrics.
- A list of test questions with expected answers. Rerun it when the prompt, model or data
  changes.
