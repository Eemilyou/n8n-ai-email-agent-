# 🤖 n8n AI Email Agent

Automated email classification and auto-reply agent built with n8n + Groq.

## ⚡ What it does

- Checks Gmail for new messages every minute
- Classifies emails into categories: **question / complaint / order / spam**
- Generates a reply in Ukrainian using AI
- Saves the generated reply as a draft in Gmail

## 🛠 Stack

- [n8n](https://n8n.io) — workflow automation
- [Groq API](https://console.groq.com) — LLM (llama-3.3-70b-versatile)
- Gmail API — reading emails and creating drafts

## 🚀 Getting started

1. Import `AI agent Gmail.com.json` into n8n
2. Connect Gmail via OAuth2
3. Add your Groq API key to the HTTP Request nodes
4. Hit Publish

## 📌 Workflow

```
Gmail Trigger → Groq (classify) → Switch
                                    ├── question  → Groq → Gmail Draft
                                    ├── complaint → Groq → Gmail Draft
                                    └── order     → Groq → Gmail Draft
