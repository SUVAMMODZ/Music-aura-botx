# Telegram VC Player Bot

Bot + Assistant user account jo Telegram group/channel ke **voice chat** mein audio play karta hai.

## Features
- `/play <chat_link>` – audio file par reply karke VC mein play
- `/play <chat_link> <audio_url>` – direct URL se play
- `/stop <chat_link>` – audio band + VC leave
- Stream end hone par auto leave

## Environment Variables

| Key | Description |
|-----|-------------|
| `API_ID` | my.telegram.org se |
| `API_HASH` | my.telegram.org se |
| `BOT_TOKEN` | BotFather se |
| `SESSION_STRING` | Assistant user ka Pyrogram session |

## Render.com Deploy

1. GitHub par repo upload karein (`.env` **exclude** karein)
2. Render → **New Web Service** → repo connect
3. Runtime: **Docker** select karein
4. Environment tab mein 4 variables (API_ID, API_HASH, BOT_TOKEN, SESSION_STRING) add karein
5. Deploy 🚀

## Commands
| Command | Description |
|---------|-------------|
| `/start` | Help |
| `/play <link>` (reply to audio) | Play file |
| `/play <link> <url>` | Play URL |
| `/stop <link>` | Stop |

## Rules
- VC pehle se start hona chahiye.
- Assistant account group/channel ka **member** hona chahiye.
- Private `+invite` link kaam nahi karega — numeric ID ya public username use karein.
