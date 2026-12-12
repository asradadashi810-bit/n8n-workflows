# Records Assistant Bot

An n8n workflow for a chat bot that saves and searches records using **text or voice messages**.

Each record has: `user_id`, `title`, `location`, `date`, `time`, `description`.

## How it works
1. A **Webhook** receives the message and a **Switch** node separates text messages from voice messages.
2. **Voice:** the audio file is downloaded, converted to `.ogg`, transcribed with OpenAI, and a second AI Agent fixes spelling and grammar mistakes.
3. **Text and transcribed voice** go to the main **AI Agent**, which decides the action: `save`, `search` or `unknown`, and extracts the record fields.
4. The record is saved (upsert) in an n8n **Data Table** (`work`), and the bot replies to the user. When the record is complete, a confirmation message is sent.

## Setup
1. In n8n: Workflows -> Import from File -> choose `workflow.json`.
2. Add your own credentials (OpenAI and Telegram).
3. Create a Data Table named `work` with the columns: user_id, title, location, date, time, description.
4. In the Webhook node, replace `YOUR-WEBHOOK-PATH` with your own random path, set the resulting URL as your bot's webhook and activate the workflow.
