# Telegram Bot Starter

A clean, minimal starter template for building Telegram bots with Python and [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) v21.

## Features

- `/start` and `/help` commands
- Echo replies for plain messages
- `/feedback` conversation (two steps, forwards the message to the admin when ADMIN_ID is set)
- `/broadcast` admin-only command (demo version confirms the message instead of sending)
- Config via `.env`, structured logging

## Quick start

You need Python 3.8 or newer: the pinned `python-telegram-bot` 21.6 in `requirements.txt` requires it.

1. Talk to [@BotFather](https://t.me/BotFather) and create a bot to get a token.
2. Clone this repository and enter it: `git clone https://github.com/aungzayyanaing/telegram-bot-starter.git`, then `cd telegram-bot-starter`.
3. Copy `.env.example` to `.env` and fill in `BOT_TOKEN` (and `ADMIN_ID`).
   Get your own Telegram user ID from [@userinfobot](https://t.me/userinfobot) and put it in `ADMIN_ID`.
4. Install dependencies: `pip install -r requirements.txt`
5. Run: `python bot.py`

## Commands

| Command | Who can use it | What it does |
| --- | --- | --- |
| `/start` | Anyone | Replies: "Hello &lt;your first name&gt;! I am a bot built with the Telegram Bot Starter template. Try /help to see what I can do." |
| `/help` | Anyone | Lists `/start`, `/help`, `/feedback`, and `/broadcast`; it does not list `/cancel`. |
| `/feedback` | Anyone | Starts a two-step conversation: the bot asks for your feedback, then forwards your next plain-text message to the admin if `ADMIN_ID` is set; otherwise it replies that your feedback has been recorded. There is no timeout: the conversation stays open until you send plain text or `/cancel`, so non-text messages and other commands do not end it. |
| `/cancel` | Anyone, during `/feedback` | Ends the feedback conversation. |
| `/broadcast <message>` | Admin only | Demo only: it does not send to any users. It replies "Broadcast ready to send to all users:" followed by the message. Without a message it replies "Usage: /broadcast &lt;message&gt;", and a non-admin gets "Sorry, only the admin can use /broadcast." |
| Any other text | Anyone | Echoes the message back as "You said: &lt;your message&gt;". Text during `/feedback` is taken as feedback instead; unrecognized commands such as `/unknown` get no reply. |

## Configuration

| Setting | Required | What it is |
| --- | --- | --- |
| `BOT_TOKEN` | Yes | The token from @BotFather. If it is missing, the bot exits with: "BOT_TOKEN is missing. Copy .env.example to .env and fill it in." |
| `ADMIN_ID` | No | Your numeric Telegram user ID, from @userinfobot. It is used for `/broadcast` and for receiving forwarded feedback. The default in `.env.example` is `0`, which means no admin is set. A non-numeric value stops the bot at startup with an error message. |

## How feedback and broadcast work

- Feedback: if `ADMIN_ID` is set, the bot forwards the message to the admin as "New feedback from &lt;name&gt;:" followed by the message, and replies "Thanks! Your feedback has been sent." If no admin is set, or forwarding fails, it replies "Thanks! Your feedback has been recorded."
- Broadcast is a demo: there is no stored list of users, so it sends nothing to anyone; it only confirms the message as ready to send.
- The bot runs with long polling (`run_polling()` in `bot.py`); there is no webhook setup.

## What's not included

- No database and no stored list of users.
- No tests.
- No deployment or webhook configuration.

## Project structure

- `bot.py` — all handlers and the entry point
- `requirements.txt` — dependencies (`python-telegram-bot` 21.6 and `python-dotenv` 1.0.1, pinned)
- `.env.example` — config template
- `.gitignore` — keeps `.env` (your bot token) out of git

- `LICENSE` - MIT license terms
-  `README.md` - this guide
-   `DAILY_LOG.md` - daily check-in log

## License

MIT
