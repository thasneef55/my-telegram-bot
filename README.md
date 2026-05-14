# 🤖 Marco Polo Telegram Bot

A simple but functional Telegram bot built with **Node.js** and **Express**, deployed on **Vercel**. The bot listens for messages containing the word "marco" and replies with "Polo!!" using the Telegram Bot API.

---

## 🚀 Live Demo

The bot is deployed and live. Search for the bot BotFathe on Telegram and create your bot then send a message containing **"marco"** to see it in action!

---

## 🛠️ Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **HTTP Client:** Axios
- **Deployment:** Vercel (Serverless)
- **API:** Telegram Bot API (via Webhooks)

---

## ✨ Features

- Receives messages via Telegram Webhook
- Responds with "Polo!!" when a message contains the word "marco" (case-insensitive)
- Silently ignores all other messages
- Deployed as a serverless function on Vercel

---

## 📁 Project Structure

```
my-telegram-bot/
├── index.js          # Main application file
├── vercel.json       # Vercel deployment configuration
├── package.json      # Project dependencies and scripts
├── .env              # Environment variables (not committed)
└── .gitignore        # Files excluded from git
```

---

## ⚙️ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) installed
- A [Telegram Bot Token](https://core.telegram.org/bots#botfather) from BotFather
- A [Vercel](https://vercel.com/) account for deployment

### 1. Clone the repository

```bash
git clone https://github.com/thasneef55/my-telegram-bot.git
cd my-telegram-bot
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env` file in the project root:

```
BOT_TOKEN=your_telegram_bot_token_here
```

> ⚠️ Never commit your `.env` file. It is already included in `.gitignore`.

### 4. Run locally

```bash
node index.js
```

The server will start on `http://localhost:3000`.

> Note: For the Telegram webhook to work, the server must be publicly accessible. Use a tool like [ngrok](https://ngrok.com/) for local testing.

---

## 🌐 Deployment (Vercel)

### 1. Install Vercel CLI

```bash
npm install -g vercel
```

### 2. Deploy

```bash
vercel --prod
```

### 3. Add environment variables on Vercel

- Go to your project on [vercel.com/dashboard](https://vercel.com/dashboard)
- Navigate to **Settings** → **Environment Variables**
- Add `BOT_TOKEN` with your Telegram bot token

### 4. Set the Telegram Webhook

Replace `<your_vercel_url>` and `<your_bot_token>` with your actual values:

```bash
curl -F "url=https://<your_vercel_url>/new-message" https://api.telegram.org/bot<your_bot_token>/setWebhook
```

You should receive:
```json
{"ok":true,"result":true,"description":"Webhook is already set"}
```

---

## 📬 How It Works

1. A user sends a message to the Telegram bot
2. Telegram forwards the message to the webhook URL (`/new-message`)
3. The server checks if the message contains the word **"marco"**
4. If yes, it calls the Telegram API to send back **"Polo!!"**
5. If no, it silently ends the response

```
User → "marco" → Telegram → Webhook → Express Server → Telegram API → "Polo!!"
```

---

## 🔒 Security

- The bot token is stored as an **environment variable** and never hardcoded
- `.env` is excluded from version control via `.gitignore`
- On Vercel, the token is stored securely in the dashboard

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `express` | Web server framework |
| `axios` | HTTP client for calling Telegram API |
| `body-parser` | Parses incoming request bodies |
| `dotenv` | Loads environment variables from `.env` |

---
## 📄 License

This project is open source and available under the [MIT License](LICENSE).
