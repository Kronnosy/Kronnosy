# Kronnosy

Hi there! I'm Kronnosy, a software developer who loves building open-source economies and markets for Minecraft: Bedrock/PocketMine-MP, plus desktop tools for streamers and roleplay communities.

## About Me
- 💼 I design economy and market infrastructures for community servers.
- 🖥️ I build Windows overlay and HUD tools for streamers and roleplay communities.
- 🧠 I focus on producing clean, maintainable, well-tested code with PHP, Python, C#, and Java.
- 🌍 I believe in open-source culture and strive to keep code as documented and accessible as possible.
- 🛠️ I enjoy experimenting with new technologies, even cursed ones, and continuously improving my processes.

## Projects

### 🎮 PocketMine-MP Plugins

#### 🏦 [Kronnomy](https://github.com/Kronnosy/Kronnomy)
**Powerful economy plugin for PocketMine-MP servers**

A lightweight, high-performance economy plugin built for stability and scalability. Features fast caching, SQLite support, and all essential commands for managing player balances, transactions, and overall economy control.

- 💰 Complete economy system with balance management
- 💾 Built-in SQLite database (no external database required)
- 🌍 Multi-language support
- 📊 Top balance leaderboard
- ⚡ High performance with caching system
- 🔒 Permission-based access control

**Tech Stack:** `PHP` · `SQLite` · `PocketMine-MP`

---

#### 🛒 [Kronshop](https://github.com/Kronnosy/Kronshop)
**Advanced marketplace system for PocketMine-MP servers**

An advanced marketplace system plugin that allows players to easily buy and sell in-game items. Features user-friendly form interfaces, category system, and secure transaction handling.

- 🛒 Easy buy & sell with form interface
- 💰 Kronnomy and BedrockEconomy support
- 📊 Category system (blocks, resources, tools, armor, food, etc.)
- 🔒 Secure transactions with lock system
- 🌍 Multi-language support
- ⚙️ Highly customizable settings

**Tech Stack:** `PHP` · `FormAPI` · `PocketMine-MP`

---

#### 🌟 [Kronvel](https://github.com/Kronnosy/Kronvel)
**Modern EXP + leveling system for PocketMine-MP servers**

A lightweight EXP and leveling plugin that tracks gameplay actions like block breaking and mob kills, applies rank-based multipliers, and stores player progress in SQLite. Fully customizable through config and language files.

- 🧱 Configurable EXP sources: define EXP rewards per block and mob in YAML
- 🎖️ Rank-based multipliers: permission-driven EXP boosts with safety clamps
- ⚡ Real-time feedback: action bar EXP popups and animated level-up titles
- 🛠️ Admin tools: `/kexp` command suite for adding, setting, and viewing EXP
- 🌐 Full localization: every message customizable via `lang.yml`
- 💾 SQLite storage: automatic and safe player level/EXP persistence
- 🔌 Public API: easy integration for other plugins via `KronvelAPI`

**Tech Stack:** `PHP` · `SQLite` · `YAML` · `PocketMine-MP`

---

#### 🛡️ [SkinGuard](https://github.com/Kronnosy/SkinGuard)
**Skin protection plugin for PocketMine-MP servers**

A plugin that ensures fair play by preventing players from using invalid skins and 4D skins, maintaining a uniform and fair gaming experience.

- 🚫 Invalid skin protection
- 🛡️ 4D skin blocker
- ⚖️ Fair play enforcement

**Tech Stack:** `PHP` · `PocketMine-MP`

---

#### 📢 [DynamicMOTD](https://github.com/Kronnosy/DynamicMOTD)
**Dynamic server MOTD plugin for PocketMine-MP servers**

Keeps your server's Message of the Day fresh by cycling through a configurable list of messages at a set interval.

- 🔄 Automatic MOTD cycling
- 🎨 Color codes and placeholders: `{ONLINE_PLAYERS}`, `{MAX_PLAYERS}`, `{VERSION}`
- ⏱️ Configurable update interval

**Tech Stack:** `PHP` · `PocketMine-MP`

---

### 🖥️ Desktop & Streaming Tools

#### 🛰️ [Kronos Veil](https://github.com/Kronnosy/kronveil)
**Private, capture-protected chat overlay and telemetry HUD for single-monitor streamers**

*"Your chat. Your screen. Invisible to stream."* A lightweight livestream chat overlay that renders on top of borderless-fullscreen games while being excluded from OBS and screen capture through native Windows display affinity APIs.

- 🙈 OBS capture exclusion with a built-in capture test mode
- 💬 Unified Twitch, Kick, and YouTube chat with smart filters (bot commands, duplicate spam)
- 🧩 Edit/Locked modes, optional click-through, global hotkey recovery, and system tray control
- 🎨 One-click broadcast themes with live preview, emote and badge rendering (Twitch and 7TV)
- 📊 Mini-HUD for stream status, bitrate health, and dropped frames via OBS WebSocket v5
- 🎯 Per-game auto-switching profiles and a stream events deck with live goal bar
- 📱 Mobile LAN web companion that works as a touch Stream Deck
- ✅ 140 automated tests

**Tech Stack:** `Python` · `PySide6` · `Win32 API` · `OBS WebSocket` · `pytest` · `PyInstaller`

---

#### 📻 [KronComms (Kronnosy CommsHUD)](https://github.com/Kronnosy/KronComms)
**Windows overlay HUD for roleplay radio codes**

A modern, tactical glass desktop overlay for FiveM, GTA RP, and tactical simulation communities to monitor radio codes, categories, and quick references directly on screen.

- 🪟 Live HUD panels for emergency, traffic, status, and custom radio codes
- ⌨️ In-game keyboard navigation to move, resize, and cycle panels without losing game focus
- 🔎 Global quick code search (`Ctrl + Shift + F`) with Turkish character-aware matching
- 🗂️ Table editor with CSV and Excel (XLSX) import/export
- 🖥️ System tray integration and multi-monitor support

**Tech Stack:** `C#` · `.NET 8` · `WPF` · `xUnit` · `GitHub Actions`

---

### 🧪 Experiments

#### 🕹️ [befunge8](https://github.com/Kronnosy/befunge8)
**A CHIP-8 emulator whose machine semantics are written entirely in Befunge-93**

Fetching, decoding, branching, timers, keyboard mapping, and XOR drawing all live inside the 80x25 Befunge playfield. Python only transports bytes and handles OS integration. *Boredom-Driven Development.*

- ✅ Matches reference screenshots of independent CHIP-8 diagnostic ROMs pixel for pixel
- 🧰 Annotated Befunge source with a custom macro assembler
- ⚡ Optional optimized runtime for CPython and PyPy

**Tech Stack:** `Befunge-93` · `Python`

---

### 🧰 Other

- 📦 [rtcast-components](https://github.com/Kronnosy/rtcast-components): binary component archives for RTCast installers, distributed through GitHub Releases.
- 🌐 [kronnosy.com](https://github.com/Kronnosy/kronnosy.com): my personal cyber-noir biolink site, built with `React` and `Tailwind CSS`.

## Technologies & Tools

### Languages
`PHP` · `Python` · `C#` · `Java` · `JavaScript` · `Befunge-93` · `YAML` · `JSON`

### Frameworks & Platforms
`PocketMine-MP` · `Minecraft: Bedrock` · `FormAPI` · `.NET 8` · `WPF` · `PySide6` · `React` · `Tailwind CSS`

### Tools & Services
`Git` · `GitHub Actions` · `Composer` · `Node.js` · `SQLite` · `pytest` · `xUnit` · `PyInstaller`

## Stats

![Kronnosy GitHub Stats](https://github-readme-stats.vercel.app/api?username=Kronnosy&show_icons=true&theme=github_dark&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Kronnosy&layout=compact&theme=github_dark&hide_border=true)

## Let's Collaborate!

- 🧩 I'd love to hear your ideas on open-source plugins, in-game economy systems, and community tools.
- 🤝 Contributions, suggestions, and feedback are always welcome!
- 📫 You can reach me through GitHub Issues or discussions on my repositories.

## Connect With Me

- 💻 [GitHub](https://github.com/Kronnosy)
- 📦 Check out my [repositories](https://github.com/Kronnosy?tab=repositories)

---

Thanks for visiting! 🎮

*"Building tools that make gaming communities thrive."*
