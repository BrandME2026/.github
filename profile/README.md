<div align="center">

# 🎨 BrandME

### De una URL a una landing que captura leads — en minutos, con IA.

Pega la URL de cualquier web y obtén una **propuesta de diseño nueva** inspirada en su estética:
extracción del diseño real con Playwright, generación con IA en streaming, publicación con un
clic y **captura de leads** con formulario y agente conversacional embebidos.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-149eca?logo=react)](https://react.dev)
[![Tailwind](https://img.shields.io/badge/Tailwind-v4-38bdf8?logo=tailwindcss)](https://tailwindcss.com)
[![Playwright](https://img.shields.io/badge/Playwright-1.60-2ead33?logo=playwright)](https://playwright.dev)
[![OpenRouter](https://img.shields.io/badge/IA-OpenRouter-6566f1)](https://openrouter.ai)
[![Postgres](https://img.shields.io/badge/Postgres-Railway-336791?logo=postgresql&logoColor=white)](https://railway.app)

**[🚀 Probar la demo](https://brandme-concept.up.railway.app)** · **[📦 Código fuente](https://github.com/BrandME2026/brandme-concept-studio)**

</div>

---

## ✨ Cómo funciona

| Paso | Qué pasa |
|------|----------|
| 🔍 **Extrae** | Playwright renderiza la web de referencia y lee su CSS computado: paleta, tipografía, espaciado, radios + screenshot |
| 💬 **Conversa** | Un chat (con voz) donde describes tu diseño: *"más oscuro"*, *"tipografía serif"*, *"estilo minimalista"* |
| ⚡ **Genera** | La IA construye la propuesta en streaming: un `DESIGN.md` descargable + preview HTML/Tailwind en vivo |
| 🌐 **Publica** | Cada web obtiene su URL pública (`/p/[slug]`) con paywall opcional vía Stripe |
| 📈 **Captura** | La página publicada embebe un formulario y un **agente IA** que conversa con visitantes y captura leads |
| 📊 **Mide** | Dashboard de leads con KPIs: totales, por página, tasa de contacto |

> **No es un clon de sitios.** La IA produce una *interpretación inspirada* con identidad propia.
> El LLM aporta el juicio (colores, layout, copy); el formato lo resuelve código determinista y testeado.

## 📦 Repositorios

| Repo | Qué es |
|------|--------|
| [`brandme-concept-studio`](https://github.com/BrandME2026/brandme-concept-studio) | La aplicación completa: studio de generación, publicación, leads y pagos |

## 🧱 Stack

**Next.js 16** (App Router) · **React 19** · **TypeScript** · **Tailwind CSS v4** ·
**Playwright** (extracción con guarda SSRF) · **OpenRouter** vía Vercel AI SDK v6
(GPT‑5.5 / Claude / Gemini con fallbacks) · **Postgres** (Railway) · **Firebase Auth** ·
**Stripe** · **Vitest** · **Docker**

---

<div align="center">
<sub>🛠️ En desarrollo activo — rama <code>development</code> · Construido con Next.js, Playwright y OpenRouter</sub>
</div>
