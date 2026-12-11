# Notes

Quick notes from trying PandasAI.

The notebook is committed without outputs. Results are written here and charts are in `docs/`.

## 1. Asking for data that isn't there

- Asked the first 1000 rows of the `users` table (`user_id`, `signup_date`, `country`,
  `device_type`):
  "What is the average revenue per user by month?"
- Got `MaliciousQueryError: Query uses unauthorized table: columns.`
- There's no revenue column. The model tried to use a table called `columns` (probably to
  look up the column names) and PandasAI blocked it.
- For the Slackbot: good that it stays inside the given tables, but "malicious" is the wrong
  message for a question the data can't answer. The bot should catch that and reply in
  plain words.

## 2. Sample vs full table

- The course loads the first 1000 rows (`LIMIT 1000`). On the full table 3 of 4 countries
  got a different "most popular device type".
- That's the setup and not PandasAI. But it answered both with the same confidence and
  didn't say it only saw a sample.
- For the Slackbot: load the full table and say which data the answer is based on.

## 3. Getting the chart out

- A chart comes back as a `ChartResponse` and not as a plain answer. It has no `.path`.
  The image is in `response.value`.
- `response.value` is usually a file path in `exports/`. But it can also be a `data:image`
  string. So the same kind of question can come back in two shapes.
- For the Slackbot: we need to be careful how we catch the image output. Check if the
  answer is a chart or text first. Then handle both a file path and a `data:image` string
  before sending it to Slack.

## 4. A chart that looks fine but is wrong

- "Signups per month, one line per device_type" (chart 2 in `experiments.ipynb`) ran
  without errors, but 2022-11 ends up after 2025-09 on the x-axis and lines jump back
  across the chart.
- Cause: months are plotted as text. One device had no signups in 2022-11, so that month
  was added to the axis last. Missing months weren't filled with 0.
- The stacked share chart (chart 3) did fill gaps with 0, so it's correct. Same model,
  different handling.
- For the Slackbot: a chart that runs isn't a correct chart. Show the code or the numbers
  with it, or check generated charts for things like missing periods.

Charts (on the 1000-row sample): [chart 1](docs/chart1_signups_per_month.png),
[chart 2](docs/chart2_signups_by_device.png), [chart 3](docs/chart3_device_share.png).

## 5. Semantic layer: better, not a guarantee

- Two questions on the full subscriptions table (30,747 rows): active subscriptions
  today and churn per paid plan. Compared three ways:
  - Reference: worked out by me in pandas, following my Week 2 rules.
  - Plain: PandasAI on the table as it is. It only gets the column names and types.
  - With rules: PandasAI on the same table, with rules from my Week 2 semantic layer added
    as column descriptions (`pai.create(columns=...)`).
- Reference:
  - Active: 8,374 paid (25,641 for all subscriptions).
  - Churn: 37.6% monthly and 6.4% annual.
- Plain:
  - Active: 27,028. It counted `status = 'active'` and my layer says never to use that.
  - Churn: 29.5% monthly and 5.2% annual, only from `status = 'expired'`.
- With rules:
  - Active: 8,340. It counted paid subscriptions only. That's how I count active subs in my
    own layer, so fair enough. But the question didn't say paid and it chose without saying so.
    The 34-row gap to the reference could be a date boundary on either side.
  - Churn: 39.4% monthly and 6.7% annual. It read `end_date` but also counted end dates
    after the last day of data (2026-09-24) as churned.
- For the Slackbot: the semantic layer fixed the obvious trap but isn't a guarantee.
  - An unclear question should get a question back ("all or paid?").
  - If the user doesn't know, use the established metric and say which one.
  - Known metrics should be defined in the semantic layer, with the work shown next to the
    answer.

## 6. More than one table: answered anyway

- Tables: `users` (one row per user, with `country`), `payments` (one row per payment, with
  `subscription_id` and `amount_usd`) and `subscriptions` (links each subscription to a
  user). `payments` has no `user_id`. It only links to users through `subscriptions`.
- Question: "What is the total revenue per country?" on the full tables. Compared three ways:
  - Reference: the correct join (payments -> subscriptions -> users).
  - Two tables: users and payments only, so there's no correct join.
  - Three tables: the same with subscriptions added.
- Two tables: the right answer was "these tables don't link". It joined `user_id` to
  `subscription_id` instead, without saying so. The answer looked right: same ranking and
  same overall total as the reference, each country within about 0.25%.
  - Close only by luck: `subscription_id` equals `user_id` for 88% of subscriptions. With
    other IDs the same join could be far off.
- Three tables: it found the right path and matched the reference exactly.
- For the Slackbot: a wrong join can look right.
  - Joins come from the semantic layer in both modes (verified and exploratory, see For
    later). It states which tables can be joined and how.
  - Exploratory questions can still pick what to count and how to group it, just not how
    to join tables.
  - If the tables it can join can't answer the question, the bot should say so.

## Reflection

PandasAI looked like a good tool for the Slackbot and with my semantic layer rules it even
picked a sensible path (only paid plans). The catch is that it doesn't say what it did and
it can still be wrong, so the bot has to make it show its work and confirm with the user.
The bot also needs different guard rails per mode, like a lighter set for verified
answers from the semantic layer and a stricter one for exploratory answers.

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
- Joins come from the semantic layer in both modes. Exploratory questions can pick what
  to count and how to group it, but not how to join tables (note 6).
- Feedback: a "not what I meant" or "looks wrong" button. Flagged answers get reviewed.
  Exploratory questions that keep coming back become defined metrics.
- A list of test questions with expected answers. Rerun it when the prompt, model or data
  changes.
