# AI Finance Assistant (n8n + Telegram + Gemini)

A personal Telegram bot that records income and expenses from **Arabic text or voice messages** into Google Sheets and answers questions about them.

<p dir="rtl">مساعد مالي على تليجرام: أرسل له مصروفك أو دخلك كتابةً أو صوتاً، فيسجله في Google Sheets، واسأله عن سجلك في أي وقت.</p>

## Features
- Accepts both text and voice messages
- Transcribes voice with Google Gemini
- An AI agent extracts type, category, amount and note
- Saves transactions to Google Sheets and reads them back
- Replies in Arabic
- Access can be restricted to specific Telegram user IDs

## How it works
```mermaid
flowchart LR
  T[Telegram Trigger] --> S{Text or voice}
  S -- text --> TI[Text input]
  S -- voice --> G[Get voice file] --> TR[Transcribe] --> VI[Voice input]
  TI --> A[AI Agent]
  VI --> A
  A --> R[Reply]
  A -. tool .-> W[Add row]
  A -. tool .-> RD[Read rows]
```

## Tech stack
n8n (Docker), Telegram Bot API, Gemini API (`gemini-3.5-flash-lite`), Google Sheets API, ngrok

## Setup
1. Run n8n with Docker and expose it over HTTPS (for example with ngrok), so Telegram can reach it. Set `WEBHOOK_URL` to that public address.
2. Create a bot with [@BotFather](https://t.me/BotFather) and add the token as a Telegram credential in n8n.
3. Create a Gemini API key in Google AI Studio and add it as a credential.
4. In Google Cloud, enable the Google Sheets and Drive APIs, create a Service Account and download its JSON key.
5. Create a Google Sheet with a tab named `Transactions` and these headers in row 1:

   | date | type | category | amount | note |
   |------|------|----------|--------|------|

6. Share the sheet with the service account email as **Editor**.
7. Import the workflow JSON into n8n, select your credentials, and replace `PASTE_SHEET_ID` with your sheet ID.
8. In the Telegram Trigger, set **Restrict to User IDs** to your own ID.
9. Publish the workflow.

## Example messages
- `صرفت 20 على الغداء`
- `استلمت راتب 2000`
- `كم صرفت هذا الشهر؟`

## Security
Never commit bot tokens, API keys, the service account JSON, `.env` files or n8n data folders.

## Limitations
- Totals are calculated by the language model, so verify them against the sheet.
- Conversation memory is stored inside the n8n instance only.
- The bot works only while the n8n host and the tunnel are running.
