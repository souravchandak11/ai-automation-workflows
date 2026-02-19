# 🚀 Automated B2B Lead Generation & Outreach Pipeline

## 🎯 Overview
This n8n workflow operates as an automated outbound revenue engine. It scrapes high-value leads from Apollo.io, qualifies them, manages them in a CRM, and generates highly personalized cold outreach emails using AI. 

**Business Value:** Automates the entire top-of-funnel lead generation process, saving 15+ hours a week in manual prospecting while dramatically increasing open rates through AI personalization.

## 🛠️ The Tool Stack
* **Orchestration:** n8n
* **Data Scraping:** Apify (Apollo.io Scraper)
* **AI & Reasoning:** LangChain, OpenAI (`gpt-4.1-mini`)
* **Database/CRM:** Google Sheets

## ⚙️ System Architecture & Workflow
1. **Lead Sourcing:** Triggered manually or on a schedule, the workflow queries an Apify Apollo.io scraper using specific industry and seniority keywords.
2. **Data Filtering:** n8n filters out any leads missing email addresses and removes duplicates to ensure high data hygiene.
3. **CRM Logging:** The clean lead data (Name, Title, Company, Industry, Size) is appended to a Google Sheets CRM.
4. **AI Personalization:** A scheduled trigger pulls pending leads from the CRM and passes their data to a LangChain agent powered by GPT-4.1-mini.
5. **Dynamic Copywriting:** The AI agent crafts a strict 130-word cold email. It writes a highly personalized, energetic 15-word ice-breaker based on the prospect's specific keywords or industry, then seamlessly transitions into a standard value pitch.
6. **Delivery Prep:** The drafted emails are saved back into the Google Sheet CRM, ready for final review and sending.
