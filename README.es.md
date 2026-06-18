<!-- l10n-sync: source-file="README.md" -->
<div align="center">

# 🎮 Mona Mayhem

### *Inserta moneda para aprender GitHub Copilot* 🪙

**Construye una Arena de Batalla de Contribuciones GitHub — impulsada por Astro, guiada por Copilot.**

[![Usar esta plantilla](https://img.shields.io/badge/Usar_esta_plantilla-2ea44f?style=for-the-badge&logo=github)](https://github.com/new?template_name=kims-mona-mayhen-2&template_owner=kimwatanE)
[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Astro](https://img.shields.io/badge/Astro-v5-BC52EE?style=for-the-badge&logo=astro)](https://astro.build/)

🌐 [English](README.md) | [Português (Brasil)](README.pt_BR.md)

![Mona Mayhem Screenshot](https://github.com/user-attachments/assets/5eca79e2-cb9f-4e93-aa0d-23666ebde3b7)

</div>

---

## 🕹️ ¿Qué es esto?

Mona Mayhem es un **taller práctico** que te enseña GitHub Copilot haciendo — construirás una app web arcade completamente funcional que enfrenta los gráficos de contribución de dos usuarios de GitHub en un épico combate pixel-art.

Empiezas desde cero y terminas con una app completa y estilizada. Sin fatiga de tutoriales — cada paso es impulsado por **tú y Copilot**, trabajando juntos.

---

## ✨ Qué Construirás

> Una arena de batalla pixel-art que obtiene los gráficos de contribución de dos usuarios de GitHub y declara un ganador. 👾

- 🔌 **Integración con la API de GitHub** — obtén datos reales de contribuciones
- 🎨 **UI de arcade retro** — fuente Press Start 2P, bordes pixelados, efectos de escaneo
- ⚔️ **Lógica de batalla cara a cara** — compara commits, elige un campeón
- 🌐 **App Astro del lado del servidor** — app web full-stack y desplegable

---

## 🧠 Qué Aprenderás

Elige el track que se adapte a tu forma de trabajar:

| | **Track VS Code** | **Track CLI** |
|---|---|---|
| 💬 | Chat, Plan Mode, Agent Mode | `copilot`, contexto `@file`, `/plan` |
| 🤖 | Background agents | `/fleet` & `/delegate` |
| 🔍 | Revisiones nativas del editor | `/review` |

Después de este taller te sentirás cómodo/a con:

- ✅ Ingeniería de contexto (instrucciones de workspace, permisos)
- ✅ Flujos de trabajo agénticos — dejar que Copilot haga el trabajo pesado
- ✅ Temática design-first con IA
- ✅ Ejecutar agentes Copilot en paralelo para iterar más rápido
- ✅ Revisión de código asistida por IA

---

## 📚 Guía del Taller

| Parte | Título | Característica de Copilot |
|-------|--------|--------------------------|
| [00](workshop/es/00-overview.md) | Visión General | Lo que aprenderás |
| [01](workshop/es/01-setup.md) | Configuración e Ingeniería de Contexto | Instrucciones de workspace, background agents |
| [02](workshop/es/02-plan-and-scaffold.md) | Planificar y Estructurar | Plan Mode |
| [03](workshop/es/03-agent-mode.md) | Agent Mode: Construir el Juego | Agent Mode |
| [04](workshop/es/04-design-vibes.md) | Temas Design-First | Plan + Agent Mode |
| [05](workshop/es/05-polish.md) | Pulido & Multi-Agent | Background & cloud agents |
| [06](workshop/es/06-bonus.md) | Bonus y Extensiones | Desafíos abiertos |

---

## 🚀 Inicio Rápido

> **Primero, crea tu propia copia — ¡no trabajes directamente desde este repo!**

1. Haz clic en **[Usar esta plantilla](https://github.com/new?template_name=kims-mona-mayhen-2&template_owner=kimwatanE)** (o haz un fork) para crear tu propio repo.
2. Elige tu camino y clona:
   - **VS Code:** clona tu repo y ábrelo en VS Code.
   - **Copilot CLI:** clona tu repo localmente, instala `copilot`, y abre una terminal.
3. Sigue el taller desde la [Parte 00](workshop/es/00-overview.md) — te guiará en todo.

---

## 🛠️ Requisitos Previos

<details>
<summary><strong>Track VS Code</strong> (clic para expandir)</summary>

- GitHub Copilot (Pro, Business o Enterprise)
- VS Code v1.107+
- Extensión GitHub Copilot (con sesión iniciada)
- Node.js
- Git

</details>

<details>
<summary><strong>Track CLI</strong> (clic para expandir)</summary>

- GitHub Copilot (Pro, Business o Enterprise)
- GitHub Copilot CLI (`copilot`)
  - Vía npm: `npm install -g @github/copilot` (requiere Node.js 22+)
  - O vía Homebrew / WinGet
- Git

</details>

---

## ⚙️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Framework | [Astro](https://astro.build/) v5 |
| Runtime | Node.js + adaptador [@astrojs/node](https://docs.astro.build/en/guides/integrations-guide/node/) |
| Fuente | Press Start 2P |
| Datos | API de gráfico de contribuciones de GitHub |

---

## 📄 Licencia

[MIT](LICENSE) — fórkalo, hackéalo, hazlo tuyo. 🎮
