---
tags: [cerebro, herramientas, recursos]
created: 2026-06-15
---

# 🛠️ Herramientas IA para MVPs

> *El stack completo de herramientas IA que necesitas para crear MVPs increíbles.*

---

## 🎨 Frontend / UI

### V0 by Vercel
- **Web:** https://v0.dev
- **Qué hace:** Genera UI React + Tailwind desde prompts
- **Precio:** Gratis (limitado) / $20
- **Ideal para:** Landing pages, dashboards, componentes
- **Prompt ejemplo:** *"A dark SaaS dashboard with sidebar, metrics cards, and a table"*

### Bolt.new
- **Web:** https://bolt.new
- **Qué hace:** Genera apps full-stack completas en el navegador
- **Precio:** $20/mes
- **Ideal para:** MVPs completos desde 0
- **Nota:** Stack: React + Express + SQLite

### Lovable
- **Web:** https://lovable.dev
- **Qué hace:** Genera apps con drag & drop + IA
- **Precio:** Gratis / $25+
- **Ideal para:** Prototipos visuales rápidos

### Cursor
- **Web:** https://cursor.sh
- **Qué hace:** IDE con IA integrada (autocompletado, chat, edición)
- **Precio:** Gratis / $20/mes
- **Ideal para:** Desarrollo día a día + refactor

## 🤖 Código / Backend

### Claude (Sonnet / Opus)
- **Web:** https://claude.ai
- **Qué hace:** Mejor para código largo y complejo
- **Ideal para:** APIs completas, refactors, debugging
- **Tip:** Usa Projects con contexto del proyecto

### ChatGPT / GPT-4o
- **Web:** https://chatgpt.com
- **Qué hace:** Generación de código versátil
- **Ideal para:** Scripts rápidos, prototipos, brainstorm

### GitHub Copilot
- **Web:** https://github.com/features/copilot
- **Qué hace:** Autocompletado en tu IDE
- **Precio:** $10/mes
- **Ideal para:** Velocidad en el día a día

### Windsurf / Codeium
- **Web:** https://codeium.com/windsurf
- **Qué hace:** IDE IA gratuito de primera
- **Precio:** Gratis / $15
- **Ideal para:** Alternativa gratuita a Cursor

## 🗄️ Backend / DB

### Supabase
- **Web:** https://supabase.com
- **Qué hace:** Backend-as-a-Service (DB, Auth, Storage, Realtime)
- **Precio:** Generoso free tier
- **Ideal para:** MVP backend completo en minutos

### Firebase
- **Web:** https://firebase.google.com
- **Qué hace:** BaaS de Google (DB, Auth, Functions, Hosting)
- **Precio:** Pay-as-you-go (free tier)
- **Ideal para:** Apps que necesitan tiempo real

### Railway
- **Web:** https://railway.com
- **Qué hace:** Deploy serverless con DB incluida
- **Precio:** $5/mes
- **Ideal para:** Backend + DB en 1 clic

## 🚀 Deploy

### Vercel
- **Web:** https://vercel.com
- **Qué hace:** Deploy frontend + serverless functions
- **Precio:** Generoso free tier
- **Ideal para:** Frontends + APIs ligeras

### Netlify
- **Web:** https://netlify.com
- **Qué hace:** Deploy con forms, functions, split testing
- **Precio:** Free tier generoso

### Fly.io
- **Web:** https://fly.io
- **Qué hace:** Deploy de backend Dockerizado cerca del usuario
- **Precio:** $0 (free allowance)
- **Ideal para:** APIs complejas, bots

## 🎨 Diseño / Assets

### Midjourney
- **Web:** https://midjourney.com
- **Qué hace:** Generación de imágenes realistas/artísticas
- **Precio:** $10/mes
- **Ideal para:** Logos, hero images, ilustraciones

### Excalidraw (en Obsidian)
- **Qué hace:** Diagramas hand-drawn style
- **Plugin Obsidian:** Obsidian Excalidraw
- **Ideal para:** Arquitectura, wireframes, diagramas de flujo

### Canva + Magic AI
- **Web:** https://canva.com
- **Qué hace:** Diseño gráfico con IA integrada
- **Ideal para:** Landing pages, banners, social media

## 🔧 Otros

### Notion AI
- **Web:** https://notion.so
- **Ideal para:** PRD, docs, especificaciones

### Perplexity
- **Web:** https://perplexity.ai
- **Ideal para:** Investigación de mercado, competencia

### Replit
- **Web:** https://replit.com
- **Ideal para:** Prototipos colaborativos en el navegador

---

## 🎯 Stack Recomendado para MVPs Rápidos

```
Frontend:  V0 (UI) → Cursor (edits) → Vercel (deploy)
Backend:   Claude (API) → Supabase (DB+Auth) → Railway (deploy)
IA Core:   OpenAI API / Claude API
Design:    Midjourney + Excalidraw
Full App:  Bolt.new (all-in-one)
```

> [!brain]- **Mi recomendación personal:**
> Para tu primer MVP: **Bolt.new** (todo en 1) o **V0 + Supabase**.
> Para el segundo: **Cursor + Claude** (más control).
> Para producción: **V0 + Claude API + Supabase + Vercel**.