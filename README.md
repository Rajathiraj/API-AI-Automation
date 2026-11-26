# API AI Automation

An [n8n](https://n8n.io/) workflow that listens for incoming Telegram messages, generates a customized email using OpenAI (`gpt-4.1-mini`), cleans and parses the JSON response, and sends the email via Gmail[cite: 2].

## Workflow Overview

1. **Telegram Trigger** — Listens for incoming messages from a Telegram bot[cite: 2].
2. **Basic LLM Chain + OpenAI Chat Model** — Prompts `gpt-4.1-mini` to draft a customized email in JSON format based on the incoming message, signing off as `"Raj"`[cite: 2].
3. **Code in JavaScript** — Strips markdown code fences (` ```json `), parses the JSON safely, normalizes email fields (`to` / `emailTo`, `subject`, `body`), and formats plain-text and HTML versions[cite: 2].
4. **Send a message (Gmail)** — Sends the generated email using the parsed recipient, subject, and HTML body[cite: 2].

## Setup & Usage

1. Import `API AI Automation.json` into your n8n instance (**Workflows** > **Import from File**)[cite: 2].
2. Configure credentials for:
   - **Telegram Trigger** (`telegramApi`)[cite: 2]
   - **OpenAI Chat Model** (`openAiApi`)[cite: 2]
   - **Send a message** (`gmailOAuth2`)[cite: 2]
3. Activate the workflow and send a message containing a recipient email and prompt to your Telegram bot[cite: 2].