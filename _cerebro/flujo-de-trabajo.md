---
tags: [cerebro, flujo, workflow]
created: 2026-06-15
---

# 📋 Flujo de Trabajo — Cerebro MVP

> *Cómo usar este sistema día a día para crear MVPs con IA.*

---

## 🌅 Rutina Diaria Recomendada

### ☀️ Mañana (15 min)
1. Abre `diario/{{date:YYYY-MM-DD}}.md` — `Ctrl+T` con plantilla diaria
2. Revisa el dashboard → [[_cerebro/index]]
3. 1 tarea principal para hoy

### 🏗️ Durante el día
- Trabaja desde `proyectos/[tu-proyecto].md`
- Usa prompts de [[_cerebro/prompts-ia]] para cada tarea
- Cada logro → commit + nota en Obsidian

### 🌙 Tarde (10 min)
- Actualiza progreso en el proyecto
- Anota aprendizajes en `referencias/lecciones.md`
- Prepara tarea para mañana

---

## 🚀 Cómo Empezar un MVP Nuevo

### Paso 1: Crear proyecto
```
1. Ve a _cerebro/plantilla-mvp.md
2. Copia todo el contenido
3. Crea proyectos/tu-proyecto.md
4. Rellena la ficha
5. Enlázalo desde el dashboard
```

### Paso 2: Validar con IA
```
Prompt: "Analiza esta idea de MVP:
[descripción]
Dime: 1) ¿es viable? 2) ¿competencia? 3) feature core única?"
```

### Paso 3: Generar
```
Usa los prompts de herramientas-ia.md para cada capa:
1. V0 → UI
2. Claude → API
3. Bolt → Full stack
4. Cursor → Edits
```

### Paso 4: Integrar y testear
```
1. Conecta frontend + backend
2. Tests con IA
3. Feedback loop
```

### Paso 5: Lanzar
```
1. Vercel / Railway
2. Dominio
3. Compartir con usuarios
```

---

## 🎮 Shortcuts Rápidos

| Acción | Atajo |
|--------|-------|
| Abrir búsqueda | `Ctrl+P` |
| Insertar plantilla | `Ctrl+T` |
| Nuevo proyecto | `_cerebro/plantilla-mvp.md` → copiar |
| Ver grafo | `Ctrl+Shift+G` |
| Panel promps | `_cerebro/prompts-ia.md` |
| Dashboard | `_cerebro/index.md` |

## 🔄 Ciclo de Revisión Semanal

### Domingo — Review
- [ ] ¿Qué MVPs avanzaron?
- [ ] ¿Qué aprendí?
- [ ] ¿Qué prompts funcionaron mejor?
- [ ] Actualizar [[_cerebro/prompts-ia]] con nuevos prompts

### Recomendaciones
- **No más de 2 MVPs simultáneos**
- **Cada MVP < 2 semanas**
- **Fracasa rápido** — si no funciona en 3 días, pivota

---

> [!check]- **Regla del Cerebro:** Si lo piensas más de 2 veces → créalo como nota.
> El cerebro solo funciona si confías en él.

> [!brain]- **Tu mantra:** "La IA es mi junior developer. Yo soy el CTO que dirige."