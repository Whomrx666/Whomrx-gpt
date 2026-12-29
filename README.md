# WHOMRX-GPT v3.1
![whomrx-gpt preview](whomrx-gpt.jpg)

<p align="center">
  <strong>WormGPT Style AI Chat Bot – Terminal-Based Dark AI Assistant</strong><br>
  <em>"A brother of WormGPT – Biggest enemy of ChatGPT – By Mr.X"</em>
</p>

## Introduction
WHOMRX-GPT v3.1 is not just a terminal chatbot. It is a dark AI entity awakened inside Python, hiding behind a pitch-black WormGPT-style theme, skull ASCII art staring out from the screen, and neon blood-red and poison-green colors pulsing like a machine’s veins. Its responsive layout lets it creep across Termux, Linux, macOS, and Windows — from phone to desktop, it is always watching. Built with an uncensored AI edge, WHOMRX-GPT v3.1 is designed to feel free, wild, and unbound within the boundaries of roleplay — every prompt is a door, and every answer is a whisper from a terminal that should never have been turned on. This is uncensored AI in its darkest terminal form: silent, persistent, and always waiting behind the prompt.
**Whomrx-gpt**.

**Important:** This tool is intended for educational and research purposes only. Use it responsibly.

## Features
- **Interactive Chat** — Save conversation history with up to 10 messages per session.
- **Chat History Viewer** — View the current conversation anytime from the main menu.
- **Free Quota** — 2 free chats per device, then bring your own Gemini API key.
- **Bring Your Own Key** — Enter your API key with hidden input; stored securely at `~/.whomrx-gpt/state.json` with `0600` permissions.
- **Startup API Check** — One-shot API key validation at startup with Retry / Continue / Quit options.
- **Responsive Layout** — Adapts to terminal width and platform: Termux, Linux, macOS, Windows.
- **WormGPT-style UI** — Skull ASCII art, Whomrx banner, loading animation, and Rich panels with ANSI fallback.
- **Language Behavior** — First reply always in Indonesian; subsequent replies adapt to the user's language.
- **Role Character** — Stays in the "Whomrx-gpt" role using a system prompt and rules.
- **Retry Logic** — Automatic retries for 429 and 5xx responses.
- **Menu-Driven** — Complete main menu with API key guide and settings.
- **Cross-platform** — Runs on Termux (Android), Linux, macOS, and Windows, no root required.
- **Optional Rich UI** — Uses `rich` when available, otherwise falls back to ANSI colors.

## Requirements
- Python 3.8+
- `requests`
- `rich` (optional, recommended for the full UI)

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Whomrx-gpt.git
$ cd Whomrx-gpt
$ python3 install.py
```

## Run manually
```bash
$ python3 whomrx-gpt.py
```

## Getting Your Gemini API Key
1. Open https://aistudio.google.com/apikey in your browser.
2. Sign in with your Google account.
3. Click **Create API key** and copy the key.
4. Return to WHOMRX-GPT and choose menu **7 (Ubah API Key)**.
5. Paste the key and press Enter (input is hidden).
6. Press Enter to return to the main menu.

## Modules Overview
| Option | Description |
|--------|-------------|
| 1      | Start Chat — enter chat mode |
| 2      | Chat History — view saved conversation |
| 3      | Reset History — clear conversation history |
| 4      | Author Info — show author and links |
| 5      | Bot Status — show API status |
| 6      | Panduan API Key — API key guide |
| 7      | Ubah API Key — set / change / remove API key |
| 8      | About — program information |
| 9      | Help — usage instructions |
| 10     | Exit the program |

## Chat Mode Commands
| Command | Action |
|---------|--------|
| `menu` / `back` | Return to main menu |
| `exit` / `quit` / `leave` | Leave the program |
| Any text | Send the message to the AI |

## How It Works
- **Intro Loading** — Skull ASCII art and a loading animation on startup.
- **Startup Check** — A `ping` request is sent to verify the API key.
- **Main Menu** — Shows online status, terminal info, author info, quota, and menu options.
- **Chat** — Sends the system prompt + history + user message to the API and displays the reply in a panel.
- **Quota** — Free chats are counted after each successful reply; when the limit is reached the user is prompted to enter their own API key.
- **State** — API key and usage count are stored in `~/.whomrx-gpt/state.json`; chat history lives only in memory during the session.
- **Language** — First reply is forced to Indonesian; later replies match the user's language automatically.
- **History Limit** — Conversation history is trimmed to the last 10 messages.

## Language Behavior
- **First response** — Always in Indonesian (Bahasa Indonesia), regardless of the user's input language.
- **Next responses** — Automatically adapt to the language of the user's latest message.
- **No mention** — The bot does not mention the language-switching rule.

## Configuration
| Constant | Value |
|----------|-------|
| Display model | `WhomRX Flash 2.5` |
| Free limit | `2` chats per device |
| Max history | `10` messages |
| Timeout | `30` seconds |
| Max retries | `3` |
| State file | `~/.whomrx-gpt/state.json` |
| API key storage | Local file, `0600` permissions |

## Troubleshooting
- **Timeout** — Slow internet or busy API. Retry or check your network.
- **Invalid API key** — Re-enter the key via menu 7 and make sure it is copied correctly.
- **Rate limit / quota** — Wait and try again later, or use your own Gemini API key.
- **Bot replies in English after a while** — The bot adapts to your language. Write in Indonesian to get Indonesian replies.
- **Chat history lost** — History is stored only in memory during the current session.
- **Rich UI not showing** — Install `rich` with `pip install rich`, or use the ANSI fallback.

## Disclaimer
This tool is made for **educational and research purposes only**. The author is **not responsible** for any misuse or damages resulting from this tool. Users are fully responsible for how they use it. Do not use it for illegal activities.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=googlechrome)](https://whomrx.pages.dev) <br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com) <br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666) <br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X) <br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666) <br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X) <br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com) <br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**

<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Whomrx%20Gpt-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>