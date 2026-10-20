# drop/

> A minimalist, real-time shared files and markdown clipboard for seamless cross-device transfer.

`drop/` is a lightweight, zero-build web application engineered for quick, friction-free file sharing and markdown clipboard syncing across your devices (desktops, laptops, tablets, and phones). It features a sleek terminal-inspired monospace dark UI, passcode-gated access, real-time database syncing, and direct cloud storage.

---

## ✨ Features

- **🛡️ Passcode Gate**: Simple 8-character passcode authentication checked against Supabase. Persists session via cookies with `SameSite=Strict`.
- **📁 File Sharing**:
  - Drag-and-drop zone with instant file picker fallback.
  - Multi-file upload support.
  - Generates collision-resistant unique storage names with timestamps and short IDs.
  - Direct download streaming via blob trigger preserving original filenames.
  - Storage deletion cleanup synced with metadata registry.
- **📋 Markdown Clipboard**:
  - Live preview rendered with `marked` and sanitized with `DOMPurify`.
  - Monospace code block formatting, tables, lists, links, and blockquotes.
  - One-click copy of raw Markdown content to system clipboard.
  - Keyboard shortcut: <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (or <kbd>Cmd</kbd> + <kbd>Enter</kbd>) to instantly save.
- **⚡ Real-time Synchronization**:
  - Automatically listens to Supabase Postgres changes (`postgres_changes`) on `clipboard` and `file_registry`.
  - Updates all open client tabs and connected devices in real time without manual reloads.
- **🚀 Zero Build Step**:
  - Plain HTML5, CSS3, and modern ES6 JavaScript. No bundlers, compilers, or heavy node_modules needed to run.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Structure & Styling** | Vanilla HTML5, Modern CSS (CSS Grid/Flexbox, Custom Properties) |
| **Typography** | [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts |
| **Scripting** | Vanilla JavaScript (ES6+ async/await, native DOM APIs) |
| **Markdown & Sanitization** | [marked.js v9](https://marked.js.org/) & [DOMPurify v3](https://github.com/cure53/DOMPurify) |
| **Backend & Realtime** | [Supabase](https://supabase.com/) (PostgreSQL + Realtime WebSockets) |
| **File Storage** | [Supabase Storage](https://supabase.com/docs/guides/storage) (`files` bucket) |
| **Hosting & CDN** | [Netlify](https://www.netlify.com/) (configured with security headers & SPA redirect) |

---

## 📁 Project Structure

```text
dropsite/
├── .gitignore          # Git ignore rules
├── index.html          # Main application structure (Gate & Split Pane layout)
├── netlify.toml        # Netlify routing redirects and HTTP security headers
├── readme.md           # Project documentation
├── css/
│   └── styles.css      # Dark terminal theme, typography, split layout, responsiveness
└── js/
    ├── app.js          # Shared utility helpers (toast alerts, HTML escape)
    ├── auth.js         # Passcode validation, cookie handling, client init
    ├── clipboard.js    # Markdown rendering, clipboard storage, real-time sync
    ├── config.js       # Supabase project URL and anon public API key
    └── files.js        # File drag-and-drop, upload/download handlers, real-time sync
```

## 📄 License

MIT License. Free to use, modify, and distribute.
