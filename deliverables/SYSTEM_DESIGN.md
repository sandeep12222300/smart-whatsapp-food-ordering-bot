# 🔧 System Design — Spice Garden Restaurant WhatsApp Bot

This document explains the bot's architecture, decision logic, and tool connections.

---

## Overview

The bot is an **n8n AI Agent** powered by **Google Gemini** that acts as a WhatsApp food ordering assistant. It uses **Google Sheets** as its database — no backend server or SQL database needed.

---

## Component Breakdown

### 1. Chat Trigger
- **Node:** `When chat message received`
- **Type:** n8n Chat Trigger (or Twilio WhatsApp Webhook in production)
- **Role:** Entry point — receives every incoming message and passes it to the AI Agent

---

### 2. AI Agent (Core Brain)
- **Node:** `AI Agent`
- **Model:** Google Gemini (via LangChain)
- **Role:** Reads the system prompt, understands user intent, decides which tool to call, and composes the final reply

The agent follows a strict system prompt that defines:
- Greeting behavior
- Order flow (step-by-step collection of name → item → quantity)
- Inventory check before confirming
- FAQ lookup
- Stock check
- Cancel order response
- Error handling rules

---

### 3. Memory
- **Node:** `Simple Memory`
- **Type:** Buffer Window Memory (last 10 messages)
- **Role:** Gives the agent short-term memory so it can continue conversations across multiple turns (e.g., remembers the customer's name mid-order)

---

### 4. Tools (Google Sheets Connections)

The agent has access to 3 tools:

#### Tool A — Get Inventory
- **Sheet:** Inventory
- **Operation:** Read (GET)
- **When used:** Before confirming any order, or when user asks what's available
- **Returns:** List of food items with quantities and availability status

#### Tool B — Append Order
- **Sheet:** Orders
- **Operation:** Append (POST)
- **When used:** After every order attempt (confirmed OR rejected)
- **Writes columns:**
  - Customer Name
  - Food Item
  - Quantity Ordered
  - Order Date (auto-timestamp)
  - Status → `Confirmed` or `Rejected`
  - Description → `Order accepted (item available)` or `Order rejected (out of stock)`

#### Tool C — Get FAQ
- **Sheet:** FAQ
- **Operation:** Read (GET)
- **When used:** When user asks any informational question
- **Returns:** Question + Answer pairs from the FAQ sheet

---

## Decision Flow — Order Placement

```
User says "I want to order"
        │
        ▼
Agent collects: Name → Item → Quantity (one at a time)
        │
        ▼
Agent calls: Get Inventory tool
        │
   ┌────┴────┐
   ▼         ▼
 Item      Item NOT
available  available
   │         │
   ▼         ▼
Confirm   Reject order
order     + list available items
   │         │
   └────┬────┘
        ▼
Agent calls: Append Order tool
(stores result with Status + Description)
```

---

## Why Google Sheets?

| Benefit | Detail |
|---------|--------|
| No database setup | Works out of the box |
| Easy for non-technical staff | Restaurant owner can view/edit orders in a familiar spreadsheet |
| Real-time updates | Agent reads live data on every request |
| Free | No hosting costs for the database layer |

---

## Security & Reliability Notes

- The agent is instructed to **never hallucinate** food items or prices
- All order confirmations require a **tool call** first — no shortcuts
- The agent will **ask again** if input is unclear rather than guessing
- Memory is limited to 10 messages to keep responses fast and relevant

---

## Production Deployment (WhatsApp via Twilio)

To connect to real WhatsApp:
1. Replace the `Chat Trigger` node with an n8n **Webhook** node
2. Set your Twilio WhatsApp Sandbox webhook URL to your n8n webhook
3. Map `Body` (incoming message) → AI Agent input
4. Map AI Agent output → Twilio **Send WhatsApp Message** HTTP node

The core AI logic remains unchanged — only the input/output channel changes.
