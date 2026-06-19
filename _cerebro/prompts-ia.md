---
tags: [cerebro, prompts, ia, recursos]
created: 2026-06-15
---

# 🤖 Biblioteca de Prompts IA para MVPs

> *Los mejores prompts para crear MVPs con IA. Actualiza esta lista con los que mejor te funcionen.*

---

## 📌 Cómo Usar Esta Biblioteca

Cada prompt tiene un propósito específico. Copia, pega y adapta según tu proyecto.
Cuando encuentres un prompt que funcione espectacular → **guárdalo aquí**.

---

## 🎯 Prompts por Tipo de App

### 🖥️ Web App

```markdown
Eres un senior full-stack developer. Genera una [tipo de web app] completa usando:
- Frontend: [Next.js / React / Svelte]
- Estilo: [Tailwind / vanilla / shadcn]
- Backend: [Next.js API / FastAPI / Express]
- DB: [Supabase / SQLite / Postgres]

REQUISITOS:
- Autenticación con [Google / email / magic link]
- CRUD de [entidad principal]
- Diseño responsive mobile-first
- Deploy en Vercel

GENERA: estructura de archivos, componentes clave, API endpoints, schema DB.
NO GENERES: tests avanzados, documentación extensa, features nice-to-have.
Prioriza: que funcione en el menor tiempo posible.
```

### 📱 Mobile App (WebView/PWA)

```markdown
Genera una PWA para [idea]. Debe:
- Funcionar offline (service worker)
- Diseño mobile-first
- Instalable en home screen
- Sincronización con Firebase/Supabase
- Notificaciones push

Stack: React + Vite + Workbox + Tailwind
Entregable: app funcional lista para instalar.
```

### 🤖 Bot / API

```markdown
Crea un bot de Telegram/Discord/WhatsApp que:
- [feature 1]
- [feature 2]
- [feature 3]

Stack recomendado: Python + python-telegram-bot + OpenAI API
Despliegue: Railway / Fly.io
Incluye: Dockerfile, healthcheck, logging básico
```

### 🎨 Landing Page

```markdown
Genera una landing page para [producto/app]:
- Hero section con CTA
- Features grid (3 columnas)
- Pricing table (3 tiers)
- Testimonios
- FAQ acordeón
- Footer con links

Estilo: moderno, profesional, [color primario].
Stack: HTML + Tailwind (CDN) o Next.js.
SEO: meta tags, opengraph, schema.org.
```

### 🧩 Chrome Extension

```markdown
Crear una Chrome Extension que:
- [acción principal]
- Popup con UI clean
- Storage sync
- [feature extra]

Manifest V3. Código completo listo para cargar en chrome://extensions.
```

---

## 🛠️ Prompts por Tarea

### Generación de Código

```
Actúa como [senior dev] en [tecnología].
Necesito implementar: [funcionalidad específica].
Contexto: [código existente o archivos].
Dame: código completo, imports, exports.
```

### Debugging

```
Tengo este error en [proyecto]:
ERROR: [mensaje de error]
Stack: [tecnologías]
Archivo relevante: [path]
URL: [si aplica]
Dame: 1) causa raíz 2) solución exacta 3) código corregido.
```

### Refactor

```
Refactoriza este componente [archivo]:
[pegar código]

Objetivos:
- Menos líneas
- Más legible
- Typescript strict
- Performance
```

### Generar Tests

```
Genera tests para [componente/función]:
Contexto: [framework de testing, librerías mock]
Cubre: casos felices, edge cases, errores.
Prioriza: tests que atrapen bugs reales.
```

### SQL / DB Schema

```
Como DBA, diseña el schema para [app]:
Entidades: [lista]
Relaciones: [descripción]
Incluye: índices, constraints, migración inicial.
Motor: [Postgres / SQLite / MySQL]
```

### Prompt de Prompt Engineering (Meta)

```
Eres un prompt engineer experto. Ayúdame a mejorar este prompt:
--
[mi prompt actual]
--
Objetivo: [lo que quiero lograr].
Dame 3 versiones mejoradas del prompt con diferentes enfoques.
```

---

## 💡 Prompts Creativos

### Generar Nombre y Branding

```
Necesito un nombre para mi MVP que:
- Describe: [qué hace]
- Target: [audiencia]
- Tono: [moderno, divertido, serio]
- Prefiero: nombres cortos, .com disponible, en inglés

Genera 10 opciones con:
1. El nombre
2. Disponibilidad .com
3. Por qué funciona
4. Sugerencia de logo (texto para Midjourney)
```

### Generar Pitch

```
Escribe un pitch de 30 segundos para inversores sobre:
- Producto: [descripción]
- Problema: [qué resuelve]
- Mercado: [tamaño]
- Tracción: [lo que tienes]
Debe ser: convincente, escueto, memorable.
```

---

## 📝 Añadir Prompt

Cuando encuentres un prompt que funcione increíble, agrégalo aquí siguiendo:

```markdown
### [Nombre del Prompt]

\`\`\`markdown
[Prompt completo]
\`\`\`

**Cuándo usarlo:** [situación ideal]
**Resultado esperado:** [output típico]
```

---

> [!brain]- **Tip:** Los mejores prompts son específicos. 
> Da contexto, ejemplos y restricciones. Sé el CTO, no el becario.