# Project Scaffold Guide — Sub-C

Checklist operativo para inicializar el entorno desde cero.

---

## 1. Pre-check de herramientas

Verificar antes de cualquier otro paso:

```powershell
# Windows — agregar a PATH si faltan
$env:PATH = $env:PATH + ";C:\Program Files\Git\cmd;C:\Program Files\GitHub CLI"

git --version          # >= 2.40
gh --version           # >= 2.x (instalar: winget install GitHub.cli)
node --version         # >= 20.x LTS
pnpm --version         # >= 9.x (instalar: npm install -g pnpm)
```

Si `gh` no está autenticado:
```powershell
gh auth login --web --git-protocol https
# Ir a github.com/login/device y pegar el código que muestre
```

---

## 2. Crear repo en GitHub

```powershell
gh repo create [nombre-repo] --private --description "[descripción]"
# Si falla --confirm: ignorar el warning, el repo igual se crea
```

Verificar la URL en la salida: `https://github.com/[usuario]/[nombre-repo]`

---

## 3. Inicializar proyecto

### ⚠️ Path inválido para npm (Windows)

Si el directorio de trabajo tiene **espacios o mayúsculas** en el nombre, `create-next-app` falla porque usa el nombre del directorio como package name.

**Solución:** crear subdirectorio con nombre válido:

```powershell
pnpm create next-app@latest [nombre-repo] --typescript --tailwind --app --src-dir --import-alias "@/*" --no-eslint --yes
# Esto crea ./[nombre-repo]/ con el scaffold dentro
```

Luego mover los archivos de planificación al subdirectorio (ver §8).

### ⚠️ pnpm v11 en Windows — ERR_PNPM_IGNORED_BUILDS

pnpm v11+ bloquea build scripts de dependencias nativas (`sharp`). Sin el fix, **cada comando pnpm falla**.

**Fix obligatorio:** crear `pnpm-workspace.yaml` en la raíz del proyecto con:

```yaml
onlyBuiltDependencies:
  - sharp
allowBuilds:
  sharp: true
```

Luego ejecutar `pnpm install` de nuevo. Debe terminar con `Done in X.Xs`.

---

## 4. Configurar git en el subdirectorio

```powershell
Set-Location [nombre-repo]
git init
git remote add origin https://github.com/[usuario]/[nombre-repo].git
git config user.email "[email]"
git config user.name "[nombre]"
```

---

## 5. Estructura de carpetas completa

Crear todas las carpetas del árbol aprobado en Sub-B. Agregar `.gitkeep` a directorios vacíos que deben trackearse:

```powershell
$dirs = @(
  "src\components\ui",
  "src\components\modules\[modulo-1]",
  "src\components\modules\[modulo-2]",
  "src\components\shared",
  "src\config",
  "src\services",
  "src\lib\[baas]",
  "src\types",
  "src\hooks",
  "src\styles",
  "public\brand",
  "public\catalog",
  "public\downloads",
  "tests\unit"
)
foreach ($dir in $dirs) { New-Item -ItemType Directory -Force $dir | Out-Null }

# Gitkeep en directorios vacíos
$keepDirs = @("src\components\ui","src\components\shared","public\brand","public\catalog","public\downloads","tests\unit")
foreach ($dir in $keepDirs) { Set-Content "$dir\.gitkeep" "" -Encoding utf8 }
```

---

## 6. Archivos base a crear

Usar siempre la herramienta **Write** (no PowerShell `Set-Content`) para evitar UTF-8 BOM.

### `src/styles/tokens.css`
CSS custom properties del brand (extraer de BRAND.md). Ver template en `stack-proposal-template.md §3`.

### `src/app/globals.css`
Reemplazar el generado por create-next-app:
```css
@import "tailwindcss";
@import "../styles/tokens.css";

@theme {
  /* aliases semánticos que exponen las variables como utilidades Tailwind */
}

body {
  background-color: var(--color-background);
  color: var(--color-foreground);
  font-family: var(--font-body);
}
```

### `src/app/layout.tsx`
Reemplazar el generado. Puntos clave:
- Importar fuentes via `next/font/google` (no CDN — evita FOUT y mejora LCP)
- `<html lang="[idioma-mercado]">` — no "en" si el mercado es hispanoparlante
- Metadata: `title` y `description` en idioma del mercado
- `openGraph.locale`: ej. `es_CO` para Colombia

```tsx
import { [FontA], [FontB] } from "next/font/google";

const fontA = [FontA]({ variable: "--font-heading", subsets: ["latin"], weight: ["600","700"], display: "swap" });
const fontB = [FontB]({ variable: "--font-body", subsets: ["latin"], weight: ["400","600"], display: "swap" });

export const metadata = {
  title: "[Nombre] — [Tagline en idioma del mercado]",
  description: "[Descripción en idioma del mercado]",
};

export default function RootLayout({ children }) {
  return (
    <html lang="[idioma]" className={`${fontA.variable} ${fontB.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

### `src/app/page.tsx`
Placeholder mínimo en idioma del mercado. No usar el boilerplate de Next.js.

### `src/config/catalog.config.ts`
Ver blueprint completo en `stack-proposal-template.md §4`.

### Stubs tipados

Crear con interfaces mínimas que compilen sin errores:
- `src/types/catalog.types.ts` — FinishOption, FinishCategory, QuotationState, PriceRange
- `src/types/lead.types.ts` — LeadFormData, LeadRecord
- `src/types/project.types.ts` — Project, Milestone (portal cliente Fase 2)
- `src/hooks/useQuotation.ts` — estado de cotización, toggleItem, selectMaterial, complete, reset
- `src/hooks/useLeadCapture.ts` — form state, validación colombiana, submit a /api/leads
- `src/services/whatsapp.service.ts` — interface + mock que loguea sin enviar
- `src/services/ai-render.service.ts` — interface + mock que retorna error claro
- `src/services/crm.service.ts` — interface + mock
- `src/services/email.service.ts` — interface + mock
- `src/lib/[baas]/client.ts` — cliente browser del BaaS
- `src/lib/[baas]/server.ts` — cliente servidor del BaaS (para Server Actions)
- `src/lib/utils.ts` — `cn()` (clsx + tailwind-merge) + `formatCOP()` o equivalente
- `src/components/shared/SectionWrapper.tsx` — wrapper semántico con max-width
- `src/components/shared/Navbar.tsx` — logo + CTA (placeholder Sprint 1)
- `src/components/shared/Footer.tsx` — datos de contacto + links legales (placeholder)
- `tests/setup.ts` — import de testing utilities

---

## 7. `.env.example`

Documentar TODAS las variables que el proyecto necesitará, incluso las de sprints futuros:

```bash
# .env.example — [Nombre del Producto]
# Copiar a .env.local y completar con valores reales. NUNCA committear .env.local.

# [BaaS]
NEXT_PUBLIC_[BAAS]_URL=
NEXT_PUBLIC_[BAAS]_ANON_KEY=
[BAAS]_SERVICE_ROLE_KEY=

# Mensajería
[MENSAJERIA]_API_TOKEN=
[MENSAJERIA]_PHONE_ID=

# Notificaciones al asesor
ADVISOR_WHATSAPP=
ADVISOR_EMAIL=

# IA (Sprint N+)
[IA_PROVIDER]_KEY=

# Booking / Calendar
NEXT_PUBLIC_CALENDLY_URL=   # o equivalente

# CRM (Sprint N+)
CRM_API_KEY=
CRM_BASE_URL=
```

---

## 8. Mover archivos de planificación al repo

Copiar desde el directorio padre al subdirectorio del repo:

```powershell
$src = "[ruta-directorio-padre]"
$dst = "[ruta-directorio-repo]"
$files = @("CLAUDE.md","MEMORY.md","SPRINTS.md","BRAND.md","PRODUCT.md","USER_STORIES.md","TECH_REQUIREMENTS.md","STACK_RESEARCH.md")
foreach ($f in $files) { Copy-Item (Join-Path $src $f) $dst -Force }
```

---

## 9. Instalar dependencias adicionales

```powershell
pnpm add @[baas]/ssr @[baas]/[cliente] clsx tailwind-merge
# Agregar otras según el stack aprobado
```

---

## 10. Primer commit y push

**⚠️ Convención crítica:** Escribir `package.json` con la herramienta **Write**, no con PowerShell `ConvertTo-Json`. PowerShell 5.1 escribe UTF-8 con BOM, lo que rompe el parser JSON de Vercel/Node.js (error: "Unexpected token '{'").

```powershell
git add .
git commit -m "[S00] chore: project scaffold and setup"
git branch -M main
git push -u origin main
```

Si el push falla con "src refspec main does not match any": el commit fue a `master`. Ejecutar `git branch -M main` y luego `git push -u origin main`.

---

## 11. Deploy en Vercel (Hobby — desarrollo)

1. Ir a **vercel.com** → **New Project**
2. **Import Git Repository** → conectar GitHub → seleccionar `[nombre-repo]`
3. Framework Preset: **Next.js** (se detecta automáticamente)
4. Root Directory: **dejar vacío** (la raíz del repo ES el proyecto)
5. Environment Variables: agregar si hay variables necesarias para el build
6. Clic en **Deploy**

Si el deploy falla con "Unexpected token" en package.json → el archivo tiene BOM. Reescribirlo con la herramienta Write y hacer push.

Si Vercel muestra "A more recent Production Deployment has been created" → ignorar, significa que el deploy más reciente ya está activo.

---

## 12. Verificación de cierre Sub-C

```powershell
# TypeScript limpio
pnpm exec tsc --noEmit
# Debe terminar sin output (0 errores)
```

- [ ] Deploy en Vercel muestra **Ready** (verde)
- [ ] URL de preview abre la página base en el navegador
- [ ] Repo en GitHub tiene la estructura completa de carpetas
- [ ] `.env.example` documenta todas las variables de producción
- [ ] `catalog.config.ts` tiene `features`, `SECTION_ORDER` y `pricing.contingency.displayInQuote: true`
- [ ] Fundador revisa URL de preview y da luz verde para Sprint 1
