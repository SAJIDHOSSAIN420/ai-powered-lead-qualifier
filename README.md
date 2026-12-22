# AI-Powered Lead Qualifier

## Problem
Businesses receive customer inquiries but often waste time manually reviewing, categorizing and prioritizing leads.

## Solution
An n8n automation that uses AI to classify incoming leads as Hot, Warm or Spam.

## Workflow
Webhook → Split Out → Gemini AI → JSON Parsing → Validation → Google Sheets → Lead Routing → Telegram Notification.

## Features
- Automated lead classification.
- AI-generated summaries and reply drafts.
- Google Sheets lead storage.
- Telegram notifications for hot leads.
- AI output validation.

## Technologies
- n8n
- Google Gemini
- Google Sheets
- Telegram Bot API

## Setup
1. Import the workflow JSON into n8n.
2. Connect your Google Gemini credentials.
3. Connect Google Sheets.
4. Connect your Telegram bot.
5. Configure the spreadsheet and Telegram chat ID.
6. Activate the workflow and send a test request.

## Testing
Tested with Hot, Warm and Spam leads. All three test cases passed.

## Limitations
This version does not implement reliable duplicate-lead prevention.

## Demo
[Add your 2-minute demo link here]
