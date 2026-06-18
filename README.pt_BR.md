<!-- l10n-sync: source-file="README.md" -->
<div align="center">

# 🎮 Mona Mayhem

### *Insira moeda para aprender GitHub Copilot* 🪙

**Construa uma Arena de Batalha de Contribuições GitHub — alimentada por Astro, guiada pelo Copilot.**

[![Usar este template](https://img.shields.io/badge/Usar_este_template-2ea44f?style=for-the-badge&logo=github)](https://github.com/new?template_name=kims-mona-mayhen-2&template_owner=kimwatanE)
[![Licença: MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Astro](https://img.shields.io/badge/Astro-v5-BC52EE?style=for-the-badge&logo=astro)](https://astro.build/)

🌐 [English](README.md) | [Español](README.es.md)

![Mona Mayhem Screenshot](https://github.com/user-attachments/assets/5eca79e2-cb9f-4e93-aa0d-23666ebde3b7)

</div>

---

## 🕹️ O que é isso?

Mona Mayhem é um **workshop prático** que ensina GitHub Copilot fazendo — você vai construir um app web totalmente funcional com temática arcade que coloca os gráficos de contribuição de dois usuários do GitHub frente a frente em um épico confronto pixel-art.

Você começa do zero e termina com um app completo e estilizado. Sem fadiga de tutorial — cada passo é impulsionado por **você e o Copilot**, trabalhando juntos.

---

## ✨ O que Você vai Construir

> Uma arena de batalha pixel-art que busca os gráficos de contribuição de dois usuários do GitHub e declara um vencedor. 👾

- 🔌 **Integração com a API do GitHub** — busque dados reais de contribuições
- 🎨 **UI de arcade retrô** — fonte Press Start 2P, bordas pixeladas, efeitos de scanline
- ⚔️ **Lógica de batalha cara a cara** — compare commits, escolha um campeão
- 🌐 **App Astro server-side** — app web full-stack e implantável

---

## 🧠 O que Você vai Aprender

Escolha a trilha que combina com a sua forma de trabalhar:

| | **Trilha VS Code** | **Trilha CLI** |
|---|---|---|
| 💬 | Chat, Plan Mode, Agent Mode | `copilot`, contexto `@file`, `/plan` |
| 🤖 | Background agents | `/fleet` & `/delegate` |
| 🔍 | Revisões nativas do editor | `/review` |

Após este workshop você estará confortável com:

- ✅ Engenharia de contexto (instruções de workspace, permissões)
- ✅ Fluxos de trabalho agênticos — deixar o Copilot fazer o trabalho pesado
- ✅ Temática design-first com IA
- ✅ Executar agentes Copilot em paralelo para iterar mais rápido
- ✅ Revisão de código assistida por IA

---

## 📚 Guia do Workshop

| Parte | Título | Recurso do Copilot |
|-------|--------|-------------------|
| [00](workshop/pt_BR/00-overview.md) | Visão Geral | O que você vai aprender |
| [01](workshop/pt_BR/01-setup.md) | Configuração & Engenharia de Contexto | Instruções de workspace, background agents |
| [02](workshop/pt_BR/02-plan-and-scaffold.md) | Planejar & Estruturar | Plan Mode |
| [03](workshop/pt_BR/03-agent-mode.md) | Agent Mode: Construir o Jogo | Agent Mode |
| [04](workshop/pt_BR/04-design-vibes.md) | Temas Design-First | Plan + Agent Mode |
| [05](workshop/pt_BR/05-polish.md) | Polimento & Multi-Agent | Background & cloud agents |
| [06](workshop/pt_BR/06-bonus.md) | Bônus & Extensões | Desafios abertos |

---

## 🚀 Início Rápido

> **Primeiro, crie sua própria cópia — não trabalhe diretamente neste repo!**

1. Clique em **[Usar este template](https://github.com/new?template_name=kims-mona-mayhen-2&template_owner=kimwatanE)** (ou faça um fork) para criar seu próprio repo.
2. Escolha seu caminho e clone:
   - **VS Code:** clone seu repo e abra no VS Code.
   - **Copilot CLI:** clone seu repo localmente, instale o `copilot`, e abra um terminal.
3. Siga o workshop a partir da [Parte 00](workshop/pt_BR/00-overview.md) — ela vai guiar você em tudo.

---

## 🛠️ Pré-requisitos

<details>
<summary><strong>Trilha VS Code</strong> (clique para expandir)</summary>

- GitHub Copilot (Pro, Business ou Enterprise)
- VS Code v1.107+
- Extensão GitHub Copilot (com sessão iniciada)
- Node.js
- Git

</details>

<details>
<summary><strong>Trilha CLI</strong> (clique para expandir)</summary>

- GitHub Copilot (Pro, Business ou Enterprise)
- GitHub Copilot CLI (`copilot`)
  - Via npm: `npm install -g @github/copilot` (requer Node.js 22+)
  - Ou via Homebrew / WinGet
- Git

</details>

---

## ⚙️ Stack Tecnológica

| Camada | Tecnologia |
|--------|-----------|
| Framework | [Astro](https://astro.build/) v5 |
| Runtime | Node.js + adaptador [@astrojs/node](https://docs.astro.build/en/guides/integrations-guide/node/) |
| Fonte | Press Start 2P |
| Dados | API de gráfico de contribuições do GitHub |

---

## 📄 Licença

[MIT](LICENSE) — faça um fork, hackeie, torne-o seu. 🎮
