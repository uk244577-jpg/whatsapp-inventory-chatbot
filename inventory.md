# 📱 WhatsApp Inventory Chatbot

> AI-powered inventory management through WhatsApp. No app, no dashboard — just text in plain English and the agent searches, updates, and reports on your stock in Airtable.

![Status](https://img.shields.io/badge/status-production-brightgreen)
![Platform](https://img.shields.io/badge/platform-n8n-orange)
![AI](https://img.shields.io/badge/AI-Claude%20Haiku-purple)
![Database](https://img.shields.io/badge/database-Airtable-yellow)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## 🎯 What It Does

A shop owner sends a WhatsApp message — the AI agent understands the intent, calls the right Airtable tool, and replies in seconds.

| You text | The agent does |
|---|---|
| "How many wireless mice do we have?" | Searches Airtable, returns current stock |
| "Add 100 chargers to stock" | Creates/updates the product record |
| "We sold 10 phone cases" | Deducts stock and logs the movement |
| "Show me all products" | Lists the full inventory |
| "Delete the old screen protector listing" | Searches first, confirms, then deletes |
| "Which items are running low?" | Returns items below reorder point |

**No buttons. No menus. Just conversation.**

---

## 🏗️ Architecture

```
WhatsApp Message
        │
        ▼
  WhatsApp Trigger (n8n)
        │
        ▼
     AI Agent (Claude Haiku)
        │
   ┌────┼────┬─────────┬──────────┐
   │    │    │         │          │
Search Create/ Delete  List All  Memory
       Update                   (per user)
   │    │    │         │
   └────┴────┴─────────┘
        │
        ▼
   Airtable (Products DB)
        │
        ▼
  Send WhatsApp Reply
```

---

## 🛠️ Tech Stack

- **Workflow Engine** — n8n (self-hosted)
- **AI Model** — Claude Haiku 4.5 (Anthropic API)
- **Database** — Airtable
- **Messaging** — WhatsApp Business API (Cloud API)
- **Memory** — Per-user conversation memory (session keyed by WhatsApp ID)
- **Infrastructure** — DigitalOcean · Nginx · Certbot SSL

---

## 🤖 AI Agent Tools

The agent has access to 4 Airtable tools and decides which to call based on user intent:

### 1. `search_product`
Searches the Products table by name, SKU, or category using a case-insensitive formula.

### 2. `create_or_update_product`
Upserts a product record. Creates new entries or updates existing ones based on record ID.

Required fields for new products:
- Product Name, SKU, Description, Category
- Current Stock, Reorder Point
- Unit Cost, Selling Price
- Supplier, Barcode

### 3. `delete_product`
Deletes a record — but only after searching for it first and confirming with the user.

### 4. `list_all_products`
Returns the full product list. Triggered by phrases like "show inventory" or "what do you have in stock".

---

## 📊 Airtable Schema

### Products Table
| Field | Type |
|---|---|
| Product Name | Single line text |
| SKU | Single line text |
| Barcode | Single line text |
| Category | Single select |
| Description | Long text |
| Specifications | Long text |
| Unit Cost | Currency |
| Selling Price | Currency |
| Current Stock | Number |
| Reorder Point | Number |
| Supplier | Single line text |
| Low Stock Alert | Checkbox |

### Inventory Movements Table
| Field | Type |
|---|---|
| Reference Number | Single line text |
| Movement Type | Single select (Stock In / Stock Out) |
| Product | Linked record |
| Quantity | Number |
| Movement Date | Date |
| Notes | Long text |
| User/Operator Name | Single line text |
| Stock Levels | Linked record |

---

## ⚙️ Setup

### Prerequisites

- n8n instance (self-hosted or cloud)
- Anthropic API key
- Airtable account + Personal Access Token
- Meta WhatsApp Business API access (Cloud API)

### Environment Variables

Set these credentials in n8n:

```
ANTHROPIC_API_KEY        = your_key_here
AIRTABLE_ACCESS_TOKEN    = your_token_here
WHATSAPP_PHONE_NUMBER_ID = your_phone_number_id
WHATSAPP_ACCESS_TOKEN    = your_access_token
```

### Import Workflow

1. Clone this repo
2. Open your n8n instance
3. Go to **Workflows → Import**
4. Upload `Inventory_Management.json`
5. Configure credentials for each node:
   - Anthropic account (Claude Chat Model)
   - Airtable Personal Access Token (4 tool nodes)
   - WhatsApp OAuth account (Trigger + Send)
6. Update the Base ID and Table IDs to match your Airtable base
7. Activate the workflow

---

## 💬 Example Conversation

```
User:  How many Wireless Mouse do we have?
Agent: Product: Wireless Mouse
       SKU: WM-1001
       Stock: 47 units
       Price: $12.99
       Supplier: Tech Distributors

User:  We received 50 more
Agent: ✅ Updated. Wireless Mouse stock: 97 units
       Movement logged: Stock In, +50

User:  Which items are running low?
Agent: ⚠️ Low Stock Items:
       - Screen Protectors: 8 units (reorder at 15)
       - USB-C Cables: 5 units (reorder at 10)
```

---

## 🧠 System Prompt Highlights

The agent follows strict rules to stay reliable:

- Always uses a tool before responding — never answers from memory
- Never asks the user for Airtable record IDs — finds them via search
- Confirms before destructive actions (delete)
- Maintains per-user conversation memory using WhatsApp ID as session key
- Responds in a consistent, professional format

---

## 📁 Repository Structure

```
├── Inventory_Management.json    # n8n workflow export
├── README.md                    # This file
└── airtable-schema/
    └── schema.md                # Full field definitions
```

---

## 🚀 Use Case

Built for small mobile accessory shops in Pakistan currently managing inventory through Excel or paper registers. The owner manages their entire stock through a messaging app they already use every day — zero learning curve.

---

## 👤 Author

**Muhammad Usman Khan**
AI Automation Engineer · FAST University Lahore

- 🌐 Portfolio: [site.usmankhandev.software](https://site.usmankhandev.software)
- 💼 Upwork: [AI Automation Engineer](https://upwork.com)
- 🐙 GitHub: [@uk244577-jpg](https://github.com/uk244577-jpg)
- 🔧 n8n: [n8n.usmankhandev.software](https://n8n.usmankhandev.software)

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

*Part of a 6-project AI automation portfolio roadmap.*
