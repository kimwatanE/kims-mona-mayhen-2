<div align="center">

# 🎮 Mona Mayhem

### *Insert coin to learn GitHub Copilot* 🪙

**Build a retro GitHub Contribution Battle Arena — powered by Astro, guided by Copilot.**

[![Use this template](https://img.shields.io/badge/Use_this_template-2ea44f?style=for-the-badge&logo=github)](https://github.com/new?template_name=kims-mona-mayhen-2&template_owner=kimwatanE)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Astro](https://img.shields.io/badge/Astro-v5-BC52EE?style=for-the-badge&logo=astro)](https://astro.build/)

🌐 [Português (Brasil)](README.pt_BR.md) | [Español](README.es.md)

![Mona Mayhem Screenshot](https://github.com/user-attachments/assets/5eca79e2-cb9f-4e93-aa0d-23666ebde3b7)

</div>

---

## 🕹️ What is this?

Mona Mayhem is a **hands-on workshop** that teaches you GitHub Copilot by doing — you'll build a fully working, arcade-styled web app that pits two GitHub users' contribution graphs against each other in an epic pixel-art showdown.

You start from a blank slate and finish with a complete, styled app. No tutorial fatigue — every step is driven by **you and Copilot**, working together.

---

## ✨ What You'll Build

> A pixel-art battle arena that fetches two GitHub users' contribution graphs and declares a winner. 👾

- 🔌 **GitHub API integration** — fetch real contribution data
- 🎨 **Retro arcade UI** — Press Start 2P font, pixel borders, scanline effects
- ⚔️ **Head-to-head battle logic** — compare commits, pick a champion
- 🌐 **Server-side Astro app** — full-stack, deployable web app

---

## 🧠 What You'll Learn

Pick the track that matches how you like to work:

| | **VS Code Track** | **CLI Track** |
|---|---|---|
| 💬 | Chat, Plan Mode, Agent Mode | `copilot`, `@file` context, `/plan` |
| 🤖 | Background agents | `/fleet` & `/delegate` |
| 🔍 | Editor-native review loops | `/review` |

After this workshop you'll be comfortable with:

- ✅ Context engineering (workspace instructions, permissions)
- ✅ Agentic workflows — letting Copilot do the heavy lifting
- ✅ Design-first theming with AI
- ✅ Running parallel Copilot agents for faster iteration
- ✅ AI-assisted code review

---

## 📚 Workshop Guide

| Part | Title | Copilot Focus |
|------|-------|---------------|
| [00](workshop/00-overview.md) | Overview | Track selection and learning goals |
| [01](workshop/01-setup.md) | Setup & Context Engineering | Instructions, permissions, and environment setup |
| [02](workshop/02-plan-and-scaffold.md) | Plan & Scaffold | Planning the API and page architecture |
| [03](workshop/03-agent-mode.md) | Build the Game | Agentic implementation and iteration |
| [04](workshop/04-design-vibes.md) | Design-First Theming | Visual design planning and implementation |
| [05](workshop/05-polish.md) | Polish & Parallel Work | Parallelism, reviews, and quality passes |
| [06](workshop/06-bonus.md) | Bonus & Extensions | Open-ended feature ideas and extra Copilot experiments |

---

## 🚀 Quick Start

> **First, create your own copy — don't work directly from this repo!**

1. Click **[Use this template](https://github.com/new?template_name=kims-mona-mayhen-2&template_owner=kimwatanE)** (or fork it) to create your own repo.
2. Choose your path and clone:
   - **VS Code:** clone your repo and open it in VS Code.
   - **Copilot CLI:** clone your repo locally, install `copilot`, and open a terminal.
3. Follow the workshop from [Part 00](workshop/00-overview.md) — it'll walk you through everything.

---

## 🛠️ Prerequisites

<details>
<summary><strong>VS Code track</strong> (click to expand)</summary>

- GitHub Copilot (Pro, Business, or Enterprise)
- VS Code v1.107+
- GitHub Copilot extension (signed in)
- Node.js
- Git

</details>

<details>
<summary><strong>CLI track</strong> (click to expand)</summary>

- GitHub Copilot (Pro, Business, or Enterprise)
- GitHub Copilot CLI (`copilot`)
  - Via npm: `npm install -g @github/copilot` (requires Node.js 22+)
  - Or via Homebrew / WinGet
- Git

</details>

---

## ⚙️ Technology Stack

| Layer | Technology |
|-------|-----------|
| Framework | [Astro](https://astro.build/) v5 |
| Runtime | Node.js + [@astrojs/node](https://docs.astro.build/en/guides/integrations-guide/node/) adapter |
| Font | Press Start 2P |
| Data | GitHub contribution graph API |

---

## 📄 License

[MIT](LICENSE) — fork it, hack it, make it your own. 🎮
