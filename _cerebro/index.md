---
tags: [cerebro, dashboard, index]
created: 2026-06-15
---

# 🧠 Cerebro MVP — Dashboard

> *Sistema central para crear MVPs con IA. Tu segundo cerebro para desarrollo ágil.*

---

## 📊 Estado Actual

```dataview
table without id
  file.link as "Proyecto",
  choice(status="activo", "🟢", choice(status="pausado", "🟡", choice(status="completado", "✅", "⚪"))) as Estado,
  mvp_type as "Tipo MVP",
  deadline as "Deadline"
from "proyectos"
where mvp
sort deadline asc
```

## 🚀 Acción Rápida

- ➡️ [[_cerebro/flujo-de-trabajo|📋 Flujo de Trabajo]]
- ➡️ [[_cerebro/plantilla-mvp|📝 Nueva Plantilla MVP]]
- ➡️ [[_cerebro/prompts-ia|🤖 Prompts IA]]
- ➡️ [[_cerebro/sistema-mvp|⚙️ Sistema MVP]]
- ➡️ [[recursos/herramientas-ia|🛠️ Herramientas]]

## 📌 Proyectos Activos

> [!proyecto]- Proyectos en curso
> - [[proyectos/ejemplo-mvp|Ejemplo: MVP App]] — 🟢 Activo
> - *Crea tu primer proyecto desde la [[_cerebro/plantilla-mvp|plantilla]]*

## 📅 Hoy

> [!brain]- Enfoque del Día
> ```dataview
> TASK from "diario" where !checked
> limit 5
> ```

## 🧩 Stack Recomendado

| Capa | Tecnología IA | Propósito |
|------|--------------|-----------|
| Frontend | [[recursos/herramientas-ia#V0|V0]] / [[recursos/herramientas-ia#Bolt|Bolt.new]] | UI en segundos |
| Backend | [[recursos/herramientas-ia#Claude|Claude]] / [[recursos/herramientas-ia#GPT|GPT-4o]] | APIs + lógica |
| Base datos | Supabase / Firebase | Serverless |
| Despliegue | Vercel / Railway | 1-click deploy |
| Diseño | [[recursos/herramientas-ia#Midjourney|Midjourney]] | Assets visuales |

## 🔗 Mapa del Cerebro

```mermaid
graph TD
    A[Cerebro MVP] --> B[Proyectos]
    A --> C[Recursos IA]
    A --> D[Diario]
    A --> E[Referencias]
    B --> F[MVP en curso]
    B --> G[MVP completados]
    C --> H[Prompts]
    C --> I[Herramientas]
    C --> J[Stack]
    D --> K[Notas diarias]
    E --> L[Plantillas]
    E --> M[Lecciones]

    style A fill:#7c3aed,color:#fff
    style B fill:#00b894,color:#fff
    style C fill:#ff9f43,color:#fff
```

---

> [!check]- **Primeros pasos:**
> 1. Abre [[_cerebro/flujo-de-trabajo|Flujo de Trabajo]] para empezar
> 2. Usa `Ctrl+P` → "Insert template" para crear un MVP
> 3. Alimenta el cerebro con proyectos en `proyectos/`

*Última actualización: {{date:YYYY-MM-DD}}*