<div align="center">

# 🤖 USMAN-MD
### *WhatsApp Multi-Device Bot v2*

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=FF0000&center=true&width=435&lines=USMAN-MD+WhatsApp+Bot;Powered+by+Baileys;100%25+Free+APIs;Made+by+Usman" alt="Typing SVG" />

<br/>

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green?style=for-the-badge&logo=node.js)](https://nodejs.org)
[![Baileys](https://img.shields.io/badge/Baileys-Latest-blue?style=for-the-badge)](https://github.com/whiskeysockets/baileys)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/yourusername/USMAN-MD?style=for-the-badge&color=red)](https://github.com/yourusername/USMAN-MD)

<br/>

> **⚡ Fast • 🆓 Free APIs • 📱 Termux Ready • 🤖 AI Powered**

</div>

---

## 📸 Preview

```
╭━━━[ 𝗨𝗦𝗠𝗔𝗡-𝗠𝗗 ]━━━╮
┃  🤖 AI CHAT
╰━━━━━━━━━━━━━━━━━━━━━╯

Your AI response here...

> Powered by 𝗨𝗦𝗠𝗔𝗡-𝗠𝗗 v2
```

---

## ✨ Features

| Category | Commands | API Used |
|----------|----------|----------|
| 📥 **Download** | TikTok, YouTube, Instagram, Facebook, Twitter | tikwm.com, cobalt.tools |
| 🤖 **AI** | Chat AI, Gemini, Code AI, Study AI, Image AI | Pollinations.ai, OpenRouter |
| 🔧 **Tools** | Sticker, Weather, Wiki, Translate, QR, Currency | wttr.in, Wikipedia, MyMemory |
| 😂 **Fun** | Joke, Shayari, Roast, 8Ball, Ship, Truth/Dare | Local |
| 👥 **Group** | Kick, Promote, Demote, Link, Info | Baileys |
| 👑 **Owner** | Broadcast, Block, Restart, Eval | Baileys |

---

## 📋 Commands List

### 📥 Download
```
.tiktok <url>      → TikTok video (no watermark)
.ytv <url>         → YouTube video
.song <url>        → YouTube MP3
.igdl <url>        → Instagram photo/video
.fb <url>          → Facebook video
.twitter <url>     → Twitter/X video
```

### 🤖 AI
```
.ai <question>     → Chat with AI (free, no key)
.gemini <question> → Google Gemini
.codeai <task>     → Code generator
.imagine <prompt>  → AI image generation
.study <topic>     → Study helper
```

### 🔧 Tools
```
.sticker           → Image/Video to sticker (reply)
.calc <expr>       → Calculator (2+2*5)
.time              → Current PKT time
.weather <city>    → Weather info
.wiki <topic>      → Wikipedia search
.tr <lang> <text>  → Translate (.tr ur Hello)
.tts <text>        → Text to speech
.currency 100 USD PKR → Currency converter
.qr <text/url>     → Generate QR code
.uptime            → Bot status & ping
```

### 😂 Fun
```
.joke              → Random joke
.quote             → Motivational quote
.shayari           → Urdu shayari
.roast @user       → Roast someone
.8ball <question>  → Magic 8ball
.ship <name1> <name2> → Love calculator
.dare              → Get a dare
.truth             → Truth question
```

### 👑 Owner Only
```
.broadcast <msg>   → Message all saved contacts
.block @user       → Block user
.unblock @user     → Unblock user
.restart           → Restart bot
.eval <code>       → Run JS code
```

---

## 🚀 Setup (Termux)

### Step 1 — Install Requirements
```bash
pkg update && pkg upgrade -y
pkg install nodejs git ffmpeg -y
```

### Step 2 — Clone & Install
```bash
git clone https://github.com/yourusername/USMAN-MD
cd USMAN-MD
npm install
```

### Step 3 — Configure
```bash
nano config.js
# ownerNumber apna daalo
# Optional: openrouterKey aur geminiKey daalo (free)
```

### Step 4 — Run
```bash
node index.js
```
> Number type karo → Pair code milega → WhatsApp mein enter karo ✅

### Background mein chalane ke liye:
```bash
pkg install screen -y
screen -S usman-md
node index.js
# Ctrl+A phir D press karo background mein daalne ke liye
```

---

## 🔑 Free API Keys (Optional)

| API | Link | Use |
|-----|------|-----|
| OpenRouter | [openrouter.ai](https://openrouter.ai) | Free AI (Llama, Gemma etc) |
| Google Gemini | [aistudio.google.com](https://aistudio.google.com) | Free Gemini AI |

> **Note:** Bina keys ke bhi `.ai` aur `.imagine` work karte hain (Pollinations.ai use karta hai)

---

## 📡 APIs Used (All Free)

```
tikwm.com         → TikTok downloader (no key)
cobalt.tools      → YT/IG/FB/Twitter downloader (no key)
pollinations.ai   → AI chat + image generation (no key)
wttr.in           → Weather (no key)
wikipedia.org     → Wiki search (no key)
mymemory.translated.net → Translation (no key)
api.qrserver.com  → QR code (no key)
open.er-api.com   → Currency rates (no key)
```

---

## ⚙️ Config Options

```js
// config.js
mode: "public"    // public = sab use kar sakte, private = sirf owner
prefix: "."       // Command prefix
autoReact: true   // Auto react to messages
antiLink: false   // Anti-link in groups
welcome: false    // Welcome message on join
```

---

## 🛠️ Requirements

- Node.js 18+
- ffmpeg (for stickers)
- Internet connection
- WhatsApp account

---

## 📞 Support

> Made with ❤️ by **Usman**

[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact-25D366?style=for-the-badge&logo=whatsapp)](https://wa.me/923494730406)

---

<div align="center">

**⭐ Star this repo if you like it!**

*USMAN-MD © 2025 — Free & Open Source*

</div>
