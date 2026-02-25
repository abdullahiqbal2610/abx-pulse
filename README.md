# ABX-Pulse ⚡

**ABX-Pulse** is a fully automated, personalized AI Chief of Staff engineered to combat information overload. 

Instead of manually checking multiple apps and feeds every morning, this system orchestrates a massive daily data harvest, synthesizes the intelligence using an LLM, and delivers a highly curated, dark-mode HTML executive briefing directly to my inbox at exactly 7:00 AM.

## ⚙️ Architecture & Tech Stack
This project is built using a visual node-based architecture, completely self-hosted in the cloud.
* **Orchestration Engine:** [n8n](https://n8n.io/)
* **AI / "The Brain":** Google Gemini (Flash)
* **Deployment:** Docker on an Oracle Cloud Infrastructure (OCI) ARM Virtual Machine (Always Free Tier)
* **Delivery:** Gmail API (via OAuth2)

## 📡 Intelligence Streams
The workflow aggressively scrapes and aggregates data across multiple domains using a mix of REST APIs and RSS feeds:
1. **Local Climate:** Real-time weather data for Lahore (OpenWeather API).
2. **Financial Markets:** Live fiat exchange rates (USD/PKR), Precious Metals spot prices (GoldAPI), and Crypto volatility (CoinGecko API).
3. **Sports Intel:** Targeted RSS feeds filtering for recent matches of specific teams (FC Barcelona, Inter Miami).
4. **Global News:** Aggregated top headlines focusing on Artificial Intelligence, Global Tech, and Behavioral Psychology.

## 🧠 The AI Filter Protocol
The raw JSON payloads are compressed into arrays and fed directly into the Gemini node. The system prompt is engineered to act as a sophisticated butler named "Pulse." 

**Core Directives:**
* **Noise Reduction:** Omit sports if no matches occurred within 24 hours. Keep market summaries brief unless high volatility is detected.
* **Tone:** Sophisticated, sharp, slightly witty, and highly energetic.
* **Formatting:** Output structured Markdown, which is subsequently parsed into a custom dark-mode HTML template for optimal mobile scannability.

## 🚀 How to Deploy Your Own Pulse
Because n8n workflows are essentially structured JSON, you can clone this entire architecture in seconds.

1. **Spin up an n8n instance** (Local Desktop app, Docker, or Cloud).
2. **Download** the `abx-pulse.json` file from this repository.
3. In your n8n workspace, click **Import from File** and upload the JSON.
4. **Connect your Credentials:**
   * Generate API keys for OpenWeather, GoldAPI, and Google Gemini.
   * Set up an OAuth2 Web Client in Google Cloud Console for the Gmail node.
5. Toggle the workflow to **Active**. The Cron trigger is currently set to fire daily at 7:00 AM.

## 📸 Interface Preview
*(Insert a screenshot of the dark-mode email briefing here)*
*(Insert a screenshot of your n8n canvas here)*