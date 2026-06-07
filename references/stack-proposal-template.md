# Stack Proposal Template — Sub-B

Formato completo para presentar la propuesta de stack al fundador.

---

## 1. Stack por Capa

```markdown
| Capa | Tecnología | Score referencia | Justificación |
|---|---|---|---|
| Framework | [Tecnología] | [N]/25 | [Qué RTC la respalda y por qué] |
| Lenguaje | [Tecnología] | Requerido | [Por qué es no negociable] |
| Styling | [Tecnología] | [N]/25 | [...] |
| UI Components | [Tecnología] | — | [...] |
| Backend/BaaS | [Tecnología] | [N]/25 | [...] |
| Package Manager | [Tecnología] | — | [...] |
| Hosting | [Tecnología] | [N]/25 | [...] |
| IA (MVP) | [Tecnología] | [N]/25 | [...] |
| IA (escala) | [Tecnología] | [N]/25 | [Cuándo migrar] |
| Mensajería | [Tecnología] | [N]/25 | [...] |
| Feature flags (módulos) | [Tecnología] | [N]/25 | [...] |
| Feature flags (A/B) | [Tecnología] | [N]/25 | [...] |
| Cookie consent | [Tecnología] | [N]/25 | [...] |
```

---

## 2. Árbol de Directorios

Template framework-agnostic. Las carpetas marcadas con `(FIJA)` no cambian independientemente del framework.

```
[nombre-repo]/
├── CLAUDE.md · MEMORY.md · SPRINTS.md · BRAND.md
├── .env.local                          ← nunca committear
├── .env.example                        ← committear
├── [framework config files]
│
├── public/
│   ├── brand/                          ← logo SVG, favicon, og-image
│   ├── catalog/                        ← assets del catálogo de producto
│   └── downloads/                      ← lead magnets (PDFs, etc.)
│
└── src/
    ├── app/ (o pages/)                 ← routing del framework
    │   ├── layout.[tsx|jsx]
    │   ├── page.[tsx|jsx]
    │   └── api/                        ← API routes del servidor
    │
    ├── components/
    │   ├── ui/                         ← base component library
    │   ├── modules/                    ← (FIJA) un folder por feature
    │   │   ├── [modulo-1]/
    │   │   ├── [modulo-2]/
    │   │   └── ...
    │   └── shared/                     ← Navbar, Footer, SectionWrapper
    │
    ├── config/
    │   └── catalog.config.ts           ← (FIJA) única fuente de verdad
    │
    ├── services/                       ← (FIJA) wrappers de APIs externas
    │   ├── whatsapp.service.ts
    │   ├── ai-render.service.ts
    │   ├── crm.service.ts
    │   └── email.service.ts
    │
    ├── lib/
    │   ├── [baas]/                     ← cliente del BaaS (browser + server)
    │   └── utils.ts
    │
    ├── types/                          ← (FIJA)
    │   ├── catalog.types.ts
    │   ├── lead.types.ts
    │   └── project.types.ts
    │
    ├── hooks/                          ← (FIJA)
    │   ├── useQuotation.ts
    │   └── useLeadCapture.ts
    │
    └── styles/
        ├── globals.css                 ← @import + @theme mapping
        └── tokens.css                  ← CSS custom properties del brand

tests/
├── unit/
└── setup.ts
```

---

## 3. Design System Tokens (CSS Custom Properties)

```css
/* src/styles/tokens.css */
:root {
  /* Brand Colors — extraer de BRAND.md */
  --color-[brand-1]: #XXXXXX;
  --color-[brand-2]: #XXXXXX;
  --color-background: #XXXXXX;
  --color-foreground: #XXXXXX;

  /* Semantic Aliases */
  --color-primary: var(--color-[brand-1]);
  --color-primary-foreground: var(--color-background);
  --color-secondary: var(--color-[brand-2]);
  --color-accent: var(--color-[accent]);
  --color-muted: #888888;
  --color-surface: #FFFFFF;

  /* Typography */
  --font-heading: '[Fuente heading]', sans-serif;
  --font-body: '[Fuente body]', sans-serif;

  /* Border Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  /* Spacing scale (8px grid) */
  --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px;
  --space-6: 24px; --space-8: 32px; --space-12: 48px; --space-16: 64px;
}
```

**Mapping Tailwind v4 (`globals.css`):**
```css
@import "tailwindcss";
@import "../styles/tokens.css";

@theme {
  --font-heading: var(--font-heading);
  --font-body: var(--font-body);
  --color-primary: var(--color-primary);
  --color-background: var(--color-background);
  --color-foreground: var(--color-foreground);
  /* ... resto de aliases semánticos */
}
```

---

## 4. catalog.config.ts Blueprint

```typescript
// src/config/catalog.config.ts
// FOUNDER NOTE: Este es el único archivo que necesitas editar para cambiar
// precios, módulos activos y orden de secciones.

export const CATALOG_CONFIG = {

  // ─── FEATURE FLAGS ─────────────────────────────────────────────
  // false + git push → módulo desaparece en < 2 minutos
  features: {
    [moduloA]: true,
    [moduloB]: false,   // activar en Sprint [N] cuando tengas [recurso]
    // ...
  } as const,

  // ─── ORDEN DE SECCIONES (A/B testing del CJM) ──────────────────
  // Reordena el array → cambia el flujo del one-pager sin tocar código
  SECTION_ORDER: [
    "[seccion-1]",
    "[seccion-2]",
    // ...
  ] as const,

  // ─── CATÁLOGO DE PRODUCTO ───────────────────────────────────────
  // FOUNDER: completa antes de Sprint [N]
  categories: [] as Array<{
    id: string; label: string; required: boolean;
    baseImage: string;  // imagen base del espacio/producto en estado neutro
    options: Array<{
      id: string; label: string;
      layerImage: string;  // PNG con fondo transparente
      available: boolean;
    }>;
  }>,

  // ─── RESTRICCIONES DE COMPATIBILIDAD ───────────────────────────
  restrictions: [] as Array<{ ifSelected: string; thenDisable: string[] }>,

  // ─── LÓGICA DE PRECIO ──────────────────────────────────────────
  // FOUNDER: defines los valores. Claude implementa la fórmula cuando la recibes.
  // El motor calcula priceMin y priceMax — nunca un precio fijo.
  pricing: {
    taxRate: 0.19,
    currency: "COP",   // ajustar al mercado
    contingency: {
      rate: 0.10,
      label: "[Descripción de imprevistos para el usuario]",
      disclaimer: "[Texto de disclaimer técnico]",
      displayInQuote: true as const,  // NUNCA false — regla de negocio
    },
  },

} as const;

export type CatalogConfig = typeof CATALOG_CONFIG;
```

---

## 5. APIs Externas — Tabla de servicios

```markdown
| Servicio | Archivo | Sprint activo | Costo estimado |
|---|---|---|---|
| [BaaS] | `src/lib/[baas]/` | Sub-C | Free tier hasta [N] usuarios |
| [Mensajería] | `src/services/mensajeria.service.ts` | Sprint [N] | ~$[X]/mensaje |
| [IA] | `src/services/ai-render.service.ts` | Sprint [N] | $[X]/render |
| [CRM] | `src/services/crm.service.ts` | Sprint [N]+ | Según plan |
| [Calendar] | `src/components/modules/calendar-booking/` | Sprint [N] | Free embed |
```

**Regla:** Todos los servicios arrancan como mocks. Se conectan al real en el sprint especificado.

---

## 6. Estimación de Costos

### MVP (sin IA activa)

| Servicio | Plan | 100 sesiones | 1.000 sesiones | 5.000 sesiones |
|---|---|---|---|---|
| Hosting | Hobby/Free | $0 | $0 | $[N] (Pro) |
| BaaS | Free tier | $0 | $0 | $[N] |
| Mensajería | Pay-per-use | ~$[N] | ~$[N] | ~$[N] |
| **Total MVP** | | **$[N]/mes** | **$[N]/mes** | **$[N]/mes** |

### Con IA activa (Sprint [N]+)

| Servicio | 100 sesiones | 1.000 sesiones | 5.000 sesiones |
|---|---|---|---|
| IA renders ([X]% uso, [N]px) | $[N] | $[N] | $[N] |
| Total incremental | +$[N] | +$[N] | +$[N] |

**Metodología de cálculo:**
- Renders IA = sesiones × % uso del feature × costo/render
- costo/render = precio/megapixel × (ancho × alto / 1,000,000)
- Mensajería = sesiones × tasa de conversión × costo/conversación

---

## 7. BLOQUEO DURO

Al presentar Sub-B, incluir siempre esta sección explícita:

```markdown
## Decisiones requeridas (fundador responde antes de Sub-C)

| # | Pregunta | Opciones |
|---|---|---|
| 1 | ¿Apruebas el stack completo del §1? | Aprobar / Ajustar |
| 2 | ¿[Decisión específica del proyecto]? | [Opción A] / [Opción B] |
| 3 | ¿[Nombre del repo en GitHub]? | [Opción 1] / [Opción 2] |
| 4 | ¿[Pregunta sobre lógica de precio]? | [Opción A] / Fundador define |

**Sin estas 4 respuestas, Sub-C no arranca. No se escribe ninguna línea de código.**
```
