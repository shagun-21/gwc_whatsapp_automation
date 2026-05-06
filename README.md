# GWC WhatsApp Bot

A scalable WhatsApp automation system built using **n8n + Mehery + PostgreSQL** for Goodwill Wealth.

---

# Features

* Stateful WhatsApp navigation
* Menu-driven workflows
* Go Back navigation
* Product exploration
* Tutorial flows
* Agent handoff
* Feedback collection
* CRM logging
* AI intent handling
* Future RAG support

---

# Architecture

```text
Mehery Webhook
    ↓
n8n Webhook
    ↓
Global Button Router
    ↓
Get Conversation State
    ↓
Current State Switch
    ↓
Menu / Action Flow
    ↓
WhatsApp Response
```

---

# Database

## conversation_state

| Column         | Description             |
| -------------- | ----------------------- |
| phone          | User phone number       |
| current_state  | Current menu/screen     |
| previous_state | Previous menu/screen    |
| active_flow    | Current active workflow |
| flow_data      | JSON metadata           |
| last_intent    | Last detected intent    |
| updated_at     | Last update timestamp   |

---

# Navigation Logic

## State Update

```sql
UPDATE conversation_state
SET
  previous_state = current_state,
  current_state = 'NEW_STATE'
WHERE phone = '{{ $json.phone }}';
```

## Go Back Logic

```sql
UPDATE conversation_state
SET current_state = COALESCE(previous_state, 'MAIN_MENU')
WHERE phone = '{{ $json.phone }}';
```

---

# Core Flow

## Global Router

Handles:

* Main menu buttons
* Old button clicks
* Go Back navigation
* Global actions

## Current State Switch

Routes user based on:

```text
current_state
```

Examples:

* MAIN_MENU
* PRODUCTS_MENU
* DOWNLOAD_MENU
* TUTORIAL_MENU
* FEEDBACK_WAITING

---

# Feedback Flow

```text
Share Feedback
    ↓
Set state = FEEDBACK_WAITING
    ↓
Ask for feedback
    ↓
Capture user message
    ↓
Send thank you message
    ↓
Reset to MAIN_MENU
```

---

# CRM Logging

Integrated endpoint:

```text
POST /api/whatsapp_bot_log
```

Logs:

* Incoming messages
* Outgoing messages
* Phone number
* Route
* Timestamp

---

# AI Support

Current:

* Intent classification
* FAQ handling
* Greeting detection

Future:

* RAG-based knowledge base
* Vector search
* AI-powered support

---

# Tech Stack

| Layer             | Technology      |
| ----------------- | --------------- |
| Workflow Engine   | n8n             |
| WhatsApp Provider | Mehery          |
| Database          | PostgreSQL      |
| AI                | OpenAI / Claude |

---

# Status

## Completed

* Stateful navigation
* Go Back architecture
* CRM logging
* Feedback flow
* Agent handoff
* Template handling

## In Progress

* AI free-text support
* RAG integration
* Workflow cleanup
