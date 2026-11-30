# Arquitectura

## Vista general

```
 PC del gym (local)                         Nube (proveedor pendiente)
┌──────────────────────┐   HTTPS + token   ┌─────────────────────────────────┐
│ MySQL del sistema    │                   │ Next.js (App Router, PWA)       │
│ actual del gym       │                   │  ├─ UI socio / coach / admin    │
│        ▲ solo lectura│                   │  ├─ Server Actions              │
│ sync-agent (Node)    │ ───── POST ─────▶ │  ├─ /api/sync/*  (ingesta)      │
│ Programador de tareas│                   │  ├─ /api/cron/*  (reglas)       │
└──────────────────────┘                   │  └─ /api/push/*  (suscripción)  │
                                           │            │                    │
                                           │            ▼                    │
                                           │      PostgreSQL (Drizzle)       │
                                           └─────────────────────────────────┘
                                                        │ Web Push (VAPID)
                                                        ▼
                                              Celular del socio / coach
```

- La app **nunca** se conecta a la MySQL del gym. Solo recibe lo que el `sync-agent` le empuja.
- Todo vive en un solo proyecto Next.js (monolito modular). El `sync-agent` es un paquete aparte dentro del mismo repo.

## Stack

| Pieza | Elección | Nota |
|---|---|---|
| Lenguaje | TypeScript estricto | |
| Framework | Next.js App Router | Server Components + Server Actions |
| Estilos | Tailwind CSS | Tokens de marca en CSS variables |
| BD | PostgreSQL | Cualquier proveedor; solo `DATABASE_URL` |
| ORM | Drizzle + drizzle-kit | Ligero, tipado, SQL explícito, sin motor binario |
| Validación | Zod | Formularios, API y sync |
| Auth | Sesiones propias en cookie httpOnly (o Auth.js con proveedor de credenciales) | Ver "Autenticación" |
| Push | `web-push` (VAPID) | Sin Firebase |
| Gráficas | Recharts | Progreso del socio y reportes |
| Pruebas | Vitest + Playwright | |
| Gestor de paquetes | pnpm | |
| Cron | Llamada HTTP diaria a `/api/cron/daily` | Desde el cron del proveedor o un GitHub Action; el código no depende de cuál |

## Estructura de carpetas

```
.
├─ CLAUDE.md
├─ docs/
├─ drizzle/                    # migraciones generadas
├─ public/
│  ├─ manifest.webmanifest
│  ├─ icons/                   # íconos placeholder hasta tener marca
│  └─ sw.js                    # service worker (push + caché básico)
├─ src/
│  ├─ app/
│  │  ├─ (public)/             # inicio, catálogo, membresías, términos, privacidad
│  │  ├─ (auth)/               # login socio, login staff
│  │  ├─ app/                  # área del socio: hoy, rutina, progreso, avisos, perfil
│  │  ├─ coach/                # clientes, semáforo, evaluaciones, rutinas, plantillas, sugerencias, biblioteca
│  │  ├─ admin/                # coaches, socios, reporte, membresías, catálogo, ajustes
│  │  └─ api/
│  │     ├─ sync/              # ingesta desde la PC del gym
│  │     ├─ cron/              # reglas diarias
│  │     └─ push/              # alta/baja de suscripciones
│  ├─ modules/
│  │  ├─ members/              # socios (espejo del gym) + cuentas de socio
│  │  ├─ coaches/              # perfil de coach, asignaciones
│  │  ├─ routines/             # ejercicios, biblioteca, rutinas, plantillas, registros de peso
│  │  ├─ attendance/           # asistencias sincronizadas, ritmo, rachas
│  │  ├─ evaluations/          # evaluación inicial y mensual
│  │  ├─ rules/                # motor de reglas del cron (puro, testeable)
│  │  ├─ notifications/        # bandeja interna + push
│  │  ├─ catalog/              # productos y membresías informativas
│  │  ├─ memberships/          # membresías y pagos (espejo del gym)
│  │  ├─ sync/                 # validación e upsert de lo que llega del gym
│  │  ├─ admin/                # reportes, ajustes
│  │  └─ payments/             # vacío: reservado para etapa 2
│  ├─ lib/
│  │  ├─ db/                   # cliente Drizzle, schema raíz
│  │  ├─ auth/                 # sesiones, guards por rol
│  │  ├─ push/                 # envoltura de web-push
│  │  ├─ email/                # interfaz EmailSender (proveedor pendiente)
│  │  └─ time.ts               # zona horaria del gym
│  └─ styles/
│     └─ tokens.css            # variables de marca (placeholder)
├─ sync-agent/                 # script que corre en la PC del gym
└─ tests/
```

## Módulos y fronteras

- Cada módulo expone funciones desde `service.ts`. Otro módulo no lee sus tablas directo.
- `rules/` es lógica pura: recibe datos (asistencias, registros, ajustes) y devuelve decisiones (cambiar semáforo, crear aviso, crear sugerencia). Quien persiste es el cron. Así se prueba sin base de datos.
- `sync/` es la única puerta de entrada de datos del gym.

## Autenticación

- **Socio:** ingresa su ID de socio y su correo. El servidor verifica que el par exista en los datos sincronizados y que el socio tenga membresía activa o reciente. Recomendado: enviar un código de 6 dígitos al correo para confirmar que es suyo (evita que alguien entre conociendo ID y correo ajeno). Ver `PENDIENTES.md` (proveedor de correo).
- **Coach y admin:** correo + contraseña (hash con argon2 o bcrypt). El admin crea las cuentas de coach.
- Sesión en cookie httpOnly, `SameSite=Lax`, `Secure` en producción. Duración larga para socios (60 días) porque usan la app instalada.
- Guards por rol en `src/lib/auth/` (`requireMember`, `requireCoach`, `requireAdmin`) usados en layouts y en cada Server Action.

## PWA

- `manifest.webmanifest` con `display: standalone`, íconos placeholder, `theme_color` desde los tokens.
- Service worker propio (`public/sw.js`) para: recibir push, mostrar notificación, abrir la ruta indicada, y caché básico del shell. No se requiere modo offline completo en esta etapa.
- Pantalla de "Instalar app" con instrucciones distintas para Android (botón nativo `beforeinstallprompt`) y iPhone (Compartir → Agregar a inicio).

## Notificaciones

- Cada aviso se guarda primero en la bandeja (`notifications`) y luego se intenta el push a todas las suscripciones del usuario.
- Si el push falla con 404/410, se borra la suscripción.
- En iPhone el push solo funciona con la app instalada y iOS 16.4+. La bandeja interna siempre funciona.
- Límite de envíos por usuario (ver `REGLAS.md`) para no saturar.

## Cron diario

- `POST /api/cron/daily` protegido con `CRON_SECRET`. Se ejecuta una vez al día (sugerido 06:00 hora del gym).
- Pasos: recalcular ritmo y semáforo → rachas y felicitaciones → mensajes por ausencia → aviso a coach → sugerencias de carga → estancamiento → membresías por vencer.
- Idempotente: si corre dos veces el mismo día no duplica avisos (clave única por regla + usuario + fecha).
- Registra cada corrida en `rule_runs`.

## Marca (placeholder)

`src/styles/tokens.css`:

```css
:root {
  --brand-primary: #111827;     /* placeholder */
  --brand-secondary: #f59e0b;   /* placeholder */
  --brand-bg: #ffffff;
  --brand-fg: #111827;
  --brand-font: ui-sans-serif, system-ui, sans-serif;
}
```

Tailwind mapea estas variables a `brand-*`. Cuando llegue la marca solo se cambian estos valores, el logo en `public/` y los íconos del manifest.

## Despliegue (pendiente de proveedor)

El código no depende del proveedor. Requisitos mínimos de cualquier opción:

- Ejecutar Next.js (Node 20+).
- PostgreSQL 15+.
- HTTPS (obligatorio para PWA y push).
- Algún mecanismo para llamar una URL una vez al día.

Opciones en evaluación: Vercel + Supabase (propuesta), Neon, Render, Railway, o VPS con Docker. Ver `PENDIENTES.md`.
