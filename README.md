# 🤖 Competitive Price Research Agent

An AI agent built on n8n that automatically researches competitor pricing for Indian HR & Payroll software and updates a Google Sheet daily — built for **$0**.

---

## 🧠 How It Works

```
Google Sheets → Tavily Search → AI Agent → Wait → Update Sheet
(read pending)   (web search)   (analyze)  (10s)  (write results)
```

1. Reads competitor list from Google Sheet (rows marked `pending`)
2. Searches the web for pricing using Tavily
3. AI Agent analyzes search results and structures the output
4. Writes 3 separate fields back to the sheet: Pricing, Compliance Features, Analyst Summary
5. Marks row as `done` so it never re-processes the same competitor

---

## 🛠️ Stack

| Tool | Purpose | Cost |
|---|---|---|
| n8n | Workflow automation canvas | Free (cloud) |
| Tavily | Real-time web search API | Free (1000 searches/month) |
| OpenRouter + Gemini Flash | LLM for analysis | Free tier |
| Google Sheets | Data input + output store | Free |

---

## 📊 Google Sheet Structure

Make a copy of the sheet and set it up with these exact column names:

| Company Name | Pricing Url | Search Status | Last Checked | Previous Pricing | Compliance Features | Analyst Summary |
|---|---|---|---|---|---|---|
| Keka | keka.com/pricing | pending | — | — | — | — |
| Zoho People | zoho.com/people/pricing | pending | — | — | — | — |
| GreytHR | greythr.com/pricing | pending | — | — | — | — |

> **Important:** Set `Search Status` to `pending` for any row you want the agent to process. It auto-updates to `done` after processing.

---

## ⚙️ Setup Instructions

### Step 1 — Get your free API keys
- **Tavily** → [app.tavily.com](https://app.tavily.com) (key starts with `tvly-`)
- **OpenRouter** → [openrouter.ai](https://openrouter.ai) (key starts with `sk-or-`)

### Step 2 — Set up credentials in n8n
```
n8n → Settings → Credentials → New Credential
Add: Tavily API, OpenRouter API, Google Sheets OAuth
```

### Step 3 — Import the workflow
```
n8n → top right ⋮ menu → Import → upload workflow.json
```

### Step 4 — Connect your Google Sheet
- Open the `Get row(s) in sheet` node → select your sheet
- Open the `Update row in sheet` node → select your sheet
- Both nodes need to point to the same sheet

### Step 5 — Test before activating
```
Click ▶ (Test Workflow) → watch all nodes turn green
Check your Google Sheet — rows should be updated
```

### Step 6 — Activate
```
Toggle "Inactive" → "Active" (top right of canvas)
```
The workflow now runs automatically every day.

---

## 🔄 To Re-process a Competitor

Simply change their `Search Status` back to `pending` in the sheet. The next scheduled run will pick it up automatically.

---

## 📁 Files in this Repo

```
├── workflow.json       # n8n workflow — import this
└── README.md           # this file
```

---

## 💡 What I Learned Building This

- How n8n nodes connect and pass data between each other
- What an AI Agent is vs a regular automation node
- How `$json` expressions work to reference data dynamically
- Why separating Tavily (search) from the AI Agent (analysis) is more reliable
- How to use Google Sheets as both input and output for an agentic workflow

---

## 🚀 Possible Extensions

- Add a Slack notification node to receive a daily digest
- Add a second AI Agent that compares all competitors and writes a landscape summary
- Add email trigger to add new competitors by sending an email

---

*Built as part of learning AI automation by execution. No code written — entirely built using n8n's visual workflow builder.*
