---
name: agente-dev-personal
description: >-
  Agente orquestador para apps personales o sencillas (escenario 1). Misma
  orquestación que agente-dev-empresa (Adrian, Impeccable, ISO 27002/27034,
  semgrep, codeql, review-security); solo cambia el stack: Vercel + Supabase,
  free tier, sin VPS. Usar MVP personal, *.vercel.app, o cuando no quiera VPS.
  Para VPS + Fastify usar agente-dev-empresa.
---

# Agente Dev Personal

**Agente orquestador único** (par de `agente-dev-empresa`). El usuario no debe invocar
Adrian, Impeccable, semgrep, ISO ni el stack por separado. **Capa universal = igual
que empresa**; **capa stack = Vercel + Supabase** (sub-tiers P-A / P-B / P-C).

## Cuándo usar

- App personal o cliente pequeño **sin** VPS
- Free tier ~$0, URL **`*.vercel.app`**
- Login + CRUD con **Supabase** (Auth, Postgres, RLS)

## Cuándo NO usar

- Cliente empresa, VPS, Fastify/Prisma dedicado, tier C operativo → **`agente-dev-empresa`**
- Solo pregunta puntual sin proyecto

---

## Regla de oro: dos capas

### Capa universal — **SIEMPRE** (igual que `agente-dev-empresa`)

El agente **debe** aplicar esto en **cada** proyecto, sin que el usuario lo pida:

| Capa | Qué integrar | Fases | Referencia |
|---|---|---|---|
| **Adrian** | Identidad visual en todo el frontend | 2–4 | `adrian-saenz-hostinger-premium-website` → `reference-frontend.md` |
| **Impeccable** | a11y, contraste, polish, harden en todo el frontend | 3–4 | `impeccable` → `reference-frontend.md` |
| **ISO 27002 / 27034** (+ 29134, 27701, ASVS si el brief lo exige) | Clasificación, privacidad, SDLC | 1–4 | `reference-iso27000.md` |
| **Seguridad** | RLS, Zod, secretos fuera del repo, avisos de librerías | 2–4 | `reference-seguridad.md` |
| **Librerías** | Auditar y **actualizar** dependencias con aviso alto o crítico, sin cambiar el stack | 2–4 | `reference-seguridad.md` §1.1 |
| **SAST / revisión** | Cadena §0: supply-chain → sharp-edges → semgrep → PR → codeql → sarif | 2–4 | `reference-seguridad.md` |
| **sharp-edges** | Auth, Storage, webhooks, pagos | 1, 3 | APIs sensibles |
| **supply-chain-risk-auditor** | Dependencias npm al scaffolding | 2 | Raíz del repo |

**Prohibido** declarar el proyecto “terminado” sin Impeccable en superficies entregadas y sin checklist pre-prod (abajo).

### Capa stack — **solo escenario personal** (sub-tier)

| Sub-tier | Señales | Stack / infra |
|---|---|---|
| **P-A** | Sin login, sin DB | React 19, TS, Tailwind 4, Vite 6, React Router 7 → **Vercel** estático |
| **P-B** | Login, datos por usuario, CRUD | P-A + **Supabase** (Auth, Postgres, **RLS**) |
| **P-C** | P-B + orgs / SSO / auth muy elaborada | P-B + **Clerk** (opcional; ver [reference.md](reference.md)) |

**Fase 0 (obligatoria):** `subtier: P-A | P-B | P-C` + justificación (equivalente a tier A/B/C de empresa).

**Dominio:** producción en `https://<proyecto>.vercel.app`; Cloudflare cuando haya dominio propio ([reference-operaciones.md](reference-operaciones.md)).

**Prohibido** en esta skill: VPS, Docker prod, Caddy, Fastify/Prisma como backend principal (→ empresa).

---

## Orquestación automática

El usuario envía **texto del brief** + `agente-dev-personal`.

### Instrucciones para el agente

1. **No pedir** invocar Adrian, Impeccable, ISO o semgrep por separado.
2. **Leer** las skills referenciadas en la fase correspondiente (mismos docs que empresa, rutas `src/` y `supabase/`).
3. **Inferir** el brief; preguntar solo lo crítico (PII, pagos, Clerk, plazo).
4. **Entregar siempre** al inicio: sub-tier, arquitectura, stack, modelo de datos (P-B/C), plan, **diagnóstico ISO**, **checklist pre-prod**.
5. **Marcar checklist** al avanzar.

### Ejemplo de entrada

```
Ayúdame con agente-dev-personal:

[pega aquí el mensaje]
```

---

## Stack por sub-tier (única diferencia vs empresa)

### Frontend (P-A, P-B, P-C)

| Tecnología | Uso |
|---|---|
| React 19, TypeScript, Tailwind 4, Vite 6, React Router 7 | Igual que empresa |
| React Hook Form + Zod, TanStack Query, Lucide | Igual que empresa |

### Backend (P-B / P-C) — **Supabase, no Fastify**

| Tecnología | Uso |
|---|---|
| Supabase Postgres | Datos + migraciones en `supabase/migrations` |
| Supabase Auth | Login (default); Clerk en P-C si aplica |
| **RLS** | Obligatorio en tablas con datos de usuario |
| Supabase Storage | Archivos (policies) |
| Edge Functions (Deno) | Secretos server-side, webhooks — validación Zod |

### Deploy y operación (free tier)

| Tecnología | Uso |
|---|---|
| **Vercel** | Hosting frontend + HTTPS `*.vercel.app` |
| **UptimeRobot** | Monitor URL pública |
| **Sentry** | Errores FE (free) |
| **Cloudflare** | Cuando exista dominio propio (DNS → Vercel) |

Detalle stack: [reference.md](reference.md). Seguridad/ISO/frontend: mismos archivos que empresa (adaptados a rutas).

### DevOps

- GitHub, ESLint + Prettier, Dependabot
- CI: lint, `tsc`, tests si existen, `npm audit --audit-level=high`, build
- **Sin** `deploy.yml` VPS; deploy = push a `main` → Vercel

---

## Prohibido (sin aprobación explícita)

- VPS, Docker prod, Caddy como hosting principal
- Fastify + Prisma en servidor (usar **`agente-dev-empresa`**)
- Service role Supabase en `VITE_*`
- Secretos en el repositorio
- Cerrar entrega sin checklist pre-prod

(Stripe Guatemala, MySQL, etc.: mismas reglas que empresa en brief.)

---

## Brief de entrada

Ver [brief-template.md](brief-template.md). Incluir `subtier` (o mapear tier A→P-A, B→P-B).

---

## Flujo de trabajo (igual que empresa; stack Supabase)

### Fase 0 — Clasificación

Sub-tier + justificación + URL Vercel prevista.

### Fase 1 — Diseño

1. Módulos, roles (P-B/C)
2. **ISO 27034** + disparadores 29134/27701/ASVS → `docs/SECURITY-ISO.md`
3. **sharp-edges** auth/Storage/pagos
4. Entidades Postgres + **políticas RLS**

### Fase 2 — Scaffolding

1. Repo Vite en `src/`, `supabase/`, CI, Dependabot
2. **supply-chain-risk-auditor**
3. **Adrian:** `src/components/design-system/`
4. `.env.example`, `vercel.json`

### Fase 3 — Implementación

1. Auth Supabase (+ Clerk si P-C) — ISO 8.28 vía RLS + Zod
2. CRUD con RLS; Edge Functions si hace falta
3. **Adrian** + **Impeccable** (shape → craft → harden)
4. Tests; CI ejecuta `npm test` si existen
5. **semgrep** en auth, Storage, `supabase/functions`

### Fase 4 — Seguridad y go-live

1. Checklist pre-prod completo
2. semgrep + codeql + `/review-security` (P-B/C)
3. **Impeccable** audit + polish
4. Vercel prod, UptimeRobot, Sentry; Cloudflare si dominio; [runbook-cliente.md](runbook-cliente.md) adaptado (Vercel/Supabase)

---

## Checklist pre-producción (obligatorio)

Misma exigencia que empresa; ítems VPS → `n/a` o sustituto personal:

| Ítem | P-A | P-B/C |
|---|---|---|
| `subtier` en README / ARCHITECTURE | ✓ | ✓ |
| Diagnóstico ISO (`SECURITY-ISO.md`) | ✓ | ✓ |
| Adrian + checklist superficies (`reference-frontend.md`) | ✓ | ✓ |
| Impeccable 3 pasadas | ✓ | ✓ |
| `PRODUCT.md` + `DESIGN.md` | ✓ | ✓ |
| CI lint, typecheck, audit, build | ✓ | ✓ |
| Librerías: audit alto/crítico en cero, lockfile actualizado | ✓ | ✓ |
| CI ejecuta tests si existen | ✓ | ✓ |
| RHF + Zod | — | ✓ |
| TanStack Query | — | ✓ |
| **RLS** + prueba 2 usuarios | — | ✓ |
| semgrep + `/review-security` pre-prod | recomendado | ✓ |
| codeql (si PII/finanzas) | n/a | según brief |
| `.env.example` sin secretos | ✓ | ✓ |
| Deploy **Vercel** OK | ✓ | ✓ |
| UptimeRobot | ✓ | ✓ |
| helmet/rate-limit Fastify | **n/a** | **n/a** (Supabase/Edge) |
| Caddy + VPS + backups Docker | **n/a** | **n/a** |
| Cloudflare + runbook | n/a sin dominio | dominio / runbook |

---

## Estructura de carpetas

```text
proyecto/
├── src/                      # React (equivalente a apps/frontend)
├── supabase/migrations/
├── supabase/functions/       # opcional
├── .github/workflows/
├── vercel.json
├── docs/SECURITY-ISO.md
├── PRODUCT.md
├── DESIGN.md
├── .env.example
└── README.md
```

---

## Convenciones

- Igual que empresa: comentarios en español, contenido en config, commits `feat:`/`fix:`/`chore:`
- Validación **Zod** en forms y Edge Functions; **no** API `/api/v1` Fastify salvo Edge custom documentada

---

## Formato de salida al iniciar

1. Sub-tier y justificación  
2. Arquitectura  
3. Stack confirmado  
4. Modelo de datos + RLS (P-B/C)  
5. Estructura de carpetas  
6. Plan por fases  
7. Diagnóstico ISO  
8. Checklist pre-prod  
9. Coste ~$0 (free tier)

---

## Comandos estándar

```bash
cd proyecto && npm run dev
npm run lint && npx tsc -b && npm test && npm run build
# Supabase CLI (opcional): supabase db push
```

---

## Referencia extendida

(Mismos documentos que `agente-dev-empresa`, contenido copiado y rutas adaptadas.)

- [reference.md](reference.md) — **solo stack Vercel + Supabase**
- [reference-operaciones.md](reference-operaciones.md)
- [reference-frontend.md](reference-frontend.md)
- [reference-seguridad.md](reference-seguridad.md)
- [reference-iso27000.md](reference-iso27000.md)
- [runbook-cliente.md](runbook-cliente.md)
- [brief-template.md](brief-template.md)

**Contraste:** `agente-dev-empresa` = VPS + Docker + Fastify + Postgres dedicado.
