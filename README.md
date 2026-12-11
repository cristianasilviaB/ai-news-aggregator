# AI News Aggregator

An automated, end-to-end AI news aggregation and curation pipeline that scrapes the latest updates from **OpenAI**, **Anthropic**, and curated **YouTube** channels, processes and summarizes content using **Google Gemini**, ranks articles based on a customizable user profile, and delivers a personalized daily digest directly to your inbox.

---

## Features

- **Multi-Source Scraping**: Collects recent articles, research papers, and video updates from OpenAI, Anthropic, and YouTube RSS feeds.
- **Automated Content Extraction**:
  - Converts Anthropic web articles into clean Markdown using `docling`.
  - Fetches and parses YouTube video transcripts via `youtube-transcript-api`.
- **AI-Powered Summarization (`DigestAgent`)**: Uses **Google Gemini (`gemini-3.5-flash-lite`)** with structured outputs to generate concise titles and 2–3 sentence technical summaries.
- **Personalized Curation (`CuratorAgent`)**: Evaluates and ranks all digests against your personal engineering profile, interests, and technical depth preferences.
- **Automated Email Delivery (`EmailAgent`)**: Generates a tailored introduction and sends a cleanly formatted HTML/text newsletter via Gmail SMTP.
- **Cloud Automation**: Includes a **GitHub Actions** workflow with an ephemeral PostgreSQL service container for zero-maintenance daily delivery.

---

## Architecture & Project Structure

```text
ai-news-aggregator/
├── .github/
│   └── workflows/
│       └── daily_digest.yml       # Automated daily cron & manual dispatch workflow
├── app/
│   ├── agent/
│   │   ├── curator_agent.py       # Ranks digests by relevance to user profile
│   │   ├── digest_agent.py        # Summarizes raw content using Gemini
│   │   └── email_agent.py         # Generates newsletter intro and formats email
│   ├── database/
│   │   ├── connection.py          # SQLAlchemy engine & session management
│   │   ├── create_tables.py       # Database schema initialization
│   │   ├── models.py              # PostgreSQL ORM models (articles, digests)
│   │   └── repository.py          # Data access layer
│   ├── profiles/
│   │   └── user_profile.py        # Personalization profile (interests & preferences)
│   ├── scrapers/
│   │   ├── anthropic.py           # Anthropic news & research scraper
│   │   ├── openai.py              # OpenAI blog & index scraper
│   │   └── youtube.py             # YouTube channel RSS scraper
│   ├── services/
│   │   ├── process_anthropic.py   # Markdown extraction service
│   │   ├── process_curator.py     # Curation orchestration service
│   │   ├── process_digest.py      # Summarization service with rate-limit handling
│   │   ├── process_email.py       # Email dispatch service
│   │   └── process_youtube.py     # Transcript extraction service
│   ├── daily_runner.py            # End-to-end 5-step pipeline orchestrator
│   └── runner.py                  # Scraper runner
├── docker/
│   └── docker-compose.yml         # Local PostgreSQL container setup
├── main.py                        # CLI entry point
├── pyproject.toml                 # Project metadata & dependencies (managed by uv)
└── .env.example                   # Environment variable template
```

---

## Tech Stack

- **Language**: Python 3.12+
- **Package Manager**: [`uv`](https://docs.astral.sh/uv/)
- **LLM SDK**: Google GenAI SDK (`google-genai`) powered by `gemini-3.5-flash-lite`
- **Database**: PostgreSQL 16 + SQLAlchemy
- **Content Parsing**: `docling`, `youtube-transcript-api`, `feedparser`, `beautifulsoup4`
- **Containerization & CI/CD**: Docker, Docker Compose, GitHub Actions

---

##  Local Setup & Installation

### 1. Prerequisites
- Python 3.12+
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) installed
- Docker & Docker Compose
- A [Google AI Studio](https://aistudio.google.com/) API key
- A Gmail account with an [App Password](https://myaccount.google.com/apppasswords) enabled

### 2. Clone the Repository & Install Dependencies
```bash
git clone https://github.com/<your-username>/ai-news-aggregator.git
cd ai-news-aggregator
uv sync
```

### 3. Configure Environment Variables
Create a `.env` file in the project root:
```env
# PostgreSQL Configuration
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=ai_news_aggregator
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/ai_news_aggregator

# Google Gemini API
GEMINI_API_KEY=your_gemini_api_key_here

# Email Configuration (Gmail SMTP)
MY_EMAIL=your_email@gmail.com
APP_PASSWORD=your_16_char_gmail_app_password
```

### 4. Start PostgreSQL & Initialize Tables
```bash
docker compose -f docker/docker-compose.yml up -d
uv run python -m app.database.create_tables
```

---

## Usage

Run the full pipeline from the command line using `main.py`:

```bash
# Default run: looks back 24 hours and sends the top 10 ranked articles
uv run python main.py

# Custom run: looks back 168 hours (7 days) and sends the top 10 articles
uv run python main.py 168 10
```

### Customizing Your Feed
- **Interests & Ranking Criteria**: Edit `app/profiles/user_profile.py` to tailor the topics, expertise level, and preferences used by `CuratorAgent`.
- **YouTube Channels**: Update the channel IDs list in `app/scrapers/youtube.py` to follow your favorite AI creators.

---

##  Automated Daily Delivery (GitHub Actions)

The repository includes `.github/workflows/daily_digest.yml`, which runs automatically every day at **07:00 UTC** (`09:00 EET` / `10:00 EEST`) without requiring your local machine to be online.

### Setup Instructions:
1. Navigate to your repository on GitHub: **Settings** → **Secrets and variables** → **Actions**.
2. Add the following three **Repository Secrets**:
   - `GEMINI_API_KEY`
   - `MY_EMAIL`
   - `APP_PASSWORD`
3. To trigger a run manually at any time, go to the **Actions** tab → **Daily AI News Digest** → **Run workflow**, enter your desired lookback window in hours (e.g., `24` or `168`), and click **Run workflow**.