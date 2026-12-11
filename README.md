# PandasAI quickstart: my experiments (Week 5, Lesson 1)

This is my copy of the course's PandasAI quickstart. I ran the course notebook and then
tried PandasAI on other tables and with different questions. The goal was to see what role
it could play in the Week 5 Slackbot.

The course README is further down and unchanged.

## Where to look

| File | What's in it |
| --- | --- |
| [`notes.md`](notes.md) | **Start here.** My findings (6 notes) and the reflection |
| [`experiments.ipynb`](experiments.ipynb) | My own experiments: charts, other tables and question phrasings |
| [`docs/`](docs/) | The three charts from note 4 |
| [`pandasai_quickstart_guide.ipynb`](pandasai_quickstart_guide.ipynb) | The course notebook (unchanged) |
| [`scripts/check_credentials.py`](scripts/check_credentials.py) | Checks that no password or API key gets committed |

Both notebooks are committed without outputs. The results are written up in `notes.md`.

## What I found (short version)

1. [Asking for data that isn't there](notes.md#1-asking-for-data-that-isnt-there):
   no revenue column, so it got blocked with a "malicious query" error. Wrong message for
   the user.
2. [Sample vs full table](notes.md#2-sample-vs-full-table): it answered from a 1000-row
   sample without saying so. The bot should say which data it used.
3. [Getting the chart out](notes.md#3-getting-the-chart-out): the image can come back as
   a file path or a `data:image` string. The bot needs to be careful how it catches it.
4. [A chart that looks fine but is wrong](notes.md#4-a-chart-that-looks-fine-but-is-wrong):
   months plotted as text ended up in the wrong order.
5. [Semantic layer: better, not a guarantee](notes.md#5-semantic-layer-better-not-a-guarantee):
   my Week 2 rules fixed the obvious trap (active subs went from 27,028 to 8,340). But it
   still picked "paid only" without saying so.
6. [More than one table: answered anyway](notes.md#6-more-than-one-table-answered-anyway):
   with two tables that don't link it guessed a join. The answer looked right but only by luck.

## Reflection

PandasAI looked like a good tool for the Slackbot and with my semantic layer rules it even
picked a sensible path (only paid plans). The catch is that it doesn't say what it did and
it can still be wrong, so the bot has to make it show its work and confirm with the user.
The bot also needs different guard rails per mode, like a lighter set for verified
answers from the semantic layer and a stricter one for exploratory answers.

More ideas for the bot are in [For later](notes.md#for-later-ideas-for-the-slackbot).

## Running it yourself

Setup is the same as in the course README below (Poetry and a `.env` with the OpenAI key
and the database details). Then open `experiments.ipynb` and run it top to bottom. After
the three setup cells the sections don't depend on each other. Section 2 has the Week 2 rules pasted in, so nothing
else is needed.

PandasAI creates `datasets/`, `exports/` and `pandasai.log` when it runs. They're
gitignored because `datasets/` holds the database password in plain text.

---

# PandasAI Introduction

An interactive guide for using PandasAI with SQL databases and the Semantic Layer. This project demonstrates how to analyze data through natural language using PandasAI, connecting directly to PostgreSQL databases and creating reusable semantic layer configurations.

## Setup

### Prerequisites

- **Python 3.10 or 3.11** (required - Python 3.12 not yet supported by pandasai-sql)
- **Poetry**
- **OpenAI API Key**

### Installation Steps

1. **Install Poetry** (if not already installed):
   
   **Windows (PowerShell)**:
   ```powershell
   (Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
   ```
   
   **macOS/Linux**:
   ```bash
   curl -sSL https://install.python-poetry.org | python3 -
   ```
   
   After installation, restart your terminal. If `poetry` command is not found:
   - **Windows**: Add `%APPDATA%\Python\Scripts` to your system PATH
   - **macOS/Linux**: Add `export PATH="$HOME/.local/bin:$PATH"` to your `~/.bashrc` or `~/.zshrc`

2. **Install dependencies**:
   ```bash
   poetry install
   ```
   
   This will install all dependencies with the exact versions specified in `poetry.lock`, ensuring consistency across all environments.

3. **Set up your environment variables**:
   
   **Windows**:
   ```powershell
   copy .env.example .env
   ```
   
   **macOS/Linux**:
   ```bash
   cp .env.example .env
   ```
   
   Then edit `.env` and add your credentials:
   ```
   OPENAI_API_KEY=sk-your-key-here
   DB_HOST=your-database-host
   DB_USER=your-username
   DB_PASS=your-password
   DB_NAME=your-database-name
   DB_PORT=5432
   ```

### Multiple Python Versions?

If you have multiple Python versions installed and want to use a specific one:

```bash
# Tell Poetry which Python to use
poetry env use python3.11  # or python3.10

# Then install dependencies
poetry install
```

Poetry will create a virtual environment with your chosen Python version.

## Usage

### Running the Notebook

1. Open `pandasai_quickstart_guide.ipynb` in Cursor
2. Select the Poetry kernel when prompted (look for `pandasai-introduction-xxxxx-py3.xx`)
3. Run cells sequentially using Shift+Enter

If necessary install the Jupyter extension for Cursor: https://cursor.dev/docs/extension/jupyter

## Project Structure

```
pandas-ai-introduction/
├── quickstart.ipynb         # Interactive tutorial notebook
├── datasets/                # Semantic layer configurations (auto-generated)
├── pyproject.toml          # Dependencies configuration
├── poetry.lock             # Locked dependency versions
├── .env.example            # Environment variables template
└── README.md               # This file
```

**Important**: The `poetry.lock` file is committed to ensure all users get identical, tested dependency versions.