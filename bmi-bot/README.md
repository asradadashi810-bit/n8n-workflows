# BMI Bot

An n8n workflow for a Telegram-style bot that asks for a user's name, age, height and weight, calculates the BMI and replies with the result.

## How it works
1. A **Webhook** receives the message from the bot.
2. An **AI Agent** (OpenAI chat model + per-chat memory) checks whether all the information is complete.
   - If not, the bot asks the user for the missing data.
   - If yes, it calculates the BMI and returns a structured result (name, age, height, weight, bmi, status, explanation).
3. The result is sent back to the user and saved in an n8n **Data Table** (`BMI`).

## Setup
1. In n8n: Workflows -> Import from File -> choose `workflow.json`.
2. Add your own credentials (OpenAI and Telegram).
3. Create a Data Table named `BMI` with the columns: chat_id, name, age, height, weight, bmi, status, explanation.
4. In the Webhook node, replace `YOUR-WEBHOOK-PATH` with your own random path, set the resulting URL as your bot's webhook and activate the workflow.
