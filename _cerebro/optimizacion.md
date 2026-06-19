---
tags: [cerebro, optimizacion, config]
created: 2026-06-15
---

# ⚡ Optimización de Obsidian para Máximo Rendimiento

> *Guía para sacarle el jugo a Obsidian como tu segundo cerebro.*

---

## 🏎️ Plugins Esenciales (Ya Configurados)

Los siguientes plugins están pre-configurados en `community-plugins.json`. Al abrir Obsidian, actívalos:

| Plugin | Función | Prioridad |
|--------|---------|-----------|
| **Dataview** | Consultas SQL-like sobre tus notas | 🔴 Imposible sin él |
| **Templater** | Plantillas avanzadas con variables | 🔴 |
| **Calendar** | Calendario visual en sidebar | 🟡 |
| **Kanban** | Tableros estilo Trello en Obsidian | 🟡 |
| **Tasks** | Gestión avanzada de tareas | 🟡 |
| **Excalidraw** | Diagramas hand-drawn | 🟡 |
| **Omnisearch** | Búsqueda super rápida | 🟡 |
| **Obsidian Git** | Backup automático a GitHub | 🟡 |
| **Quick Add** | Captura rápida de ideas | 🟢 |
| **Projects** | Vista de base de datos para proyectos | 🟢 |

### Cómo instalar:
1. `Settings → Community Plugins → Turn on`
2. `Browse` → buscar cada plugin → `Install` → `Enable`
3. O usar el atajo `Ctrl+P` y buscar "Community plugins"

---

## 🎨 Temas Recomendados

- **Minimal** (el mejor para productividad)
- **AnuPpuccin** (colores hermosos)
- **Things** (clean, tipo Things 3)
- **Blue Topaz** (feature-packed)

---

## ⌨️ Atajos Esenciales del Cerebro

| Atajo | Acción |
|-------|--------|
| `Ctrl+P` | Quick Switcher (abre cualquier nota) |
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+O` | Abrir nota (búsqueda fuzzy) |
| `Ctrl+T` | Insertar plantilla (Templater) |
| `Ctrl+N` | Nueva nota |
| `Ctrl+Shift+F` | Búsqueda global |
| `Ctrl+Shift+G` | Grafo completo |
| `Ctrl+E` | Vista previa ↔ Editor |
| `Ctrl+D` | Duplicar línea/selection |
| `[[` | Wikilink a otra nota |

---

## 🗂️ Estructura del Vault

```
📁 Observian Vault/
├── 📂 _cerebro/           ← TU CEREBRO (mind system)
│   ├── 📄 index.md        ← Dashboard principal
│   ├── 📄 sistema-mvp.md  ← Metodología MVP
│   ├── 📄 plantilla-mvp.md← Plantilla para MVPs
│   ├── 📄 flujo-de-trabajo.md
│   └── 📄 prompts-ia.md   ← Biblioteca de prompts
├── 📂 proyectos/          ← Tus MVPs y proyectos
├── 📂 recursos/           ← Herramientas, stack, refs
│   ├── 📄 herramientas-ia.md
│   └── 📂 prompts/
├── 📂 diario/             ← Notas diarias
├── 📂 plantillas/         ← Templates (Templater)
├── 📂 referencias/        ← Lecciones, guías
└── 📂 .obsidian/          ← Config (no tocar)
```

## 🧠 Cómo Alimentar el Cerebro

### 📥 Captura Rápida
- `Ctrl+N` → escribe la idea → `Ctrl+W` (cierra)
- O usa Quick Add con atajo dedicado
- Luego organizas al final del día

### 🔗 Conexiones
- Siempre usa `[[wikilinks]]` entre notas relacionadas
- El grafo (`Ctrl+Shift+G`) te muestra conexiones
- Metadatos con `---tags: [tag1, tag2]` para filtrar

### 📊 Vista Proyectos (Dataview)
```dataview
table status, mvp_type, deadline
from "proyectos"
sort deadline asc
```

### 💾 Backup Automático
- **Obsidian Git** → auto-commit a GitHub cada X minutos
- Config en Settings → Obsidian Git → Auto commit interval: 15

---

## ⚡ Pro Tips

### Performance
- **Notas < 500 líneas** → Obsidian es más rápido
- **Imágenes** en `recursos/adjuntos/` (ya configurado)
- **Plugins:** solo los que usas (desactiva los demás)

### Markdown Avanzado
```
> [!brain]- Callout plegable
> Contenido oculto hasta que lo expandas

\`\`\`mermaid
graph LR; A-->B
\`\`\`

- [ ] Tarea pendiente
- [x] Tarea hecha

#tag → agrupa notas automáticamente
```

### Diario Automático
Con **Periodic Notes** + **Calendar**:
- Clic en fecha → abre nota diaria automática
- Las daily notes se llenan solas

---

> [!check]- **Checklist de Optimización:**
> - [ ] Instalar plugins comunitarios (Settings > Community Plugins)
> - [ ] Activar snippets CSS (Settings > Appearance > CSS snippets)
> - [ ] Configurar Obsidian Git para backup
> - [ ] Configurar Periodic Notes para diario automático
> - [ ] Aprender 3 atajos nuevos por día