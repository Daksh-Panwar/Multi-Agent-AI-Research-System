# 🤖 Multi-Agent AI Research System

An autonomous **Multi-Agent AI Research System** built using **LangChain**, **LangGraph**, **Tavily Search API**, **BeautifulSoup**, and **Streamlit**. This project demonstrates how multiple AI agents can collaborate to perform deep web research, analyze information, generate detailed reports, and review their own output.

---

## 🚀 Features

- 🔍 **Search Agent**
  - Searches the web for recent and reliable information using the Tavily API.

- 📖 **Reader Agent**
  - Selects the most relevant source and extracts detailed content using BeautifulSoup.

- ✍️ **Writer Chain**
  - Generates a well-structured research report based on collected information.

- 🧐 **Critic Chain**
  - Reviews the generated report and provides constructive feedback to improve quality and accuracy.

- 🔄 **Multi-Agent Pipeline**
  - Maintains a shared state between agents, enabling seamless data flow throughout the research process.

- 🌐 **Streamlit Interface**
  - Interactive web application for generating research reports with a user-friendly interface.

---

# 🏗️ Project Architecture

```
                User Input
                     │
                     ▼
              Search Agent
                     │
                     ▼
             Search Results
                     │
                     ▼
              Reader Agent
                     │
                     ▼
           Scraped Web Content
                     │
                     ▼
              Writer Chain
                     │
                     ▼
             Research Report
                     │
                     ▼
              Critic Chain
                     │
                     ▼
            Feedback & Review
```

---

# 📂 Project Structure

```
Multi-Agent-AI-Research-System/
│
├── agents.py              # AI Agents & Chains
├── pipeline.py            # Multi-Agent Workflow
├── app.py                 # Streamlit UI
├── tools.py               # Custom Search & Scraping Tools
├── requirements.txt
├── .gitignore
├── .env.example
└── README.md
```

---

# 🛠️ Tech Stack

- Python
- LangChain
- LangGraph
- OpenAI / Groq LLM
- Tavily Search API
- BeautifulSoup
- Streamlit
- Python Dotenv

---

# ⚙️ Installation

## Clone the Repository

```bash
git clone https://github.com/Daksh-Panwar/Multi-Agent-AI-Research-System.git
cd Multi-Agent-AI-Research-System
```

## Create Virtual Environment

```bash
python -m venv .venv
```

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Configure Environment Variables

Create a `.env` file in the project root.

```env
OPENAI_API_KEY=your_api_key
TAVILY_API_KEY=your_tavily_api_key
```

> **Never upload your `.env` file to GitHub.**

---

# ▶️ Run the Project

### Run the research pipeline

```bash
python pipeline.py
```

### Run the Streamlit application

```bash
streamlit run app.py
```

---

# 🔄 Multi-Agent Workflow

### 1️⃣ Search Agent

- Searches the internet for recent and reliable information.
- Uses Tavily Search API.

⬇

### 2️⃣ Reader Agent

- Chooses the best search result.
- Scrapes detailed content from the webpage.
- Uses BeautifulSoup.

⬇

### 3️⃣ Writer Chain

- Combines search results and scraped content.
- Produces a detailed research report.

⬇

### 4️⃣ Critic Chain

- Reviews the report.
- Suggests improvements.
- Evaluates clarity, completeness, and factual quality.

---

# 📌 Example Workflow

```
Enter Research Topic

↓

Search Web

↓

Read Best Article

↓

Generate Report

↓

Review Report

↓

Final Output
```

---

# 📷 Streamlit Interface

The application provides a clean interface where users can:

- Enter any research topic
- Generate comprehensive research reports
- View agent outputs
- Read reviewer feedback

---

# 🎯 Learning Outcomes

This project demonstrates:

- Multi-Agent AI Systems
- Agentic AI Workflows
- LangChain Chains
- LangGraph State Management
- Prompt Chaining
- Custom Tools
- Web Scraping
- AI Report Generation
- LLM Orchestration
- Streamlit Application Development

---

# 📚 Future Improvements

- PDF Report Export
- Citation Generation
- Multi-source Summarization
- Vector Database Integration
- RAG Support
- Memory-enabled Agents
- Human-in-the-loop Review
- Parallel Agent Execution

---

# 👨‍💻 Author

**Daksh Panwar**

- GitHub: https://github.com/Daksh-Panwar
