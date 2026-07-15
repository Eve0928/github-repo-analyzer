# GitHub Repository Analyzer

This is a SQl-driven analysis of the **top 100 Python repositories on Github ** by stars, exploring various questions like: 

1. Does a repo's popularity ("stars") actually reflect how much it's used ("forks")? 
2. Which repository rely on single maintainer and could be at risk?
3. How fast does repos resolve issues?

## What This Does
1. Pulls repository, contributor, and issue data from the **GitHub REST API**
2. Loads it into a normalized **SQLite** database
3. Runs SQL queries (including window functions and CTEs) to surface insights about open-source project health

## Setup

```bash
# 1. Clone the repo
git clone <your-repo-url>
cd github-analyzer

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set up your GitHub token
cp .env.example .env
```

Then open `.env` and replace `your_token_here` with your own GitHub personal access token:
- Go to https://github.com/settings/tokens
- Generate a new **classic** token (no special scopes needed — this project only reads public data)
- Paste it into `.env`

```bash
# 4. Fetch the data (this will take a few minutes depending on NUM_REPOS)
python fetch_data.py

# 5. Run the analysis queries
sqlite3 github_data.db < queries.sql
```

You can also open `github_data.db` in a GUI tool like [DB Browser for SQLite](https://sqlitebrowser.org/) to explore interactively.

## Schema

- `repositories` — one row per repo (stars, forks, language, dates)
- `contributors` — unique GitHub usernames
- `repo_contributors` — many-to-many join table (which contributors worked on which repos, and how much)
- `issues` — issue-level data per repo (state, created/closed dates, comment counts)


## Key queries

| Query | What it answers |
|---|---|
| Fork-to-star ratio | Is a repo more "admired" or more "actively used"? |
| Growth rate (stars/month) | Which repos have grown fastest since creation? |
| Bus factor | Which repos depend heavily on a single contributor? |
| Repo age vs. stars | Which newer repos broke into the top 100 fastest (breakout projects)? |

Full query code with comments is in [`queries.sql`](./queries.sql).

## Known limitations (and why they're worth mentioning)

- **Growth rate is an average, not a trend.** The GitHub API only returns a repo's *current* star count — there's no historical time series available for free. This query approximates growth as "total stars ÷ months since creation," which doesn't tell you if a repo is trending up or down *right now*. A more accurate version would take periodic snapshots (e.g., running this script weekly and storing timestamped results) to build a real time series.
- **Dataset scope is limited by design.** This pulls the top 100 Python repos by star count rather than "all of GitHub," to stay within API rate limits and keep the analysis focused. You can change `SEARCH_QUERY` in `fetch_data.py` to any language/topic combination to analyze a different slice.

## Tech stack

- Python (`requests` for API calls, `python-dotenv` for config)
- SQLite (portable, zero-setup database)
- GitHub REST API

## Possible next steps

- Add a Streamlit dashboard for interactive exploration
- Track star counts over time with scheduled snapshots (real growth trend, not an average)
- Expand to compare multiple search queries/topics side by side
