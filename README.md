# 🍽️ Spice Garden Restaurant — WhatsApp AI Ordering Bot

A smart, AI-powered WhatsApp food ordering assistant built with **n8n**, **Google Gemini**, and **Google Sheets**.

Customers can place orders, check stock, get FAQs answered, and track order status — all over WhatsApp, automatically.

---

## 🧱 System Architecture

```
WhatsApp (Twilio)
      │
      ▼
  n8n Webhook
      │
      ▼
  AI Agent (Google Gemini)
      │
  ┌───┼───────────────┐
  ▼   ▼               ▼
Get   Append         Get
Inventory  Order     FAQ
  │         │          │
  └────── Google Sheets ──────┘
     (Inventory | Orders | FAQ)
```

---

## 📊 Google Sheets Structure

The bot connects to a single Google Spreadsheet with **3 sheets**:

### Sheet 1 — Inventory

| Column | Description |
|--------|-------------|
| Food Item | Name of the food |
| Quantity | Available stock |
| Price | Price per item |
| Status | Available / Out of Stock |

### Sheet 2 — Orders

| Column | Description |
|--------|-------------|
| Customer Name | Name of the customer |
| Food Item | Ordered item |
| Quantity Ordered | How many |
| Order Date | Auto-filled timestamp |
| Status | Confirmed / Rejected |
| Description | Order accepted (item available) OR Order rejected (out of stock) |

### Sheet 3 — FAQ

| Column | Description |
|--------|-------------|
| Question | Common customer question |
| Answer | Restaurant's answer |

---

## 🛠️ Setup Guide

### Step 1 — Import the Workflow into n8n

1. Open your **n8n** instance
2. Go to **Workflows → Import from File**
3. Upload `Restaurant WhatsApp AI Bot.json`
4. The workflow will appear with all nodes pre-configured

### Step 2 — Connect Your Google Account

1. In n8n, go to **Credentials**
2. Create a new **Google Sheets OAuth2** credential
3. Replace the credential ID in these 3 nodes:
   - `Get Inventory`
   - `Append Order`
   - `Get FAQ`
4. Update the **Google Sheet ID** in each node to match your spreadsheet

### Step 3 — Connect Google Gemini

1. Go to **Credentials → New → Google Gemini (PaLM) API**
2. Enter your Gemini API key
3. Link it to the `Google Gemini Chat Model` node

### Step 4 — Connect WhatsApp (via Twilio)

1. Sign up at [twilio.com](https://twilio.com) and activate the WhatsApp Sandbox
2. In n8n, replace the `chatTrigger` node with a **Webhook** node
3. Set the Twilio WhatsApp webhook URL to your n8n webhook URL
4. Map incoming `Body` field to the AI Agent input

> 💡 For local testing, use **n8n's built-in Chat UI** (no WhatsApp setup needed).

### Step 5 — Activate the Workflow

1. Click **Activate** in the top-right corner of the workflow
2. Your bot is live!

---

## 🤖 Bot Capabilities

| Feature | Trigger | Tool Used |
|---------|---------|-----------|
| Greeting | "hi", "hello" | — |
| Place Order | "I want to order..." | Get Inventory → Append Order |
| Check Stock | "What's available?" | Get Inventory |
| FAQ | "What are delivery hours?" | Get FAQ |
| Check Order | "Check my order" | Get Inventory |
| Cancel Order | "Cancel my order" | — (gives owner contact) |

---

## 🔧 Nodes Overview

| Node | Type | Purpose |
|------|------|---------|
| When chat message received | Chat Trigger | Entry point for all messages |
| AI Agent | LangChain Agent | Core reasoning + tool calling |
| Google Gemini Chat Model | LLM | Powers the AI responses |
| Simple Memory | Buffer Memory | Remembers last 10 messages |
| Get Inventory | Google Sheets Tool | Reads available food stock |
| Append Order | Google Sheets Tool | Writes orders to Orders sheet |
| Get FAQ | Google Sheets Tool | Reads FAQ answers |

---

## 📁 Project Files

```
smart WhatsApp food ordering assistant/
├── Restaurant WhatsApp AI Bot.json   ← n8n workflow (import this)
├── README.md                         ← This file
└── deliverables/
    ├── USER_GUIDE.md                 ← Testing guide
    └── SYSTEM_DESIGN.md              ← Bot logic explained
```

---

## 👤 Author

Built for **Spice Garden Restaurant** using n8n + Google Gemini + Google Sheets.
