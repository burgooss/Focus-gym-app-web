# Roadmap

Sin fecha de entrega comprometida. Las fases van en orden; cada una termina con algo que se puede mostrar. Marca las tareas con `[x]` al terminarlas.

## Fase 0 — Base del proyecto

- [ ] Crear proyecto Next.js (App Router, TypeScript estricto, Tailwind, ESLint, pnpm).
- [ ] `docker-compose.yml` con Postgres para desarrollo.
- [ ] Drizzle + drizzle-kit, scripts `db:generate`, `db:migrate`, `db:seed`.
- [ ] Estructura `src/modules/*` y `src/lib/*` según `ARQUITECTURA.md`.
- [ ] `src/styles/tokens.css` con tokens de marca placeholder, mapeados en Tailwind.
- [ ] `.env.example` con todas las variables.
- [ ] Vitest y Playwright configurados; GitHub Action con lint, typecheck y pruebas.
- [ ] Manifest PWA, íconos placeholder y service worker mínimo.

**Demo:** app vacía instalable en el celular.

## Fase 1 — Usuarios y datos del gym

- [ ] Tablas `gym_*`, `users`, `sessions`, `login_codes`, `sync_batches`.
- [ ] API `/api/sync/*` con token, Zod y upsert idempotente.
- [ ] `sync-agent/` con modo `dry-run` y datos falsos para desarrollo.
- [ ] Revisar el esquema real de la MySQL del gym y escribir `mapping.ts`.
- [ ] Login de socio (ID + correo + código) y login de staff (correo + contraseña).
- [ ] Guards por rol; layouts de socio, coach y admin.
- [ ] Admin: alta de coaches, asignación de socios a coach, estado de sincronización.
- [ ] Términos y aviso de privacidad (borradores) y aceptación en el primer acceso.

**Demo:** un socio real entra con su ID; el admin ve socios y asistencias sincronizados.

## Fase 2 — Entrenamiento

- [ ] Biblioteca de ejercicios con video de YouTube no listado.
- [ ] Plantillas de rutina del coach.
- [ ] Asignar rutina a socio (desde plantilla o desde cero).
- [ ] Vista "Hoy" del socio: ejercicios del día, registro de peso y reps por serie, rápido desde el celular.
- [ ] Historial del socio por ejercicio.
- [ ] Perfil del coach con especialidad.

**Demo:** coach crea plantilla, la asigna, el socio registra su entrenamiento.

## Fase 3 — Progreso y evaluaciones

- [ ] Evaluación inicial (peso y objetivo) y mensual, con comparación de números.
- [ ] Progreso mes a mes del socio: gráficas por ejercicio, asistencias por mes, rachas.
- [ ] Ficha del cliente en el panel del coach.

## Fase 4 — Reglas y avisos

- [ ] Tabla `settings` + `defaults.ts` + pantalla *Admin → Ajustes*.
- [ ] Motor de reglas puro con pruebas: ritmo, semáforo, rachas, ausencias, carga, estancamiento, membresía por vencer.
- [ ] Endpoint `/api/cron/daily` idempotente y `rule_runs`.
- [ ] Bandeja interna de avisos.
- [ ] Web Push: suscripción, envío, limpieza de suscripciones muertas, horas de silencio, límite diario.
- [ ] Pantalla "Instalar app" con instrucciones para Android e iPhone.
- [ ] Panel del coach: semáforo, alertas, sugerencias de carga pendientes (aprobar/ajustar/rechazar).
- [ ] Textos motivacionales editables por el admin.

**Demo:** socio deja de ir → recibe mensaje → a la semana el coach recibe alerta.

## Fase 5 — Catálogo y panel del admin

- [ ] Catálogo público de productos (ropa, shakers, proteínas, suplementos) y membresías, informativo.
- [ ] CRUD de catálogo para admin.
- [ ] Reporte por coach: clientes activos, renovaciones en el periodo, tasa de renovación.
- [ ] Vista de membresías y pagos registrados en recepción.

## Fase 6 — Lanzamiento

- [ ] Elegir proveedor de hosting/BD y dominio (ver `PENDIENTES.md`).
- [ ] Aplicar marca (logo, colores, tipografía) en los tokens.
- [ ] Instalar el `sync-agent` en la PC del gym y dejar la tarea programada.
- [ ] Configurar cron diario en el proveedor elegido.
- [ ] Respaldos automáticos de Postgres.
- [ ] Pruebas con los 2 coaches y un grupo pequeño de socios.
- [ ] Revisión de términos y aviso de privacidad con datos reales del gym.
- [ ] Lanzamiento a todos los socios.

## Etapa 2 (fuera de esta etapa, solo referencia)

- Pagos en línea con Mercado Pago (renovaciones y asesorías).
- Catálogo → tienda con carrito.
