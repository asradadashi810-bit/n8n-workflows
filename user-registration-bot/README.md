# User Registration Bot

An n8n workflow for a chat bot that collects three pieces of information from a user, one question at a time: programming language, phone number and interests.

## How it works
1. A **Webhook** receives the message from the bot.
2. An **AI Agent** (OpenAI chat model + per-user memory) asks the questions and validates the answers. It returns a structured result with an `is_complete` flag.
3. The reply is sent to the user and the data is saved (upsert by `chat_id`) in an n8n **Data Table** (`Students`).
4. When the information is complete, a confirmation message is sent.

## Setup
1. In n8n: Workflows -> Import from File -> choose `workflow.json`.
2. Add your own credentials (OpenAI and Telegram).
3. Create a Data Table named `Students` with the columns: chat_id, programming_language, phone, interests, created_at.
4. In the Webhook node, replace `YOUR-WEBHOOK-PATH` with your own random path, set the resulting URL as your bot's webhook and activate the workflow.
