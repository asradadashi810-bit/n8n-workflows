# n8n Workflows

Chatbot workflows built with [n8n](https://n8n.io), using AI Agents (OpenAI), structured output, memory and n8n Data Tables.

| Folder | What it does |
|---|---|
| `bmi-bot` | Collects name, age, height and weight, then calculates the BMI |
| `user-registration-bot` | Collects programming language, phone number and interests |
| `records-assistant-bot` | Saves and searches records using text or voice messages |

## How to use a workflow
1. Open n8n and choose **Workflows -> Import from File**.
2. Select the `workflow.json` file of the bot you want.
3. Add your own credentials (OpenAI, Telegram). No keys or tokens are included in this repository.
4. Create the Data Table described in the README of that bot.
5. In the Webhook node, replace `YOUR-WEBHOOK-PATH` with your own random path (also in the unconnected `HTTP Request` node, which only holds an example URL), point your bot's webhook to the n8n Webhook URL and activate the workflow.
