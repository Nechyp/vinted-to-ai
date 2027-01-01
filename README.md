<div align="center">

<img src="assets/icon-128.png" width="84" height="84" alt="Vinted to AI logo">

# Vinted to AI

**Send any Vinted listing — or mass-scan entire search pages and live feeds — straight into Gemini, ChatGPT, or Claude with zero API keys.**

Also works cleanly **without any AI setup**: instant **Copy listing text**, **Copy photos**, numbered contact sheets, compact **JSON**, and multi-page **PDF** export across **20 languages**.

[![Version](https://img.shields.io/badge/Version-3.0-0d9488?style=flat-square)](https://github.com/Nechyp/vinted-to-ai)
[![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-00796f?style=flat-square&logo=googlechrome&logoColor=white)](https://nechyp.github.io/vinted-to-ai/)
[![Languages](https://img.shields.io/badge/Languages-20-14b8a6?style=flat-square)](#supported-domains--languages)
[![Privacy](https://img.shields.io/badge/Backend-Zero%20Servers-22c55e?style=flat-square)](https://nechyp.github.io/vinted-to-ai/privacy-policy.html)
[![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-ff5e5b?style=flat-square&logo=kofi&logoColor=white)](https://ko-fi.com/nechypg)
[![Monobank Jar](https://img.shields.io/badge/UA-Monobank%20Jar-111114?style=flat-square)](https://send.monobank.ua/jar/5t83vU7zvW)

[Landing Page](https://nechyp.github.io/vinted-to-ai/) · [Privacy Policy](https://nechyp.github.io/vinted-to-ai/privacy-policy.html) · [Issues](https://github.com/Nechyp/vinted-to-ai/issues) · [Support](#-support-the-project)

</div>

---

## Screenshots (v3.0)

| One-Click Listing Push & Floating Button | Universal Mass Scanner & AI Top Deals |
| :---: | :---: |
| ![Send any Vinted listing to AI in one click](assets/cws-slide-1.png) | ![Mass-scan search pages and live feeds into JSON, PDF and AI Top Deals](assets/feature-catalog.png) |

| Manual-First Copy or Connected AI (Dark & Light) | Side-by-Side AI Chat Workflow |
| :---: | :---: |
| ![Manual copy or 1-click AI push across dark and light themes](assets/feature-single.png) | ![Vinted to AI pinned alongside Gemini, ChatGPT and Claude](assets/cws-slide-3.png) |

| Connect AI Modal, Settings & 20 Languages |
| :---: |
| ![Connect Gemini, ChatGPT, Claude modal and Settings in 20 languages](assets/cws-slide-2.png) |

---

## What's New in v3.0

- **One-Click Web AI Push (No API Keys)** — connect your own logged-in **Gemini**, **ChatGPT**, or **Claude** tab via strictly optional host permissions (`optional_host_permissions`). Insert prompt + listing details + photos (or real catalog JSON + JPG/PDF sheets) straight into the chat box.
- **Floating "Add to prompt" Button** — sleek Shadow-DOM pill on Vinted item pages that opens the side panel and prepares your AI message in one click (toggleable in Settings).
- **Redesigned Manual-First UI** — calm, WCAG-readable Dark & Light themes with clear **Copy listing text** and **Copy photos (N)** buttons right at the top (no "collage" jargon, no AI connection required), plus a clean collapsible **AI prompt** drawer for viewing, editing, and copying prompts anytime.
- **Universal Mass Scanner (Pages & Live Feeds)** — works across `/catalog` searches, categories (electronics, designer, home, sports, etc.), brands, **homepage feeds** (`vinted.de/`, `vinted.fr/`, …), **seller closets** (`/member/...`), and **favourites**. Includes:
  - Top **`Single item` | `Page scan (N)`** mode switcher (keeps scanned results when inspecting items)
  - Auto-detection of **Pages** vs **Live feed** (auto-scroll + Load more)
  - Quick span buttons (`1`, `3`, `5`, `10`, `15`) and **`+ Scan N more`** append mode
  - Interactive **Collected listings** preview list with thumbnails, click-to-open, and `×` exclude (auto-renumbers `#idx`)
  - Real file attachments (`vinted_catalog.json` + JPG sheets or auto-split 12-page PDFs) — never dumps giant JSON text into the chat box.

---

## Features

### 1. Single Listing Mode (`/items/...`)
- **Persistent Side Panel** — stays open while switching between Vinted and Gemini, ChatGPT, or Claude.
- **Clean Listing Details** — extracts title, base price + Buyer Protection total, status, attributes, seller rating/reviews/location, favourites/views, description, and direct link.
- **Copy Photos & Individual Image Copy** — copy selected photos as one crisp image, click any thumbnail to copy it separately (with distinct copy-done badge), or download all selected photos.
- **AI Prompt Drawer** — pick built-in deal-finding presets or edit and copy your custom prompt right below the main actions.

### 2. Mass Page & Feed Scanner Mode
- **Flexible Collection** — pick any page range (`From` – `To`), quick spans (`1–15`), or infinite-scroll batches, with live progress and instant **Stop**.
- **Instant Local Filters & Sorting** — min/max price, minimum likes, **New only (NWT/NWOT)**, include/exclude keywords, top brands summary, and sorting by likes, price, or condition.
- **AI-Ready Exports** — **Copy prompt / Copy listings**, **Save JSON**, **Save PDF** (zero-dependency multi-page builder, split at 12 sheets / 15 MiB), **Save sheets (JPG)**, clickable clipboard sheets, and batch cover-photo download.

### 3. Universal Multi-Category Deal Prompts
Built-in prompts work for **any category** (electronics, cameras, gear, apparel, collectibles, tools, and more):
- **Top deals** — ranks standout picks, compares listed price against approximate **NEW retail** and typical **USED** market prices, highlights quality/specs/condition pros, and flags risks.
- **Best flips** / **Best value** / **Worth buying?** / **Resell** / **Questions for seller** — plus full custom preset management in Settings.

### 4. Privacy-First & Customizable
- **Zero Backend, Zero Analytics, Zero Ads** — runs strictly inside your browser.
- **Optional Permissions Only** — AI web domains are requested only when you connect a provider.
- **Sync or Local-Only Storage** — toggle Chrome Sync off in Settings to keep everything strictly on your device.

---

## Supported Domains & Languages

- **23 regional Vinted domains** + `vinted.net` image CDN (`com`, `pl`, `de`, `fr`, `co.uk`, `it`, `es`, `nl`, `be`, `at`, `pt`, `cz`, `sk`, `hu`, `ro`, `lt`, `se`, `dk`, `fi`, `gr`, `hr`, `ie`, `lu`).
- **20 UI & prompt languages** (auto-detected from your browser):
  `English` · `Українська` · `Русский` · `Polski` · `Français` · `Deutsch` · `Español` · `Italiano` · `Nederlands` · `Português` · `Čeština` · `Slovenčina` · `Lietuvių` · `Magyar` · `Română` · `Svenska` · `Dansk` · `Suomi` · `Ελληνικά` · `Hrvatski`

---

## Privacy

Read the full [Privacy Policy](https://nechyp.github.io/vinted-to-ai/privacy-policy.html).
In short: Vinted to AI only reads public listing pages you open, stores no listing content permanently, requests no API keys, runs no external servers, and uses zero tracking or ads.

---

## ❤️ Support the Project

Vinted to AI is completely free and ad-free. If it saves you time or helps you snag great deals, you can support ongoing development:

- **International / EU / DE cards & PayPal:** [Support on Ko-fi](https://ko-fi.com/nechypg)
- **Україна (Monobank Банка):** [Підтримати на Банку](https://send.monobank.ua/jar/5t83vU7zvW)

---

## Disclaimer

Vinted to AI is an independent utility and is not affiliated with, sponsored by, or endorsed by Vinted, Google (Gemini), OpenAI (ChatGPT), or Anthropic (Claude).

**Contact:** [dima.stardeath@gmail.com](mailto:dima.stardeath@gmail.com) · [GitHub Issues](https://github.com/Nechyp/vinted-to-ai/issues)
