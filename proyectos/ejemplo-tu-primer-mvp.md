---
tags: [proyecto, mvp, ejemplo]
status: activo
mvp_type: web_app
stack: [nextjs, tailwind, supabase, vercel]
deadline: 2026-07-01
inicio: 2026-06-15
---

# 🚀 [Tu Primer MVP - Ejemplo]

> [!brain]- **Idea:** Una app que [hace X cosa] para [usuario target].

---

## 🎯 Features Core

- [ ] Feature 1: Login con Google
- [ ] Feature 2: Dashboard con datos en tiempo real
- [ ] Feature 3: Exportar reportes

## 📐 Stack Elegido

| Capa | Tecnología |
|------|-----------|
| Frontend | Next.js + Tailwind + shadcn/ui |
| Backend | Next.js API Routes |
| DB | Supabase (Postgres) |
| Auth | Supabase Auth |
| Deploy | Vercel |

## 🗺️ Arquitectura

```mermaid
graph TD
    User --> Next[Next.js App]
    Next --> API[API Routes]
    API --> DB[(Supabase)]
    Next --> Auth[Supabase Auth]
```

## 🤖 Prompts Usados

- `V0 → Dashboard UI`
- `Claude → API endpoints`
- `GPT-4o → Tests`

## ⏳ Progreso

- [x] Validación hecha ✅
- [ ] UI generada con V0
- [ ] API funcional
- [ ] Auth integrada
- [ ] Deploy
- [ ] Feedback usuarios

## 📝 Notas

- 

---

> [!check]- **Siguiente:**
> - [ ] Generar UI con V0