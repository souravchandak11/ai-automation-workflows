# 📊 YouTube Audience Intelligence & Ideation Agent

## 🎯 Overview
This workflow acts as an automated YouTube Strategist. It routinely scrapes competitor channels, analyzes thumbnails using vision models, extracts psychological "power words" from viral titles, and reads audience comments to generate highly optimized, data-backed video concepts.

**Business Value:** Removes the guesswork from content creation. By aggregating data on what is already working in a specific niche, it guarantees that new content is tailored precisely to audience demands.

## 🛠️ The Tool Stack
* **Orchestration:** n8n
* **Data Extraction:** Apify (YouTube Scraper, YouTube Comments Scraper)
* **Vision & NLP:** OpenAI (`gpt-4o-latest` for image analysis), OpenRouter
* **Data Storage:** Google Sheets
* **Notifications:** Slack

## ⚙️ System Architecture & Workflow
1. **Targeting:** A web form trigger accepts 3 high-performing competitor channel URLs.
2. **Broad & Niche Scraping:** The system uses Apify to scrape recent, high-view videos from the specific channels and the broader niche.
3. **Title & Thumbnail Analysis:** * A LangChain agent analyzes successful titles to extract 1-3 psychological "power words" (e.g., "guaranteed", "zero effort").
    * OpenAI's `gpt-4o-latest` vision model analyzes the thumbnails to explain *why* they grab attention.
4. **Audience Sentiment:** The system scrapes recent comments and uses an AI agent to categorize them into three buckets: what the creator is doing well, what the audience dislikes, and what they are asking for next.
5. **AI Ideation:** A final "Creative Agent" synthesizes the power words, thumbnail insights, and comment sentiment to generate 3 unique, highly optimized video titles and thumbnail concepts.
6. **Reporting:** Data is logged into a Google Sheet and a Slack notification is sent alerting the team that the daily content audit and ideation phase is complete.
