# Privacy Policy

**Local AI Agents** is a personal, self-hosted automation project. It is not a
commercial service and has no users other than its author.

## What data is accessed

The application uses Google OAuth to read the author's own Google Calendar
events, Gmail messages and Google Sheets, and uses a private Telegram bot to
receive notes and deliver briefings. It accesses no other accounts.

## How the data is used and where it is processed

Data is read at runtime to classify notes and generate a personal briefing:

- **Local processing:** Note classification (Librarian via Ollama) and voice
  synthesis (Chatterbox TTS) run on the author's own machine.
- **External APIs:** The CEO morning briefing sends calendar events and email
  content to the **Google Gemini API** (cloud) for reasoning and summarization.
  Bot messages and briefings are transmitted via the **Telegram Bot API**, and
  notes are written to the author's own **Google Sheet**.

Nothing is sold or shared with any other third parties beyond the external APIs
listed above.

## Storage

Notes the author sends to the application are stored in the author's own
Google Sheet. No other personal data is retained by the workflows.

## Contact

samueltorressorser@gmail.com
