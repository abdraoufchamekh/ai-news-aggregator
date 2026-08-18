# 📰 AI News Aggregator & Curator

[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)](https://www.python.org/)
[![Database: PostgreSQL](https://img.shields.io/badge/database-PostgreSQL%2017-blue.svg)](https://www.postgresql.org/)
[![LLM: Gemini 3.5 Flash](https://img.shields.io/badge/LLM-Gemini%203.5%20Flash-orange.svg)](https://deepmind.google/technologies/gemini/)
[![Orchestration: SQLAlchemy & Pydantic](https://img.shields.io/badge/Framework-SQLAlchemy%20%7C%20Pydantic-brightgreen.svg)](https://www.sqlalchemy.org/)

An automated, production-grade agentic pipeline that crawls, extracts, processes, summarizes, and curates technical AI updates from YouTube channels and top-tier AI corporate blogs (OpenAI, Anthropic). It leverages a multi-agent hierarchy powered by `gemini-3.5-flash` to score relevance against a customized developer profile, drafting and sending a personalized HTML email digest to your inbox.

---

## 🏗️ System Architecture

The following diagram illustrates the flow of data through the AI News Aggregator pipeline:

```mermaid
graph TD
    subgraph Sources [Data Ingestion]
        YT[YouTube Channels RSS]
        OA[OpenAI Blog RSS]
        AN[Anthropic Blog RSS]
    end

    subgraph Processing [Data Extraction & Parsing]
        YT_T[youtube-transcript-api<br/>Extract Transcripts]
        AN_D[Docling<br/>Convert HTML to Markdown]
    end

    subgraph DB [Storage]
        Postgres[(PostgreSQL DB<br/>SQLAlchemy ORM)]
    end

    subgraph LLM_Pipeline [Multi-Agent Curation]
        DA[1. Digest Agent<br/>gemini-3.5-flash<br/>Summarize Articles]
        CA[2. Curator Agent<br/>gemini-3.5-flash<br/>Score & Rank by Profile]
        EA[3. Email Agent<br/>gemini-3.5-flash<br/>Synthesize & Draft Intro]
    end

    subgraph Delivery [Output Dispatch]
        HTML[Generate HTML Newsletter]
        SMTP[Send Email via SMTP<br/>smtp.gmail.com]
    end

    YT -->|Fetch Metadata| YT_T
    OA -->|Insert Metadata| Postgres
    AN -->|Download HTML| AN_D

    YT_T -->|Save Transcript| Postgres
    AN_D -->|Save Markdown| Postgres

    Postgres -->|Retrieve Unprocessed| DA
    DA -->|Store Summary| Postgres
    Postgres -->|Retrieve Summaries| CA
    CA -->|Rank Articles| EA
    EA -->|Build Content| HTML
    HTML --> SMTP
```

---

## ⚡ Core Features

- **🌐 Multi-Source Ingestion**: Monitors YouTube channel uploads, OpenAI News, and Anthropic's blog feeds.
- **🎙️ Automated Video Transcription**: Fetches transcripts using `youtube-transcript-api` to capture full video contexts.
- **📄 Docling-powered HTML parsing**: Parses Anthropic blog pages and converts them directly into clean Markdown using Docling.
- **💾 Relational Storage**: Persists raw content, metadata, transcripts, and final digests in a PostgreSQL database using SQLAlchemy.
- **🧠 Multi-Agent AI Pipeline (Gemini)**:
  - **Digest Agent**: Condenses long articles and video transcripts into concise, takeaway-focused summaries.
  - **Curator Agent**: Ranks digests (from 0.0 to 10.0) based on a customized user profile containing your specific background, interests, and preferences.
  - **Email Agent**: Writes a personalized greeting, highlights main daily themes, and organizes top-ranked items.
- **📬 Automated Email Delivery**: Formats the agent outputs into a premium HTML email template and sends it using Gmail's SMTP server.

---

## 🛠️ Tech Stack

- **Language**: Python 3.12+
- **Database**: PostgreSQL 17, SQLAlchemy (ORM)
- **AI/LLM**: Gemini 3.5 Flash (via OpenAI SDK Compatibility Layer)
- **Data Gathering**: `feedparser`, `beautifulsoup4`, `youtube-transcript-api`
- **Parsing**: `docling` (document layout analysis/HTML-to-Markdown conversion)
- **Email Delivery**: SMTP via Python's built-in `smtplib` and `email` packages

---

## 📁 Project Structure

```
ai-news-aggregator/
├── app/
│   ├── agent/               # LLM agents (Curator, Digest, Email)
│   ├── database/            # SQLAlchemy database connection, models, and repositories
│   ├── profiles/            # User profile (interests, expertise level, preferences)
│   ├── scrapers/            # Scrapers for YouTube RSS, OpenAI RSS, and Anthropic feeds
│   ├── services/            # Pipeline workers (summarization, ranking, curation, email)
│   ├── config.py            # YouTube channels list configuration
│   ├── daily_runner.py      # Entry point for the full daily pipeline
│   ├── runner.py            # Orchestrator for data collection scrapers
│   └── example.env          # Template for environment configuration
├── docker/
│   └── docker-compose.yml   # PostgreSQL Docker container configuration
├── main.py                  # Pipeline CLI entry point
├── pyproject.toml           # Project dependencies and packaging settings
└── README.md                # System documentation
```

---

## 🚀 Getting Started

### 📋 Prerequisites

Ensure you have the following installed on your machine:
- **Python 3.12+**
- **Docker & Docker Compose** (for running PostgreSQL)
- **Gemini API Key** (or OpenAI API Key if using OpenAI models directly)
- **Gmail Account** (with an App Password enabled for sending emails)

### 💻 Step-by-Step Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/<your-username>/ai-news-aggregator.git
   cd ai-news-aggregator
   ```

2. **Set Up Python Environment**
   It is recommended to use `uv` for lightning-fast dependency management:
   ```bash
   # Install uv if you haven't already
   pip install uv

   # Create virtual environment and install dependencies
   uv venv
   uv pip install -e .
   ```
   *Alternatively, using standard virtualenv:*
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -e .
   ```

3. **Spin Up PostgreSQL Database**
   Start the PostgreSQL container in the background:
   ```bash
   docker compose -f docker/docker-compose.yml up -d
   ```

4. **Configure Environment Variables**
   Copy the example environment file and fill in your keys:
   ```bash
   cp app/example.env .env
   ```
   Open `.env` and fill in:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   MY_EMAIL=your_gmail_address@gmail.com
   APP_PASSWORD=your_gmail_app_password_here  # SMTP App Password, not main login password
   POSTGRES_USER=postgres
   POSTGRES_PASSWORD=postgres
   POSTGRES_DB=ai_news_aggregator
   POSTGRES_HOST=localhost
   POSTGRES_PORT=5432
   ```

5. **Initialize Database Tables**
   Run the schema setup script:
   ```bash
   python app/database/create_tables.py
   ```

---

## ⚙️ Configuration & Customization

### 1. User Profile Setup
You can personalize how the **Curator Agent** ranks stories. Open `app/profiles/user_profile.py` and modify `USER_PROFILE` with your background, specific interests, and preferences:

```python
USER_PROFILE = {
    "name": "Your Name",
    "title": "Your Job Title",
    "background": "Brief description of your expertise level and role...",
    "interests": [
        "Large Language Models (LLMs)",
        "AI agents and workflow orchestration",
        "RAG systems and vector databases",
        "MLOps and production scaling"
    ],
    "preferences": {
        "prefer_practical": True,
        "prefer_technical_depth": True,
        "prefer_research_breakthroughs": False,
        "avoid_marketing_hype": True
    },
    "expertise_level": "Advanced"
}
```

### 2. Adding YouTube Channels
To track different YouTube creators, add their Channel ID to `YOUTUBE_CHANNELS` in `app/config.py`:
```python
YOUTUBE_CHANNELS = [
    "UCawZsQWqfGSbCI5yjkdVkTA",  # Matthew Berman
    # Add more YouTube channel IDs here
]
```

---

## 🏃 Run the Pipeline

To run the pipeline manually, execute `main.py` from the root directory.

```bash
# Run the pipeline for the last 24 hours, sending top 10 articles
python main.py 24 10
```

### 📅 Command Arguments:
- `hours` (First argument, default: `24`): How far back in hours to search for news.
- `top_n` (Second argument, default: `10`): Max number of curated articles to include in the email.

```bash
# E.g., Retrieve news from the last 48 hours and send the top 5 articles
python main.py 48 5
```

---

## 🔬 Database Schema Details

The database holds four main tables:
1. **`youtube_videos`**: Stores video metadata (`video_id`, `title`, `url`, `channel_id`, `published_at`, `description`, `transcript`).
2. **`openai_articles`**: Stores scraped OpenAI articles (`guid`, `title`, `url`, `description`, `published_at`, `category`).
3. **`anthropic_articles`**: Stores Anthropic articles (`guid`, `title`, `url`, `description`, `published_at`, `category`, `markdown`).
4. **`digests`**: Stores the output of the Digest Agent (`id`, `article_type`, `article_id`, `url`, `title`, `summary`).

---

## ✉️ Sample Email Output

When the pipeline runs successfully, it generates a beautiful responsive email layout:

```text
Subject: Daily AI News Digest - August 17, 2026

Hey Abderraouf Chamekh, here is your daily digest of AI news for August 17, 2026.

Today's update highlights major research breakthroughs in Agentic Workflows and 
state-of-the-art open models, with high-signal technical content from YouTube, 
Anthropic, and OpenAI.

---
## LLM Agent Architectures in Production
A comprehensive breakdown of design patterns for state management, memory routing,
and tool usage in production LLM agents.
[Read more →](https://example.com/article-url)
---
```

---

## 📝 License

This project is licensed under the MIT License. Feel free to clone, modify, and use it for your own research and production needs!
