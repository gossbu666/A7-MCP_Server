# 🤖 A7: MCP-Server, AI Agent & External Tool Integration

> **NLU Course Assignment A7** — Building an AI Agent ecosystem using n8n, MCP Protocol, Telegram Bot, and Google Calendar API.

---

## 📌 Overview

This project implements a fully functional **AI Agent** that can:
- Answer questions using **MCP tools** (Calculator, Date & Time, Text Formatter)
- Receive and respond to messages via **Telegram Bot**
- Automatically create **Google Calendar events** based on natural language instructions
- Maintain **conversation memory** across sessions

---

## 🏗️ Architecture

```
[User] ──Telegram──▶ [Telegram Bot]
                          │
                          ▼
                    [n8n AI Agent]
                    (Groq llama-3.3-70b)
                    (Simple Memory)
                          │
            ┌─────────────┼─────────────────┐
            ▼             ▼                 ▼
      [MCP Client]  [Google Calendar]  [Telegram Reply]
            │
            ▼
      [MCP Server]
      ├─ Calculator
      ├─ Date & Time
      └─ Text Formatter
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🧮 Calculator | Perform math operations via natural language |
| 📅 Date & Time | Get current date and time |
| 📝 Text Formatter | Format and manipulate text |
| 💬 Telegram Bot | Chat interface for user interaction |
| 🗓️ Google Calendar | Create events from natural language |
| 🧠 Memory | Remembers context within a conversation session |

---

## 📸 Demo

### 1. MCP Server Workflow (n8n)

> MCP Server exposes 3 tools: Calculator, Date & Time, and Text Formatter

![MCP Server Workflow](./Picture/Screenshot%202569-03-28%20at%2018.34.21.png)

---

### 2. AI Agent Workflow (n8n)

> AI Agent connects Telegram, Groq LLM, Simple Memory, MCP Client, and Google Calendar

![AI Agent Workflow](./Picture/Screenshot%202569-03-28%20at%2018.34.35.png)

---

### 3. Telegram Bot Conversation

> Chatting with the bot — asking for today's date and a math calculation

![Telegram Demo 1](./Picture/751640_0.jpg)

> Requesting the bot to create 4 Google Calendar project events

![Telegram Demo 2](./Picture/751641_0.jpg)

---

### 4. Google Calendar — Project Events Created

> 4 project phase events successfully created in Google Calendar (April 2026)

![Google Calendar](./Picture/Screenshot%202569-03-28%20at%2018.33.58.png)

**Events created:**
- 📌 **1st Phase: Literature Review** — April 1, 2026 (All day)
- 📌 **2nd Phase: Project Proposal** — April 10, 2026 · 10:00 AM – 12:00 PM
- 📌 **3rd Phase: Update Progress** — April 20, 2026 · 1:00 PM – 2:00 PM
- 📌 **4th Phase: Final Presentation** — April 30, 2026 · 9:00 AM – 11:00 AM

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** | Workflow automation platform |
| **Groq API** | LLM backend (llama-3.3-70b-versatile) |
| **MCP Protocol** | Tool-calling standard for AI agents |
| **Telegram Bot API** | Chat interface |
| **Google Calendar API** | Event management |
| **ngrok** | Expose localhost to internet (webhook) |
| **Docker + PostgreSQL** | n8n hosting and persistence |

---

## 🚀 Setup

### Prerequisites
- Docker Desktop
- ngrok account (free)
- Groq API key ([console.groq.com](https://console.groq.com))
- Telegram Bot Token (via [@BotFather](https://t.me/BotFather))
- Google Calendar OAuth2 credentials

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd A7/n8n-setup
```

### 2. Configure environment
```bash
cp .env.example .env
# Edit .env with your values
```

`.env` variables:
```
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=your_db_name
NGROK_URL=https://xxxx-xxx-xxx.ngrok-free.app
```

### 3. Start ngrok
```bash
ngrok http 5678
# Copy the forwarding URL to NGROK_URL in .env
```

### 4. Start n8n
```bash
docker compose up -d
```

### 5. Access n8n
Open [http://localhost:5678](http://localhost:5678) and import the workflows.

---

## 📁 Project Structure

```
A7/
├── README.md
├── Picture/                    # Demo screenshots
│   ├── Screenshot (MCP Server workflow)
│   ├── Screenshot (AI Agent workflow)
│   ├── Screenshot (Google Calendar)
│   └── Telegram chat screenshots
├── n8n-setup/
│   ├── docker-compose.yaml     # n8n + PostgreSQL setup
│   └── .env                    # Environment variables (not committed)
└── NLP_2026_A7_MCP_n8n.pdf    # Assignment specification
```

---

## 📝 Tasks Completed

- [x] **Task 1** — MCP Server with 3 tools (Calculator, Date & Time, Text Formatter)
- [x] **Task 1** — AI Agent with Groq LLM + Simple Memory + MCP Client
- [x] **Task 2.1** — Telegram Bot integration with webhook
- [x] **Task 2.2** — Google Calendar API integration (OAuth2)
- [x] **Task 2.3** — 4 project phase events created in Google Calendar
- [x] **Task 2.4** — Screenshots documented

---

## 👤 Author

**Supanut Komkij**
NLU Course — 2026
