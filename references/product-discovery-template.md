# Product Discovery Template — Sub-A

Plantillas para los 3 archivos de discovery + convenciones de sesión.

---

## PRODUCT.md — Estructura

```markdown
# PRODUCT.md — [Nombre del Producto]

## 1. Actores y Segmentos

| Actor | Descripción | Segmento | Prioridad |
|---|---|---|---|
| [Actor primario] | [Quién es] | [Rango edad, contexto] | P0 |
| [Actor secundario] | [Quién es] | [...] | P1 |

## 2. Jobs to Be Done por Actor

### [Actor primario]

**Job funcional:** [Qué tarea concreta quiere completar]
**Job emocional:** [Cómo quiere sentirse al completarla]
**Job social:** [Cómo quiere ser percibido por otros]

**Dolores:**
- [Pain 1]
- [Pain 2]

**Ganancias esperadas:**
- [Gain 1]
- [Gain 2]

**Canales donde busca soluciones:** [Instagram / Google / WhatsApp / etc.]

## 3. Conversiones del MVP

| # | Conversión | Descripción | Módulo responsable |
|---|---|---|---|
| C1 | [Nombre] | Visitante → [acción] | [módulo] |
| C2 | [Nombre] | [actor] → [acción] | [módulo] |

## 4. Flujo de Secciones (one-pager)

Orden de secciones en el CJM del MVP:
1. [Sección 1] — [propósito]
2. [Sección 2] — [propósito]
...

## 5. Diferenciadores vs. competencia

| Diferenciador | Nosotros | Competencia |
|---|---|---|
| [Eje] | [Nuestra propuesta] | [Cómo lo hace el mercado] |

## 6. Backlog Priorizado

### MVP (lo mínimo para validar)
- [Feature 1] — [JTBD que resuelve]
- [Feature 2] — [JTBD que resuelve]

### Fase 2 (post-validación)
- [Feature A]

### Fase 3+ (escalamiento)
- [Feature X]
```

---

## USER_STORIES.md — Estructura

```markdown
# USER_STORIES.md — [Nombre del Producto]

## Épica [N]: [Nombre de la épica]

### US-[NN] — [Título corto]

**Como** [actor],  
**quiero** [acción o funcionalidad],  
**para** [beneficio o resultado esperado].

**Criterios de aceptación:**
- [ ] [Criterio concreto y verificable 1]
- [ ] [Criterio concreto y verificable 2]
- [ ] [Criterio de edge case si aplica]

**Notas técnicas:** [Restricciones o dependencias relevantes]
```

**Convenciones de numeración:**
- US-01 a US-09: módulos P0 (críticos para el MVP)
- US-10 a US-19: módulos P1 (importantes pero no bloqueantes)
- US-20 a US-29: módulos de integración y automatización
- US-30+: módulos de sesión, cookies, persistencia

---

## TECH_REQUIREMENTS.md — Estructura

```markdown
# TECH_REQUIREMENTS.md — [Nombre del Producto]

## TR-[NN] — [Nombre del requerimiento técnico]

**User story origen:** US-[NN]  
**Descripción:** [Qué debe hacer el sistema desde el punto de vista técnico]  
**Criterio técnico:** [Métrica o condición verificable — ej. latencia < 200ms, tasa de error < 0.1%]  
**Feature flag:** Sí / No — [nombre del flag si aplica]  
**Toggle A/B:** Sí / No  
**Analytics requerido:** [Qué evento trackear y dónde]
```

**Cómo identificar Requerimientos Técnicos Críticos (RTCs):**

Un TR es "crítico" (RTC) si cumple al menos uno de estos criterios:
- Si la tecnología elegida es la equivocada, requeriría reescribir módulos completos
- Tiene implicaciones de costo operativo a escala (ej. costo por render de IA)
- Requiere latencia específica que no todos los stacks pueden cumplir
- Depende de una API externa con restricciones no triviales (rate limits, formatos, autenticación)
- Es un requerimiento de compliance legal (cookies, datos personales, facturación)

---

## SPRINTS.md — Convenciones

```markdown
# SPRINTS.md — [Nombre del Producto]

## Reglas del Sprint Framework

| Parámetro | Valor |
|---|---|
| Duración | 1 semana |
| Modo | Autónomo con checkpoints |
| Checkpoint | Claude presenta resultados al final de cada tarea mayor y espera aprobación |
| Definición de done | Ver CLAUDE.md §[N] |
| Rama Git | feature/s[NN]-[descripcion-corta] |
| Memoria | Actualizar MEMORY.md al cerrar sesión, al 75% de contexto, o cuando lo pide el fundador |

**Convención de estado:**
- `[ ]` Pendiente
- `[~]` En progreso
- `[x]` Completado
- `[-]` Descartado / movido
```

---

## CLAUDE.md — Secciones mínimas requeridas

Todo proyecto debe tener un `CLAUDE.md` con al menos estas secciones:

1. **Project Overview** — qué es, objetivo principal, mercado, estado actual
2. **Tech Stack** — tabla con Layer/Technology/Rationale (marcar PENDIENTE hasta aprobación de Sub-B)
3. **Core Architecture Principles** — mínimo: modularidad, config centralizado, service layer, language convention
4. **Directory Structure** — árbol anotado (marcar PENDIENTE hasta aprobación de Sub-B)
5. **Design System** — tokens CSS + mapping al framework
6. **Configuration File Blueprint** — ejemplo comentado del config central
7. **Sprint Framework** — duración, checkpoints, definition of done
8. **Testing Conventions** — framework, scope, ubicación, comando
9. **Git Workflow** — rama main, feature branches, formato de commits
10. **External Integrations** — tabla de servicios y su estado (mocked/real)
11. **Environment Variables** — template `.env.example`
12. **Memory Management Protocol** — cuándo actualizar MEMORY.md, cómo iniciar sesión

**Regla crítica:** Marcar explícitamente con `⚠️ PENDIENTE` cualquier sección que depende de decisiones no tomadas aún. Eliminar el warning cuando la decisión se aprueba.
