# News Aggregator — Streamlit Edition

A single-process news aggregator built with [Streamlit](https://streamlit.io/). It pulls the Hacker News front page and a set of curated RSS feeds, scores and de-duplicates the stories, and gives you a filterable, sortable, paginated reading view — all in one app.

## Features

- **Multiple sources**
  - Hacker News via the Algolia API
  - Curated RSS feeds across General, Technology, Sports, Entertainment, Business and Science
- **Smart ranking** — recency (time-decay) plus Hacker News points, normalized into a single score
- **De-duplication** by URL + title
- **Sidebar controls**
  - Category and news-source selection
  - Toggle Hacker News / RSS on or off
  - Title search, include/exclude keywords
  - Sort by score or newest, page size and page number
  - Auto-refresh every 60 seconds
- **Favorites** — save articles and export them
- **Data export** — download the current page as CSV or JSON
- **Caching** — results cached for 5 minutes (`st.cache_data`) to stay within API limits

## Project structure

```
.
├── requirements.txt              # Dependencies (repo root, used by Streamlit Cloud)
├── .devcontainer/                # VS Code / Codespaces dev container
└── news-streamlit/
    ├── streamlit_app.py          # The Streamlit application
    ├── requirements.txt          # Same dependencies (for the app folder / Docker)
    ├── Dockerfile                # Container image
    ├── docker-compose.yml        # App + Caddy reverse proxy
    ├── Caddyfile                 # Caddy config (auto HTTPS)
    └── README.md
```

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run news-streamlit/streamlit_app.py --server.port 8501
```

Open <http://localhost:8501>.

## Deploy on Streamlit Community Cloud

1. Push this repository to GitHub.
2. Go to <https://share.streamlit.io> and create a new app from the repo.
3. Set **Main file path** to `news-streamlit/streamlit_app.py`.
4. Deploy. Dependencies are read from `requirements.txt` at the repo root.

If you change dependencies after the first deploy, use **Manage app → Reboot app** so the environment is rebuilt.

## Run with Docker

The `Dockerfile` and `docker-compose.yml` live in `news-streamlit/`.

```bash
cd news-streamlit
docker compose up -d --build
```

This starts the app on port `8501` plus a [Caddy](https://caddyserver.com/) reverse proxy with automatic HTTPS. Before going live:

1. Point a DNS `A` record (e.g. `news.yourdomain.com`) at your server's IP.
2. Put that domain in `news-streamlit/Caddyfile`.
3. Run `docker compose up -d --build`.

The site is then served at `https://<your-domain>`.

## Configuration

- **Add or change feeds** — edit the `RSS_FEEDS` dictionary in `news-streamlit/streamlit_app.py` (each entry is `(display_name, feed_url)`).
- **Cache duration** — change `ttl=300` on the `@st.cache_data` decorators.
- **Ranking** — tune `time_decay_score` and `normalize_points` to adjust how recency and points are weighted.

## Tech stack

- [Streamlit](https://streamlit.io/) — UI
- [httpx](https://www.python-httpx.org/) — HTTP client
- [feedparser](https://feedparser.readthedocs.io/) — RSS/Atom parsing
- [pandas](https://pandas.pydata.org/) — export/data handling
- [streamlit-autorefresh](https://pypi.org/project/streamlit-autorefresh/) — periodic refresh
- [python-dateutil](https://dateutil.readthedocs.io/) — timezone handling
