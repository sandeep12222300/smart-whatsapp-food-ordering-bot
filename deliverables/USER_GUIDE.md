# 📋 User Guide — Testing the Spice Garden Restaurant Bot

This guide walks you through testing every feature of the WhatsApp AI Bot using n8n's built-in Chat UI.

---

## How to Open the Chat UI

1. Open your n8n workflow
2. Click the **"When chat message received"** node
3. Click **"Open Chat"** in the panel on the right
4. A chat window will open in your browser — type messages here to test the bot

---

## Test 1 — Greeting

**What to type:**
```
hi
```

**Expected reply:**
```
Welcome to Spice Garden Restaurant 🍽️
How can I help you today?
- 🛒 Place an order
- ℹ️ FAQ / Information
- 📦 Check order / stock
```

✅ Pass if you get the welcome message with all 3 options.

---

## Test 2 — Placing an Order (Item In Stock)

**Steps:**

1. Type: `I want to place an order`
2. Bot asks for your name → type: `John`
3. Bot asks for food item → type: `Fried Rice`
4. Bot asks for quantity → type: `2`

**Expected reply:**
```
Your order for *Fried Rice* (x2) is confirmed ✅
```

✅ Pass if:
- Order is confirmed
- A new row appears in the **Orders** sheet with Status = `Confirmed` and Description = `Order accepted (item available)`

---

## Test 3 — Placing an Order (Item Out of Stock)

**Steps:**

1. Type: `Order please`
2. Provide name: `Sara`
3. Food item: `Dragon Roll` (an item NOT in your Inventory sheet)
4. Quantity: `1`

**Expected reply:**
```
Sorry 🙏 *Dragon Roll* is out of stock ❌
Available items: [list of available items]
```

✅ Pass if:
- Bot lists available items from Inventory
- A row appears in **Orders** sheet with Status = `Rejected` and Description = `Order rejected (out of stock)`

---

## Test 4 — Check Available Stock / Menu

**What to type:**
```
What food items are available?
```

**Expected reply:**
Bot reads the Inventory sheet and lists available items with quantities.

✅ Pass if bot shows actual data from your Inventory sheet.

---

## Test 5 — FAQ Question

**What to type:**
```
What are your delivery hours?
```
or
```
How can I pay?
```

**Expected reply:**
A short, clear answer pulled from your FAQ sheet.

✅ Pass if bot shows the answer from the FAQ sheet (not a made-up answer).

---

## Test 6 — Check Order Status

**What to type:**
```
Can you check my order status?
```
Then provide your name when asked.

**Expected reply:**
Bot replies with the status of your order (Confirmed / Rejected / Delivered / Cancelled).

---

## Test 7 — Cancel Order

**What to type:**
```
I want to cancel my order
```

**Expected reply:**
```
Sorry 🙏 I cannot cancel orders directly.
Please call the restaurant owner.
Owner Contact: +95 1224567890
```

✅ Pass if bot gives the owner contact without attempting to cancel.

---

## Test 8 — Off-Topic / Unclear Input

**What to type:**
```
What is the weather today?
```

**Expected reply:**
Bot politely redirects — it should not answer off-topic questions.

✅ Pass if bot stays in character as a food ordering assistant.

---

## Google Sheets Validation

After running Tests 2 and 3, open your Google Sheet → **Orders** tab and verify:

| Customer Name | Food Item | Quantity Ordered | Order Date | Status | Description |
|---|---|---|---|---|---|
| John | Fried Rice | 2 | 2026-... | Confirmed | Order accepted (item available) |
| Sara | Dragon Roll | 1 | 2026-... | Rejected | Order rejected (out of stock) |

---

> 💡 Tip: Keep the Inventory sheet updated with realistic food items and quantities before testing.
