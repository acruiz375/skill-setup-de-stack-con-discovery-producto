---
name: setup-de-stack-con-discovery-producto
description: Use when starting a new digital product with no defined tech stack — covers product discovery (JTBD + user stories), real-case stack research (RTCs scored 1–5), evidence-based stack proposal with founder approval gate, and full project scaffold with first deploy.
---

# Setup de Stack con Discovery de Producto

Metodología de 4 fases para ir de idea a entorno desplegado. Cada decisión técnica se justifica con casos reales documentados, no con opinión.

## Cuándo usar

- Producto nuevo desde cero, stack no definido
- El fundador / líder no es desarrollador full-time (el código debe ser excepcionalmente legible)
- El producto tiene requerimientos técnicos no triviales (motores de cálculo, IA, integraciones, configuradores)
- Se requiere aprobación del fundador en cada fase antes de avanzar

## Cuándo NO usar

- Stack ya aprobado → ir directo a Sub-C (scaffold)
- Feature adicional sobre base existente
- Discovery de producto ya existe documentado

---

## Las 4 Fases

### Sub-A — Discovery de Producto

**Entregables:** `PRODUCT.md` · `USER_STORIES.md` · `TECH_REQUIREMENTS.md`
**Bloqueo:** Sin discovery completo no se investiga el stack.

1. Mapear actores y segmentos con lente JTBD
2. Definir jobs funcionales, emocionales y sociales por actor
3. Definir conversiones del MVP y flujo de secciones de la plataforma
4. Escribir user stories numeradas (US-01…) con criterios de aceptación
5. Mapear requisitos técnicos desde las user stories (TR-01…)
6. Marcar feature flags y toggles A/B por requisito técnico
7. Priorizar backlog: MVP | Fase 2 | Fase 3+

> Estructura detallada de cada archivo en `references/product-discovery-template.md`

---

### Sub-A2 — Investigación de Casos Reales

**Entregables:** `STACK_RESEARCH.md`
**Propósito:** Ningún stack se propone sin evidencia concreta de cómo otros lo resolvieron.

1. Identificar Requerimientos Técnicos Críticos (RTCs) desde `TECH_REQUIREMENTS.md`
   — Un RTC es cualquier requerimiento que si se elige mal impacta la arquitectura entera o el costo operativo.
2. Para cada RTC: buscar **5 casos reales documentados** (blogs técnicos, GitHub, case studies, post-mortems)
3. Puntuar cada caso en **5 criterios (1–5)**: Relevancia · Equipo · Velocidad · Resultado · Replicabilidad
4. Rankear casos por RTC → caso ganador informa la tecnología a proponer
5. Redactar conclusión por RTC: tecnología recomendada + justificación numérica
6. Tabla de conclusiones globales: tecnologías que aparecen consistentemente en los casos mejor puntuados

> Rúbrica completa + formato de STACK_RESEARCH.md en `references/stack-research-template.md`

---

### Sub-B — Propuesta de Stack

**Entregables:** tabla de stack aprobada · árbol de dirs · design tokens · config blueprint · estimación de costos

**🔴 BLOQUEO DURO — Sin aprobación explícita del fundador en todas las decisiones, cero líneas de código.**

Presentar en este orden:
1. **Stack por capa** — tabla: Capa · Tecnología · Score de referencia · Justificación (qué RTC la respalda)
2. **Árbol de directorios** — adaptado al framework aprobado, con módulos fijos del sistema
3. **Design system tokens** — CSS custom properties + mapping al framework de estilos
4. **Blueprint del config central** — única fuente de verdad para reglas de negocio y feature flags
5. **APIs externas** — tabla: servicio · archivo de servicio · sprint en que se activa
6. **Estimación de costos** — a 100, 1.000 y 5.000 sesiones/mes (separar MVP de con IA activa)
7. **Lista de decisiones pendientes** — preguntas que el fundador debe responder antes de Sub-C

> Formato detallado de cada sección en `references/stack-proposal-template.md`

---

### Sub-C — Setup del Entorno

**Inicia:** solo tras aprobación explícita de Sub-B.

1. Verificar herramientas disponibles (git, gh CLI, node, package manager)
2. Crear repo en GitHub (privado) y configurar remote
3. Scaffold del proyecto con stack aprobado
4. Crear estructura de carpetas completa según arquitectura
5. Crear `src/styles/tokens.css` con design tokens del brand
6. Crear `src/app/globals.css` con imports + @theme mapping
7. Crear layout raíz con Google Fonts (o equivalente)
8. Crear `src/config/catalog.config.ts` con feature flags y SECTION_ORDER
9. Crear stubs tipados: types · hooks · services · lib/BaaS
10. Crear `.env.example` con todas las variables requeridas
11. Primer commit (`[S00] chore: project scaffold`) + push a `main`
12. Conectar repo a hosting aprobado (Vercel / Railway / equivalente)
13. Verificar que el deploy muestra Ready con página base
14. **Checkpoint: fundador revisa URL de preview y da luz verde para Sprint 1**

> Checklist detallado + fixes de entorno en `references/project-scaffold-guide.md`

---

## Reglas de Oro (nunca violar)

| Regla | Qué significa en la práctica |
|---|---|
| Cero código antes de aprobación de stack | Sub-B tiene BLOQUEO duro — no se negocia |
| Un solo archivo de verdad | Precios, flags, reglas de negocio: un config file editado solo por el fundador |
| Nunca asumir fórmulas de precio | El fundador define la lógica; Claude la implementa cuando la recibe |
| Precio siempre gateado | No mostrar precio antes de capturar datos de contacto |
| Contingencia siempre visible | `displayInQuote: true` — nunca ocultar al usuario final |
| Código en inglés, copy en idioma del mercado | Variables, funciones, archivos: inglés. UI y mensajes: idioma del usuario final |
| Aprobación por fase, no por proyecto | Cada sub-objetivo requiere green light independiente antes de avanzar |
| Modularidad absoluta | Cada feature es un módulo toggle on/off sin tocar otros módulos |

---

## Artefactos de Sesión Obligatorios

Crear al inicio de cada proyecto antes de cualquier código:

| Archivo | Propósito |
|---|---|
| `CLAUDE.md` | Reglas de arquitectura + principios no negociables del proyecto |
| `MEMORY.md` | Snapshot de sesión — leer al inicio de cada sesión nueva |
| `SPRINTS.md` | Estado de tareas activas + backlog priorizado |
| `BRAND.md` | Design system: paleta, tipografía, iconografía, tono de voz |
| `.env.example` | Template de variables de entorno (nunca committear el .env.local real) |
| `catalog.config.ts` | Única fuente de verdad para precios, flags y reglas de negocio |

**Orden de lectura al iniciar sesión:** `CLAUDE.md` → `MEMORY.md` → `SPRINTS.md`

---

## Checkpoint Protocol

Al completar cada sub-objetivo Claude debe:
1. Resumir qué se construyó en 3–5 bullets
2. Listar archivos creados o modificados
3. Declarar el siguiente paso concreto
4. Esperar aprobación explícita antes de continuar

---

## Verificación al cerrar Sub-C

- [ ] `pnpm tsc --noEmit` (o equivalente) pasa sin errores de TypeScript
- [ ] Deploy en hosting muestra página base sin error de build
- [ ] URL de preview accesible desde el navegador
- [ ] Repo en GitHub tiene la estructura de carpetas completa
- [ ] `.env.example` documenta todas las variables necesarias para producción
- [ ] `catalog.config.ts` tiene feature flags y SECTION_ORDER implementados

---

## Archivos de referencia

| Archivo | Cuándo leer |
|---|---|
| `references/product-discovery-template.md` | Al iniciar Sub-A — estructura de PRODUCT.md, USER_STORIES.md, TECH_REQUIREMENTS.md |
| `references/stack-research-template.md` | Al iniciar Sub-A2 — rúbrica de scoring, formato de STACK_RESEARCH.md |
| `references/stack-proposal-template.md` | Al preparar Sub-B — formato de propuesta, blueprint de config, estimación de costos |
| `references/project-scaffold-guide.md` | Al ejecutar Sub-C — herramientas, scaffold, archivos base, deploy, fixes de entorno |

## Related Skills

- `writing-prds`
- `writing-specs-designs`
- `technical-roadmaps`
- `jobs-to-be-done`
- `finishing-a-development-branch`
- `vibe-coding`
