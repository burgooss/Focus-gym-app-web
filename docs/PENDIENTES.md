# Pendientes y decisiones abiertas

Mientras algo esté aquí, el código debe funcionar sin depender de la respuesta. Cuando se decida, se anota la decisión y la fecha y se mueve a "Decidido".

## Abiertos

| # | Tema | Estado | Qué hacer mientras |
|---|---|---|---|
| 1 | **Proveedor de hosting y BD** | Propuesta: Vercel + Supabase. Alternativas: Neon, Render, Railway o VPS con Docker. Lo decide el equipo. | Solo Postgres estándar por `DATABASE_URL`. Nada de SDKs propietarios. Cron por llamada HTTP. |
| 2 | **Dominio** | El equipo lo platica. | `APP_URL` por variable de entorno. |
| 3 | **Marca** (logo, colores, tipografía) | El cliente la comparte después. | Tokens placeholder en `src/styles/tokens.css`, íconos genéricos. |
| 4 | **Esquema de la MySQL del gym** (tablas y columnas de socios, asistencias, membresías, pagos) | Hay acceso total; falta revisarlo y documentarlo. | `sync-agent` con datos falsos; todo el mapeo en `mapping.ts`. |
| 5 | **Sistema operativo de la PC del gym** y si queda encendida todo el día | Por confirmar. | Diseñar el agente para Windows y Linux; reintentos si estuvo apagada. |
| 6 | **Proveedor de correo** para el código de acceso del socio | Por elegir (Resend, Amazon SES, Brevo, SMTP propio, etc.). | Interfaz `EmailSender` en `src/lib/email/`; en desarrollo imprime el código en consola. |
| 7 | **Código por correo en el login del socio** | Recomendado para que nadie entre con ID y correo ajenos. Confirmar con el equipo. | Implementarlo con un ajuste `auth.require_email_code` (default `true`). |
| 8 | **Socios sin correo en el sistema del gym** | Por confirmar cuántos hay. | Pantalla "actualiza tu correo en recepción". |
| 9 | **Productos, precios y quién actualiza el catálogo** | Pregunta abierta al cliente. | CRUD de admin; datos de ejemplo en el seed. |
| 10 | **Quién graba los videos de ejercicios** y en qué cuenta de YouTube se suben | Pregunta abierta al cliente. | Campo `youtube_video_id` opcional; ejercicio sin video funciona igual. |
| 11 | **Pagos en el panel del admin**: ¿solo consulta de lo que registra recepción en su sistema, o también captura en la app? | Supuesto actual: solo consulta (espejo). | No construir captura hasta confirmar. |
| 12 | **Textos legales** (términos y aviso de privacidad) con razón social y datos del responsable | Faltan datos del gym. | Borradores con marcadores `[RAZÓN SOCIAL]`, `[DOMICILIO]`, `[CORREO DE CONTACTO]`. |
| 13 | **Cotización y mantenimiento mensual** | Fer la envía al cliente. | No aplica al código. |

## Decidido

| Tema | Decisión | Fecha |
|---|---|---|
| Stack | TypeScript, Next.js App Router (PWA), Tailwind, Postgres + Drizzle, monolito modular, cron diario | 30 nov 2026 |
| BD del gym | MySQL en la PC local del gym; acceso total; la app no la consulta en vivo | 30 nov 2026 |
| Integración | Script en la PC del gym que lee en solo lectura y empuja a la API | 30 nov 2026 |
| Login del socio | ID de socio + correo validados contra datos sincronizados | 30 nov 2026 |
| Avisos | Web Push de la app + bandeja interna | 30 nov 2026 |
| Tamaño | ~200 socios, 2 coaches, 1 sucursal | 30 nov 2026 |
| Umbrales | Defaults en `REGLAS.md`, ajustables por el admin | 30 nov 2026 |
| Videos | YouTube no listado, embebido | 30 nov 2026 |
| Fecha de entrega | Sin fecha comprometida | 30 nov 2026 |
| ORM | Drizzle (en lugar de Prisma): más ligero, sin binario, SQL explícito | 30 nov 2026 |
