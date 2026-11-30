# CLAUDE.md — Focus Gym Web

Contexto para Claude Code y para cualquier persona que desarrolle este proyecto. Léelo completo antes de escribir código. Los detalles viven en `docs/`.

## Qué es

App web propia de Focus Gym (una sucursal, ~200 socios, 2 coaches), estilo Smart Fit, que el socio abre desde el celular y puede instalar como app desde el navegador (PWA). No se publica en App Store ni Play Store.

Tres roles: **admin**, **socio** y **coach**. Cada coach solo ve a sus propios clientes. No todos los socios tienen coach.

El gym ya tiene un sistema con base de datos **MySQL en una PC local**. La app **nunca** consulta esa base en vivo: un script de sincronización que corre en esa PC la lee en solo lectura y empuja socios, asistencias y membresías a la API de la app. Ver `docs/SINCRONIZACION.md`.

## Documentos

| Archivo | Para qué |
|---|---|
| `docs/ALCANCE.md` | Qué incluye y qué NO incluye esta etapa. Revisar antes de agregar cualquier funcionalidad. |
| `docs/ARQUITECTURA.md` | Stack, estructura de carpetas, módulos, PWA, push, cron. |
| `docs/MODELO_DATOS.md` | Tablas, relaciones y campos. |
| `docs/SINCRONIZACION.md` | Script en la PC del gym y endpoints de ingesta. |
| `docs/REGLAS.md` | Semáforo, rachas, mensajes, sugerencias de carga, estancamiento. Valores por defecto. |
| `docs/ROLES_Y_PERMISOS.md` | Quién ve y hace qué. |
| `docs/ROADMAP.md` | Fases y tareas en orden. |
| `docs/PENDIENTES.md` | Decisiones abiertas. No inventes respuestas a lo que está ahí. |

## Stack

- TypeScript en modo estricto.
- Next.js (App Router) como PWA instalable.
- Tailwind CSS.
- PostgreSQL con **Drizzle ORM** (migraciones con `drizzle-kit`).
- Zod para validar toda entrada (formularios, API, sincronización).
- Web Push (VAPID) + bandeja interna de avisos.
- Monolito modular: un solo proyecto Next.js con módulos separados por dominio.
- Un cron diario que ejecuta las reglas (ver `docs/REGLAS.md`).
- Videos de ejercicios: YouTube en modo "no listado", embebidos.

## Reglas para trabajar en este repo

1. **Respeta el alcance.** Si algo está en "Fuera de esta etapa" de `docs/ALCANCE.md` (carrito, pagos en línea, Mercado Pago, fotos, medidas corporales, lesiones, revisión de videos del socio), no lo construyas aunque parezca fácil.
2. **Independiente del proveedor.** Hosting, base de datos y dominio están pendientes. Nada de SDKs propietarios (Supabase client, Vercel KV, etc.). Solo `DATABASE_URL` de Postgres estándar y variables de entorno. Si una funcionalidad necesita un servicio externo, encapsúlala detrás de una interfaz en `src/lib/`.
3. **Marca sin definir.** Logo, colores y tipografía llegan después. Usa solo los tokens de `src/styles/tokens.css` / `tailwind.config` (`brand-primary`, `brand-secondary`, etc.). Nunca escribas colores directos en componentes.
4. **Permisos en el servidor.** Cada consulta de un coach se filtra por `coach_id`. Nunca confíes en el cliente para filtrar. Ver `docs/ROLES_Y_PERMISOS.md`.
5. **Datos del gym = solo lectura.** Lo que llega por sincronización (socios, asistencias, membresías) no se edita desde la app. La app guarda sus propios datos en tablas separadas.
6. **Umbrales configurables.** Ningún número de `docs/REGLAS.md` va fijo en el código: se leen de la tabla `settings` con su valor por defecto.
7. **No es IA.** En textos de la interfaz y en el código, las sugerencias son "cálculos automáticos". El coach siempre aprueba antes de que el socio vea una sugerencia de carga.
8. **Español de México** en toda la interfaz. Nombres de código (variables, tablas, funciones) en inglés.
9. **Datos personales mínimos.** Solo nombre, ID de socio, correo y teléfono. Cumplir con el aviso de privacidad (LFPDPPP).
10. **Mobile first.** El socio usa la app desde el celular; los paneles de coach y admin deben funcionar en celular y verse bien en escritorio.

## Convenciones

- Módulos en `src/modules/<modulo>/` con `schema.ts` (tablas Drizzle), `service.ts` (lógica), `queries.ts` (lecturas), `actions.ts` (Server Actions) y `validators.ts` (Zod). Un módulo no importa tablas de otro: usa su `service`.
- Server Components por defecto; `"use client"` solo cuando haga falta interactividad.
- Mutaciones con Server Actions; rutas `src/app/api/` solo para sync, cron, push y webhooks.
- Fechas en UTC en la base; se muestran en `America/Mexico_City`.
- Pesos en kilogramos con un decimal.
- Commits en español, en imperativo y cortos (`Agrega semáforo al panel del coach`).
- Toda regla del cron lleva prueba unitaria con casos límite.

## Comandos

> El proyecto aún no está inicializado. Estos son los comandos esperados una vez que se cree (fase 0 de `docs/ROADMAP.md`).

```bash
git clone https://github.com/burgooss/Focus-gym-app-web.git
cd Focus-gym-app-web
cp .env.example .env.local      # llenar variables
pnpm install
docker compose up -d db         # Postgres local para desarrollo
pnpm db:migrate                 # drizzle-kit migrate
pnpm db:seed                    # datos de prueba (socios, coach, admin)
pnpm dev                        # http://localhost:3000

pnpm lint
pnpm typecheck
pnpm test                       # Vitest
pnpm test:e2e                   # Playwright
pnpm rules:run                  # ejecuta el cron de reglas a mano
```

## Variables de entorno

```
DATABASE_URL=postgres://...
AUTH_SECRET=                  # firma de sesiones
SYNC_API_TOKEN=               # token compartido con el script de la PC del gym
CRON_SECRET=                  # protege /api/cron/*
VAPID_PUBLIC_KEY=
VAPID_PRIVATE_KEY=
VAPID_SUBJECT=mailto:...
EMAIL_PROVIDER_API_KEY=       # para códigos de acceso (proveedor pendiente)
APP_URL=http://localhost:3000
TZ_GYM=America/Mexico_City
```
