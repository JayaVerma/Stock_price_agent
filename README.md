

# 📈 Stock Prediction Agent

This project is an **AI-powered stock research and recommendation system** built using **LangChain**, **LangGraph**, and the **Model Context Protocol (MCP)** with **Bright Data integration** for real-time market data and news scraping.

The system orchestrates **multiple specialized agents** (finder, market data, news, and recommender) under a **supervisor agent** to provide actionable **short-term stock trading recommendations** for NYSE-listed companies.

---

## 🚀 Features

* 🔎 **Stock Finder Agent**: Selects 2 actively traded NYSE stocks with potential for short-term trading.
* 📊 **Market Data Agent**: Gathers stock price, volume, trends, and technical indicators.
* 📰 **News Analyst Agent**: Summarizes the latest stock-related news and classifies sentiment (positive/negative/neutral).
* 💡 **Price Recommender Agent**: Provides **Buy / Sell / Hold** recommendations with target prices.
* 🤖 **Supervisor Agent**: Coordinates all agents, ensuring structured analysis.

---

## 🛠️ Tech Stack

* **Python 3.9+**
* [LangChain](https://python.langchain.com/)
* [LangGraph](https://github.com/langchain-ai/langgraph)
* [Bright Data MCP](https://brightdata.com) (for scraping & unlocking sites)
* [OpenAI GPT-4.1](https://platform.openai.com/)

---

## 📂 Project Structure

```
MCP_Project/
│── main.py              # Entry point - runs the multi-agent pipeline
│── .env                 # API keys and environment variables (ignored in git)
│── requirements.txt      # Python dependencies
│── README.md             # Documentation
│── myenv/                # Virtual environment (ignored in git)
│── .gitignore            # Ignored files (env, venv, etc.)
```

---

## ⚙️ Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/Stock_price_agent.git
cd Stock_price_agent
```

### 2️⃣ Create Virtual Environment

```bash
python3 -m venv myenv
source myenv/bin/activate   # Mac/Linux
myenv\Scripts\activate      # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Setup Environment Variables

Create a `.env` file in the project root:

```ini
OPENAI_API_KEY=your_openai_api_key
BRIGHT_DATA_API_TOKEN=your_bright_data_token
WEB_UNLOCKER_ZONE=unblocker
BROWSER_ZONE=scraping_browser
```

---

## ▶️ Run the Project

```bash
python stock_prediction_agent.py
```

The agent will:

1. Select 2 promising NYSE stocks
2. Gather market data & technicals
3. Summarize recent stock news
4. Recommend Buy/Sell/Hold with target price

---

## 📌 Example Usage

```python
if __name__ == "__main__":
    asyncio.run(run_agent("Give me good stock recommendation from NYSE"))
```

Sample Output:

```
================================= Tool Message =================================
Name: transfer_to_stock_finder_agent

Successfully transferred to stock_finder_agent


Update from node stock_finder_agent:


================================= Tool Message =================================
Name: transfer_back_to_supervisor

Successfully transferred back to supervisor


Update from node supervisor:


================================= Tool Message =================================
Name: transfer_to_market_data_agent

Successfully transferred to market_data_agent


Update from node market_data_agent:


================================= Tool Message =================================
Name: transfer_back_to_supervisor

Successfully transferred back to supervisor


Update from node supervisor:


================================= Tool Message =================================
Name: transfer_to_news_analyst_agent

Successfully transferred to news_analyst_agent


Update from node news_analyst_agent:


================================= Tool Message =================================
Name: transfer_back_to_supervisor

Successfully transferred back to supervisor


Update from node supervisor:


================================= Tool Message =================================
Name: transfer_to_price_recommender_agent

Successfully transferred to price_recommender_agent


Update from node price_recommender_agent:


================================= Tool Message =================================
Name: transfer_back_to_supervisor

Successfully transferred back to supervisor


Update from node supervisor:


================================== Ai Message ==================================
Name: supervisor

Here are your NYSE stock recommendations, after careful agent analysis:

1. **NVIDIA Corporation (NVDA)**
   - **Recommendation:** Buy on dips
   - **Entry Target:** $120–$123
   - **Rationale:** Strong momentum from AI and semiconductor demand, positive news sentiment, and robust technical trends.

2. **Eli Lilly and Company (LLY)**
   - **Recommendation:** Hold or buy on pullbacks
   - **Entry Target:** $860–$870
   - **Rationale:** Ongoing pharmaceutical breakthroughs, positive news coverage, and stable technical outlook.

Both are solid candidates—look to enter on minor corrections for optimal risk-reward.
```

---

## 🌟 Future Improvements

* Add support for **NASDAQ & global exchanges**
* Integrate **sentiment analysis with Twitter/Reddit data**
* Build a **frontend dashboard** for visualization

---

## 👨‍💻 Author

Developed by **Jaya Verma** ✨


