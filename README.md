# 🤖 AI Customer Inquiry Manager

> **Local AI + Automation** — An end-to-end customer inquiry system powered by Ollama (local LLM), n8n automation, Google Sheets, and a static admin dashboard. No paid AI APIs required.

---

## 🏗 Architecture

```mermaid
flowchart LR
    A[Customer Form] -->|POST| B[n8n Webhook]
    B --> C[Normalize Input]
    C --> D[Ollama AI Analysis]
    D --> E[Parse JSON Response]
    E --> F[Business Logic]
    F --> G[Google Sheets]
    G --> H{Negative?}
    H -->|Yes| I[Internal Alert Email]
    H -->|Yes| J[Customer Reply Email]
    H -->|No| J
    J --> K[Webhook Response]
    G -.->|Published CSV| L[Admin Dashboard]
```

## ✨ Features

| Component | Description |
|-----------|-------------|
| **Customer Form** | Glassmorphism HTML form with validation, submits to n8n webhook |
| **AI Classification** | Ollama (Mistral/Llama3) categorizes inquiries into Sales/Support/Partnership/Spam |
| **Sentiment Analysis** | Detects Positive/Neutral/Negative sentiment per inquiry |
| **Auto-Reply** | AI generates professional reply (max 80 words), sent via email |
| **Smart Routing** | Negative sentiment → High priority + internal alert |
| **Google Sheets DB** | All data persisted with 9 columns |
| **Admin Dashboard** | Dark-themed dashboard with Chart.js charts, filters, and data table |

## 📂 Project Structure

```
ai-customer-inquiry-manager/
├── form/
│   └── index.html          # Customer inquiry form
├── dashboard/
│   └── index.html          # Admin dashboard with charts
├── n8n-workflow/
│   └── workflow.json        # Importable n8n workflow (10 nodes)
└── README.md
```

---

## 🚀 Setup Guide

### Prerequisites

| Tool | Purpose | Install |
|------|---------|---------|
| **Ollama** | Local LLM | [ollama.com](https://ollama.com) |
| **n8n** | Workflow automation | Self-hosted or cloud |
| **Google Account** | Sheets as database | — |
| **SMTP Credentials** | Email sending | Gmail App Password, SendGrid, etc. |

### Step 1: Install & Run Ollama

```bash
# Install Ollama from https://ollama.com
# Pull a model:
ollama pull mistral
# Verify it's running:
curl http://localhost:11434/api/generate -d '{"model":"mistral","prompt":"Hello","stream":false}'
```

### Step 2: Set Up Google Sheets

1. Create a new Google Sheet
2. Add these **exact headers** in Row 1:

| A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|
| Timestamp | Name | Email | Message | Category | Sentiment | Priority | Status | AI Reply |

3. **Publish the sheet as CSV:**
   - File → Share → Publish to web
   - Select your sheet tab → CSV format → Publish
   - Copy the published URL

### Step 3: Import n8n Workflow

**Option A — Import the JSON file:**
1. Open your n8n instance
2. Go to Workflows → Import from File
3. Select `n8n-workflow/workflow.json`

**Option B — Already deployed:**
The workflow is already deployed to `n8n.scalewithaibd.com` with ID `b07gyFRjmnhzrst8`.

### Step 4: Configure n8n Credentials

In your n8n instance, configure:

1. **Google Sheets** — Connect your Google account via OAuth2
   - Open the "Save to Google Sheets" node
   - Select your spreadsheet and sheet tab

2. **SMTP Email** — For sending customer replies and alerts
   - Create SMTP credentials (e.g., Gmail with App Password)
   - Update `fromEmail` in "Send Customer Reply" node
   - Update `toEmail` in "Send Internal Alert" node to your admin email

3. **Ollama URL** — If n8n runs remotely, update the URL in "Ollama AI Analysis" node
   - Default: `http://localhost:11434/api/generate`
   - Remote: `http://YOUR_SERVER_IP:11434/api/generate`

4. **Activate the workflow** after configuration

### Step 5: Configure the Customer Form

Open `form/index.html` and update the webhook URL:

```javascript
const WEBHOOK_URL = 'https://your-n8n-instance.com/webhook/customer-inquiry';
```

### Step 6: Configure the Dashboard

Open `dashboard/index.html` and paste your Google Sheets published CSV URL:

```javascript
const SHEET_CSV_URL = 'https://docs.google.com/spreadsheets/d/e/YOUR_SHEET_ID/pub?output=csv';
```

### Step 7: Deploy to Netlify

1. Push the project to a GitHub repository
2. Go to [netlify.com](https://netlify.com) → Import from Git
3. Set publish directory to the root (or deploy `form/` and `dashboard/` separately)
4. Deploy!

---

## 🧠 AI Prompt Details

The Ollama prompt instructs the model to return **strict JSON only**:

```json
{
  "category": "Sales | Support | Partnership | Spam",
  "sentiment": "Positive | Neutral | Negative",
  "reply": "Professional reply, max 80 words"
}
```

## 📊 Business Logic

| Condition | Priority | Status |
|-----------|----------|--------|
| Negative sentiment | **High** | Escalated |
| Sales category | **Medium** | New |
| Spam category | Low | Archived |
| All others | Low | New |

## 🛠 Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Charts:** Chart.js 4.x
- **Automation:** n8n (self-hosted)
- **AI:** Ollama (Mistral / Llama3)
- **Database:** Google Sheets
- **Hosting:** GitHub + Netlify (static)

## 📄 License

MIT — Free to use for learning and portfolio.
