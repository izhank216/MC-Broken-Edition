
# Minecraft Broken Edition

**Minecraft Broken Edition (MCBE)** is a custom fork of Minecraft designed as a fun, experimental, and *intentionally unstable* version of the game.  
It’s meant for testing and experimenting rather than serious survival or creative gameplay.  
Expect broken mechanics, unusual behaviors, and strange audio/font/language bugs that you won’t find in vanilla Minecraft.

---

## ✨ Features
- ⚡ Experimental game mechanics that break the normal Minecraft rules.
- 🐛 Purposely unstable systems — bugs are part of the experience.
- 🎨 Custom assets and patches that make the game feel “broken.”
- 🤖 Discord RPC integration (shows status while playing).
- 🔧 Configurable with `brokenmcrpc.js` for setting your **Discord User ID**.

---

## 📦 Requirements
- **Java 21 portable** (included in repo or use your own JDK 21).
- Node.js (for Discord RPC).
- A copy of the **Minecraft client** (modified for Broken Edition).

---

## 🚀 Getting Started
1. Clone or download the repo.
2. Make sure you have [Node.js](https://nodejs.org/) installed.
3. Edit `brokenmcrpc.js` and set your **Discord User ID**:
   ```js
   const DISCORD_USER_ID = "YOUR_DISCORD_ID_HERE";
