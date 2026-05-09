# 🤖 AI-Powered CV Tailoring Assistant

A fully automated cover letter generator built 
with n8n, Groq AI, and Google Forms.

## 💡 What It Does

Someone fills a Google Form with a job description
→ n8n receives the data via webhook
→ Groq AI (LLaMA 3.3) generates a tailored cover letter
→ Gmail sends it to their inbox automatically
→ All within 30 seconds. Zero human involvement.

## 🛠️ Tech Stack

- **n8n Cloud** — Workflow automation
- **Groq AI (LLaMA 3.3)** — Cover letter generation
- **Google Forms** — Job description input
- **Google Apps Script** — Form to webhook bridge
- **Gmail API** — Email delivery
- **Webhook Architecture** — Event-driven triggers

## ⚙️ How It Works

1. User submits Google Form
2. Apps Script sends data to n8n webhook
3. n8n calls Groq AI API with job description
4. AI generates personalized cover letter
5. Gmail node sends it to user's email

## 🔧 Setup

1. Import `CV_Tailoring_Assistant.json` into n8n
2. Connect Gmail credential
3. Set up Google Form with these fields:
   - Name
   - Email
   - Job Title
   - Job Description
4. Add Apps Script to form with your webhook URL
5. Publish workflow and update Apps Script 
   with Production URL

## 👨‍💻 Author

**Dawood Ali**
GitHub: https://github.com/chdawood102

## 📅 Built

May 2026 — Part of n8n automation portfolio