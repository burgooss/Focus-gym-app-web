# Sincronización con el sistema del gym

## Contexto

- El gym usa un sistema propio con base de datos **MySQL instalada en una PC local** del gym.
- Tenemos acceso total a esa base y a su panel.
- La app en la nube **no** se conecta a esa MySQL (no se abren puertos ni túneles).
- Un script pequeño (`sync-agent/`) corre en esa PC, lee la MySQL **en solo lectura** y **empuja** los datos a la API de la app por HTTPS.

```
MySQL (PC gym) ──SELECT──▶ sync-agent ──HTTPS POST──▶ /api/sync/<entidad> ──▶ Postgres (gym_*)
```

## Qué se sincroniza

| Entidad | Destino | Frecuencia sugerida |
|---|---|---|
| Socios | `gym_members` | cada 15 min (incremental) |
| Asistencias | `gym_attendances` | cada 15 min (incremental) |
| Membresías | `gym_memberships` | cada 15 min (incremental) |
| Pagos registrados en recepción | `gym_payments` | cada 15 min (incremental) |

Además, una sincronización completa de socios y membresías una vez al día (madrugada) para corregir cualquier diferencia.

Solo se envían los campos necesarios (ver `MODELO_DATOS.md`). Nada de datos sensibles adicionales que tenga el sistema del gym.

## sync-agent

- **Lenguaje:** Node.js 20 + TypeScript, en `sync-agent/` dentro de este repo. Se compila a un solo archivo JS (o a ejecutable con `pkg`/`node --experimental-sea`) para instalarlo fácil en la PC.
- **Usuario MySQL:** crear un usuario exclusivo con permiso solo `SELECT` sobre las tablas necesarias:
  ```sql
  CREATE USER 'focus_sync'@'localhost' IDENTIFIED BY '...';
  GRANT SELECT ON gym_db.socios TO 'focus_sync'@'localhost';
  GRANT SELECT ON gym_db.asistencias TO 'focus_sync'@'localhost';
  -- etc. (nombres reales pendientes)
  ```
- **Ejecución:** Programador de tareas de Windows (o `cron` si la PC es Linux) cada 15 minutos.
- **Estado local:** archivo `state.json` con la última marca enviada por entidad (`updated_at` o último ID).
- **Configuración** (`sync-agent/.env`, nunca en git):
  ```
  MYSQL_HOST=localhost
  MYSQL_PORT=3306
  MYSQL_USER=focus_sync
  MYSQL_PASSWORD=
  MYSQL_DATABASE=
  APP_SYNC_URL=https://<dominio>/api/sync
  SYNC_API_TOKEN=
  BATCH_SIZE=500
  ```
- **Mapeo:** `sync-agent/src/mapping.ts` concentra los `SELECT` y la conversión de columnas del gym a nuestro formato. Es el único archivo que cambia si el sistema del gym cambia.
- **Sin conexión:** si no hay internet, no avanza la marca y reintenta en la siguiente corrida. No se pierde nada.
- **Logs:** archivo rotativo local (`logs/sync-YYYY-MM-DD.log`), conservar 30 días.

## Lectura incremental

1. Si la tabla tiene columna de última modificación: `WHERE updated_at > :ultima_marca ORDER BY updated_at LIMIT :batch`.
2. Si no tiene (común en asistencias): `WHERE id > :ultimo_id ORDER BY id LIMIT :batch`.
3. Si no tiene ninguna de las dos: ventana de los últimos 3 días en cada corrida; la API deduplica por `external_id`.

## API de ingesta

`POST /api/sync/{members|attendances|memberships|payments}`

- Header `Authorization: Bearer <SYNC_API_TOKEN>`. Token largo y aleatorio, rotable.
- Cuerpo JSON: `{ "batchId": "uuid", "sentAt": "ISO", "records": [ ... ] }`, máximo 500 registros.
- Validación con Zod. Un registro inválido no tumba el lote: se reporta en `errors`.
- **Upsert por `external_id`** (idempotente: reenviar el mismo lote no duplica).
- Las asistencias que llegan antes que su socio se guardan después de un reintento; el agente siempre envía socios primero.
- Respuesta: `{ "inserted": n, "updated": n, "errors": [{ "externalId": "...", "message": "..." }] }`.
- Se guarda un registro en `sync_batches`.
- Rate limit simple por token.

Ejemplo de registro de asistencia:

```json
{ "externalId": "A-99812", "memberExternalId": "1043", "checkedInAt": "2026-11-30T14:05:00-06:00" }
```

## Monitoreo

- El admin ve en su panel la hora de la última sincronización exitosa por entidad.
- Si pasan más de 2 horas sin sincronizar en horario del gym, se muestra una advertencia al admin (las reglas de ausencia dependen de estos datos).
- El cron diario **no** marca ausencias si la última sincronización de asistencias tiene más de 24 horas, para no mandar mensajes falsos.

## Pasos para levantarlo en la PC del gym

1. Revisar el esquema real de la MySQL (tablas y columnas de socios, asistencias, membresías y pagos) y documentarlo al final de este archivo.
2. Crear el usuario `focus_sync` con solo `SELECT`.
3. Ajustar `sync-agent/src/mapping.ts`.
4. Probar con `pnpm --filter sync-agent dry-run` (lee y muestra sin enviar).
5. Instalar Node 20 en la PC, copiar el agente compilado y su `.env`.
6. Crear la tarea programada cada 15 minutos.
7. Revisar en el panel de admin que lleguen los datos.

## Esquema del gym (por completar)

> Pendiente: nombres reales de tablas y columnas de la MySQL del gym. Ver `PENDIENTES.md`.
