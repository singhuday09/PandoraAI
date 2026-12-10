<div align="center">

# PandoraAI

**A clean, self-hostable web chat client for multiple AI backends: OpenAI API, ChatGPT and Bing, all in one interface.**

[![Nuxt](https://img.shields.io/badge/Nuxt-3-00DC82?logo=nuxt.js&logoColor=white)](https://nuxt.com)
[![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vue.js&logoColor=white)](https://vuejs.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![PWA](https://img.shields.io/badge/PWA-ready-7733ff)](#features)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

[Features](#features) •
[Getting Started](#getting-started) •
[Configuration](#configuration) •
[Project Structure](#project-structure) •
[Contributing](#contributing)

</div>

---

## About

PandoraAI is a front-end web app for chatting with different AI models from one place. You can switch between **OpenAI API**, **ChatGPT** and **Bing** with a dropdown, tweak model settings, save them as presets, and keep conversation history in your browser.

It's a pure client-side app (SPA) built with **Nuxt 3**, **Vue 3**, **Pinia** and **Tailwind CSS**. It talks to a separate backend API server that handles the actual requests to each AI provider.

## Features

- 🔀 **Multiple AI clients:** switch between OpenAI API, ChatGPT and Bing from one dropdown
- ⚡ **Streaming responses:** replies show up token by token using Server-Sent Events (can be turned off per client)
- 🎛️ **Per-client settings:**
  - **OpenAI API:** API key, model, temperature, top-p, presence and frequency penalty, max tokens, context limits, custom instructions (prompt prefix), user/AI names, reverse proxy URL
  - **ChatGPT:** access token, cookies, reverse proxy URL
  - **Bing:** tone style (Creative / Balanced / Precise), custom host, cookies, jailbreak mode
- 💾 **Presets:** save a set of client options under a name and switch between them quickly
- 🗂️ **Conversation history:** conversations are saved in your browser's `localStorage`, with a sidebar to browse, rename and delete them
- 🏷️ **Auto-generated titles** for new conversations (optional)
- 📝 **Markdown + code highlighting:** responses render as Markdown with syntax highlighting (highlight.js) and sanitized HTML (DOMPurify)
- 🔗 **Bing citations** are cleaned up and shown as readable footnote links
- 📤 **Import / export:** back up all your app data to a JSON file and restore it on another device
- 📱 **Installable PWA** with a responsive layout and a mobile-friendly sidebar
- 🐳 **Docker support** for quick setup

## Tech Stack

| Layer | Tools |
| --- | --- |
| Framework | [Nuxt 3](https://nuxt.com) (SPA mode, `ssr: false`), [Vue 3](https://vuejs.org) |
| State | [Pinia](https://pinia.vuejs.org) + [VueUse](https://vueuse.org) (`useLocalStorage`) |
| Styling | [Tailwind CSS](https://tailwindcss.com), `@tailwindcss/typography`, [Headless UI](https://headlessui.com) |
| Streaming | [`@microsoft/fetch-event-source`](https://github.com/Azure/fetch-event-source) |
| Rendering | [marked](https://marked.js.org), [highlight.js](https://highlightjs.org), [isomorphic-dompurify](https://github.com/kkomelin/isomorphic-dompurify) |
| PWA | [`@kevinmarrec/nuxt-pwa`](https://github.com/kevinmarrec/nuxt-pwa-module) |
| Linting | ESLint (Airbnb base + `eslint-plugin-vue`) |

## How It Works

```
┌──────────────────────┐   POST /conversation   ┌─────────────────────────┐        ┌──────────────┐
│  PandoraAI (browser) │ ─────────────────────▶ │  Backend API server     │ ─────▶ │ OpenAI /     │
│  Nuxt 3 SPA          │ ◀───────────────────── │  (node-chatgpt-api)     │ ◀───── │ ChatGPT/Bing │
└──────────────────────┘    JSON or SSE stream  └─────────────────────────┘        └──────────────┘
          │
          └── conversations, presets & settings stored in localStorage
```

PandoraAI is **only the front end**. Every message is sent as a `POST` request to `${API_BASE_URL}/conversation` along with the selected client (`clientToUse`), conversation IDs and client options. The backend sends back either a single JSON response or a stream of events.

The app is designed to work with [**node-chatgpt-api**](https://github.com/waylaidwanderer/node-chatgpt-api) running in API server mode.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) **18+** (16.x may work but is not recommended) and npm
- A running instance of the backend API server, e.g. [node-chatgpt-api](https://github.com/waylaidwanderer/node-chatgpt-api)
- Credentials for whichever client you plan to use (OpenAI API key, ChatGPT access token, Bing cookies, etc.)

### 1. Clone the repo

```bash
git clone https://github.com/singhuday09/PandoraAI.git
cd PandoraAI
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

```bash
cp .env.example .env
```

Then edit `.env` so it points to your backend:

```env
API_BASE_URL=http://localhost:3000
```

> ⚠️ Nuxt's dev server also defaults to port `3000`. If your backend runs on `3000`, start PandoraAI on a different port (see below), or move the backend to another port.

### 4. Run the dev server

```bash
npm run dev
# or on a custom port
npm run dev -- --port 3001
```

Open the URL shown in the terminal (default: <http://localhost:3000>).

### 5. Build for production

```bash
npm run build      # build the app
npm run preview    # preview the production build locally

# or generate a static site you can host anywhere (Netlify, Vercel, GitHub Pages…)
npm run generate   # output goes to .output/public
```

Since the app runs fully in the browser, the output of `npm run generate` can be served by any static host.

## Running with Docker

Make sure a `.env` file exists in the project root (the Dockerfile copies it in), then:

```bash
docker build -t pandora-ai .
docker run -p 3000:3000 -p 24678:24678 pandora-ai
```

Port `24678` is used for Vite hot-module reloading, since the container runs the dev server.

> If the backend runs on your host machine, `localhost` inside the container won't reach it. Use `http://host.docker.internal:<port>` (Docker Desktop) or your machine's IP in `API_BASE_URL`.

## Configuration

### Environment variables

| Variable | Required | Description | Example |
| --- | :---: | --- | --- |
| `API_BASE_URL` | ✅ | Base URL of the backend API server | `http://localhost:3000` |

### In-app settings

Most configuration happens in the UI. Open the **client dropdown** in the chat view, pick a client, and click the settings icon to change its options. Click **Save as preset** to keep a configuration under a custom name.

Leaving a field empty means the **backend's default value** is used.

| Client | Main options |
| --- | --- |
| OpenAI API (`chatgpt`) | API key, model, temperature, top-p, penalties, max tokens, prompt prefix, names, reverse proxy |
| ChatGPT (`chatgpt-browser`) | Access token, cookies, reverse proxy URL |
| Bing (`bing`) | Tone style, jailbreak mode, host, cookies |

> 🔒 **Privacy note:** API keys, tokens, cookies and chat history are stored in your browser's `localStorage` and sent to **your** backend. Don't use this on a shared computer, and be careful who you share an exported data file with.

## Project Structure

```
PandoraAI/
├── app.vue                     # Root layout: sidebar + chat
├── components/
│   ├── AppSidebar.vue          # Conversation list, new chat, delete/clear
│   ├── AppData.vue             # Import / export app data as JSON
│   ├── Chat.vue                # Chat view, message sending & streaming, Markdown rendering
│   ├── Chat/
│   │   ├── ClientDropdown.vue  # Client + preset switcher
│   │   └── ClientSettings.vue  # Per-client settings form & presets
│   └── Icons/                  # GPT and Bing icons
├── stores/                     # Pinia stores (auto-imported)
│   ├── app.js                  # UI state (sidebar, mobile layout)
│   ├── conversations.js        # Conversation history
│   └── presets.js              # Saved client presets
├── public/                     # Favicon and PWA icon
├── demos/                      # Screenshots used in this README
├── nuxt.config.js              # Nuxt, PWA and runtime config
├── tailwind.config.js
├── Dockerfile
└── .env.example
```

## Contributing

Contributions are welcome, whether it's a bug fix, a new feature or a typo in the docs.

1. **Fork** the repository
2. **Create a branch:** `git checkout -b feature/my-feature`
3. **Make your changes** and run `npm run lint`
4. **Commit:** `git commit -m "feat: add my feature"`
5. **Push:** `git push origin feature/my-feature`
6. **Open a Pull Request** describing what you changed and why
