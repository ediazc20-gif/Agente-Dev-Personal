# Referencia — Agente Dev Personal (Escenario 1)

## Arquitectura

```text
Usuario
  ↓
Vercel Edge CDN + HTTPS (*.vercel.app)
  ↓
React SPA (Vite build)
  ↓
Supabase (Auth + Postgres + RLS + Storage opcional)
  ↓
UptimeRobot (ping) · Sentry (errores FE)
```

**Sin VPS.** Cuando el usuario añada dominio propio: **Cloudflare DNS** → Vercel ([reference-operaciones.md](reference-operaciones.md)).

---

## Vercel

- Conectar repo GitHub; framework preset **Vite**.
- Production branch: `main`.
- Variables de entorno en **Vercel Dashboard** (no en Git):
  - `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`
  - `VITE_SENTRY_DSN` (opcional)
- URL por defecto: `https://<nombre-proyecto>.vercel.app` — **no requiere dominio comprado**.

### vercel.json (SPA)

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

---

## Supabase (free tier)

| Producto | Uso |
|---|---|
| **Database** | Postgres; migraciones en repo |
| **Auth** | Email/password, magic link, OAuth (Google, etc.) |
| **RLS** | Obligatorio: `auth.uid()` en políticas |
| **Storage** | Avatares, adjuntos — buckets con policies |
| **Edge Functions** | Solo si necesitas secretos server-side (service role) |

### Cliente frontend

```typescript
import { createClient } from "@supabase/supabase-js";

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
);
```

**Nunca** exponer `SUPABASE_SERVICE_ROLE_KEY` en `VITE_*`.

---

## Clerk (opcional — sub-tier P-C)

**Para qué sirve Clerk:** gestión de usuarios alojada (registro, login, MFA, organizaciones, invitaciones, componentes React `<SignIn />` / `<UserButton />`) sin montar pantallas auth desde cero.

**Cuándo usarlo en escenario personal:**

- Equipos / workspaces / roles por organización
- SSO o requisitos de auth que Supabase Auth complica en el tiempo disponible
- UI de cuenta lista con poco diseño custom

**Cuándo NO hace falta:** app single-user o multi-usuario simple con RLS → **Supabase Auth** basta.

**Integración típica con Supabase:**

1. Clerk como IdP; JWT template con claim `sub`.
2. Edge Function o webhook sincroniza `users` en Postgres **o** RLS con JWT de Clerk (config avanzada).
3. Documentar en README; preferir **solo Supabase** salvo brief claro.

---

## Sentry (free tier)

**Sí se puede usar** con Vercel + React:

1. Proyecto en sentry.io (plan Developer / free).
2. `@sentry/react` + init en `main.tsx`.
3. `VITE_SENTRY_DSN` en Vercel (variable de entorno).
4. Opcional: integración GitHub/Vercel en Sentry para releases.

No incluye APM pesado en free; suficiente para errores JS en producción.

---

## Cloudflare

| Situación | Acción |
|---|---|
| Solo `*.vercel.app` | HTTPS lo provee **Vercel**; Cloudflare **no** es obligatorio delante del sitio |
| Usuario quiere “siempre Cloudflare” | Crear cuenta; documentar pasos para **futuro** dominio (DNS → Vercel) |
| Dominio comprado después | Cloudflare DNS: CNAME `@` o `www` → `cname.vercel-dns.com`; SSL Full; proxy opcional |

No usar Cloudflare como sustituto de Supabase ni de Vercel hosting.

---

## UptimeRobot

- Monitor **HTTP(s)** cada 5 min a `https://<proyecto>.vercel.app`
- Opcional: ruta `/` o endpoint de health si existe
- Alertas email (free)

---

## Coste orientativo

| Servicio | Coste |
|---|---|
| Vercel Hobby | $0 |
| Supabase Free | $0 (límites de filas/ancho de banda) |
| UptimeRobot | $0 |
| Sentry Developer | $0 (cuota eventos) |
| Cloudflare | $0 |
| Clerk | $0 hasta límites MAU |
| **Total** | **~$0** |

---

## Cuándo migrar a agente-dev-empresa

Señales para **`agente-dev-empresa`**:

- Cliente exige VPS, datos en servidor propio, sin Supabase prod
- RBAC complejo multi-tenant enterprise
- Compliance que exija infra dedicada y runbook

Migración: export Postgres Supabase → self-hosted; reescribir capa API a Fastify si hace falta.
