# n8n Business & Marketing Automation Workflows

A curated collection of ready-to-import **n8n** JSON workflow templates designed for digital marketers, content creators, and small business operations.

## Included Workflows

| File | Description | Key Nodes |
| :--- | :--- | :--- |
| `workflows/telegram-lead-capture.json` | Captures incoming webhook leads, logs them to Google Sheets, and sends instant Telegram notifications. | `Webhook`, `Google Sheets`, `Telegram` |
| `workflows/content-rss-to-telegram.json` | Monitors RSS feeds (Blogger/WordPress) and automatically formats and publishes new articles to a Telegram channel. | `RSS Feed Read`, `IF`, `Telegram` |

## How to Use

1. Download or copy the raw JSON content of any file inside the `workflows/` folder.
2. Open your **n8n** instance and create a new workflow.
3. Click the top-right menu (`...`) and select **Import from File** (or paste the JSON directly onto the canvas with `Ctrl+V`).
4. Configure your own credentials (Telegram Bot Token, Google Sheets OAuth) in the highlighted nodes.
5. Activate the workflow.

## License

This project is licensed under the [MIT License](LICENSE).
