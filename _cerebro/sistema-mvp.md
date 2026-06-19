---
tags: [cerebro, sistema, mvp]
created: 2026-06-15
---

# ⚙️ Sistema de Creación de MVPs con IA

> *Metodología completa para construir MVPs funcionales usando IA como tu equipo de desarrollo.*

---

## 🎯 Filosofía

**De idea a MVP funcional en < 48 horas.**  
La IA acelera cada etapa. Tu trabajo es **dirigir, validar y conectar** — no escribir código desde cero.

## 🔄 Ciclo de Vida del MVP

```mermaid
graph LR
    A[Idea] --> B[Validar]
    B --> C[Definir]
    C --> D[Generar IA]
    D --> E[Iterar]
    E --> F[Lanzar]
    F --> G[Medir]
    G -.->|Pivot| A
    G -.->|Mejorar| D
```

### 1️⃣ Validar (2-4h)
- ¿Resuelve un problema real?
- ¿Hay mercado? (Google Trends, Reddit, X)
- ¿Mínimo viable? Corta hasta el hueso

### 2️⃣ Definir (2h)
- User Story única
- 3-5 features core
- Stack decisions (ver [[recursos/herramientas-ia]])
- Diseño en [[recursos/herramientas-ia#Excalidraw|Excalidraw]]

### 3️⃣ Generar con IA (4-8h)
- Prompt ingeniería para [[_cerebro/prompts-ia|cada componente]]
- Código: Claude / GPT-4o / Cursor
- UI: V0 / Bolt.new
- Iteraciones rápidas

### 4️⃣ Iterar (8-16h)
- Pruebas con usuarios reales
- Bug fixing con IA
- Feedback → mejoras

### 5️⃣ Lanzar (2h)
- Deploy automático (Vercel/Railway)
- Dominio custom
- Landing page

---

## 📋 Checklist por Fase

> [!mvp]- **Fase 1: Validación**
> - [ ] Problem statement definido
> - [ ] 5 entrevistas/encuestas
> - [ ] Competencia analizada
> - [ ] USP clara

> [!mvp]- **Fase 2: Definición**
> - [ ] User story canvas
> - [ ] Feature list (priorizada)
> - [ ] Mockups/diseño
> - [ ] Stack finalizado

> [!mvp]- **Fase 3: Construcción IA**
> - [ ] UI generada (V0/Bolt)
> - [ ] Backend funcional
> - [ ] Auth (si aplica)
> - [ ] Base de datos
> - [ ] Tests básicos

> [!mvp]- **Fase 4: Lanzamiento**
> - [ ] Dominio
> - [ ] Deploy
> - [ ] Analytics
> - [ ] Landing page
> - [ ] Feedback loop

---

## 🧠 Prompts Estrella para MVPs

Guarda estos prompts en [[_cerebro/prompts-ia]]:

### Prompt: Generar App Completa
```
Eres un CTO experto en MVPs. Genera una [tipo de app] completa.
Stack: [tecnologías].
Features core: [lista].
Genera: estructura, componentes, API, tests y deploy config.
Prioriza: velocidad sobre perfección.
```

### Prompt: Debug Rápido
```
Tengo este error en [contexto]:
[error]
Dame la solución exacta en < 50 líneas de código.
```

---

## 📊 Métricas MVP

| Métrica | Objetivo | Cómo medir |
|---------|----------|------------|
| Time-to-launch | < 48h | Reloj |
| Usuarios test | > 10 | Feedback directo |
| Bugs críticos | 0 | QA con IA |
| Satisfacción | > 7/10 | Encuesta post-test |

---

> [!brain]- **Regla de oro:** Si no puedes explicar tu MVP en 1 tweet, no es mínimo viable.
> Corta features hasta que duela. Después lanza.