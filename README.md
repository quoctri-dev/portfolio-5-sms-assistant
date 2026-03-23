# SMS AI Assistant — n8n Workflow

An AI-powered SMS chatbot built with n8n, Twilio, and Google Gemini. Receives SMS messages, processes them with AI (with conversation memory), and sends intelligent replies — all automated.

## Features

- **Real-time SMS replies** — Instant AI-generated responses to incoming text messages
- **Conversation memory** — Remembers context from previous messages (stored in Google Sheets)
- **Provider-agnostic AI** — Swap between Gemini, Claude, or GPT by changing 2 nodes
- **Rate limiting** — Max 20 messages per phone number per day
- **Error handling** — Fallback messages + error monitoring
- **SMS-optimized** — Replies trimmed to 320 characters max

## Architecture

```
SMS In (Twilio) → Parse → Fetch History (Sheets) → Build Context
    → Rate Limit Check → AI Generate Reply (Gemini) → Parse
    → Send SMS Reply (Twilio) → Log Conversation (Sheets)

    Rate Limited? → Skip AI → Send limit message
    Error? → Error Monitor → Log
```

**13 nodes** | Conversation memory via Google Sheets | Provider-agnostic AI layer

## Quick Start

### Prerequisites

- [n8n](https://n8n.io/) (self-hosted or cloud)
- [Twilio account](https://www.twilio.com/) with a phone number
- [Google AI Studio](https://aistudio.google.com/) API key (Gemini)
- Google Sheets (for conversation memory)

### Setup

1. **Import workflow** — Open n8n → Import from file → select `workflow.json`

2. **Configure credentials:**
   - Twilio API (Account SID + Auth Token)
   - Gemini API Key (Header Auth: `x-goog-api-key`)
   - Google Sheets OAuth2

3. **Create Google Sheet** — Name: "SMS Assistant Memory" with columns:
   | Phone | Role | Message | Timestamp |
   |-------|------|---------|-----------|

4. **Set Twilio webhook:**
   - Twilio Console → Phone Numbers → Your number
   - Messaging → Webhook URL: `https://your-n8n-url/webhook/sms-assistant`

5. **Activate workflow** → Send a test SMS!

### Environment Variables

See `.env.example` for all required configuration.

## Swap AI Provider

This workflow uses a **provider-agnostic architecture**. To switch AI providers:

| Provider | Change URL | Change Credential | Change Parser |
|----------|-----------|-------------------|---------------|
| **Gemini** (default) | `generativelanguage.googleapis.com` | Gemini API Key | Active |
| Claude | `api.anthropic.com/v1/messages` | Anthropic Claude API | Uncomment |
| OpenAI | `api.openai.com/v1/chat/completions` | OpenAI API Key | Uncomment |

Only 2 nodes need changes: "AI Generate Reply" + "Parse AI Reply".

## Tech Stack

- **n8n** — Workflow automation
- **Twilio** — SMS send/receive
- **Google Gemini 2.0 Flash** — AI processing (swappable)
- **Google Sheets** — Conversation memory storage

## License

MIT

## Author

Built by [Quoc Tri](https://github.com/quoctri) — AI Automation Specialist
