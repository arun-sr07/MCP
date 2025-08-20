
# MCP Agent PoC – Database & Email Integration

🚀 This is a **Proof of Concept (PoC)** project demonstrating how to use **Model Context Protocol (MCP)** to connect an AI agent with external tools.

In this PoC, the agent can:

* **Add & Read data** from a SQLite database
* **Send Emails** via Gmail API

---

## 📌 Project Overview

* **Agent (`client.py`)**

  * Uses **Ollama** (`llama3.2:3b`) as the LLM
  * Connects to MCP server using **SSE**
  * Handles user queries and routes them to tools

* **MCP Server (`server.py`)**

  * Exposes tools to the agent via MCP
  * Tools implemented:

    * 📊 **Database Tools**

      * `add_data(query)` → Insert into SQLite
      * `read_data(query)` → Fetch from SQLite
    * 📧 **Gmail Tools**

      * `send_gmail(to, subject, body)` → Send email
      * `gmail_status()` → Check Gmail credentials/token

---

## 🛠️ Tech Stack

* **Python** (asyncio, sqlite3, argparse)
* **MCP** (`fastmcp`)
* **Ollama** (LLM model: `llama3.2:3b`)
* **SQLite** for database
* **Google Gmail API** for sending emails

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/arun-07/mcp.git
cd mcp-agent-poc
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

(Dependencies: `llama-index`, `fastmcp`, `nest_asyncio`, `google-auth`, `google-auth-oauthlib`, `google-api-python-client`)

### 3. Configure Gmail API

1. Enable Gmail API in [Google Cloud Console](https://console.cloud.google.com/).
2. Download your `credentials.json` and place it in project root.
3. First run will open a browser to authenticate & create `token.json`.

### 4. Start MCP Server

```bash
python server.py --server_type sse
```

### 5. Run Agent Client

```bash
python client.py
```

---

## 🖥️ Demo Usage

**Example: Add data to database**

```
You: Add Alice, 25, Developer to the database
Agent: Data added successfully
```

**Example: Fetch data from database**

```
You: Show all people in database
Agent: [(1, 'Alice', 25, 'Developer')]
```

**Example: Send an email**

```
You: Send email to test@gmail.com with subject 'Hello' and body 'This is a test'
Agent: 📧 Email sent successfully
```

---

## 📂 Project Structure

```
mcp-agent-poc/
│── client.py        # Agent (Ollama + MCP Client)
│── server.py        # MCP Server exposing tools
│── demo.db          # SQLite database (auto-created)
│── credentials.json # Gmail credentials (user provided)
│── token.json       # Gmail OAuth token (auto-generated)
│── README.md        # Project documentation
```

---

## 🔮 Future Scope

* Add more enterprise tools (Jira, Slack, CRMs, APIs)
* Enhance authentication & security
* Replace CLI with a simple web UI for interaction

