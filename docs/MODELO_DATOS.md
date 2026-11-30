# Modelo de datos (PostgreSQL + Drizzle)

Convenciones: tablas en `snake_case` plural, `id uuid` como llave primaria, `created_at` / `updated_at timestamptz` en todas. Fechas en UTC.

Hay dos tipos de tablas:

- **Espejo del gym (`gym_*`)**: llegan por sincronización. Solo las escribe el módulo `sync`. La app no las edita.
- **Propias de la app**: todo lo demás.

## Diagrama resumido

```
gym_members 1─1 users (rol socio)
gym_members 1─* gym_attendances
gym_members 1─* gym_memberships 1─* gym_payments

users (rol coach) 1─1 coach_profiles
coach_profiles 1─* coach_assignments *─1 gym_members

exercises *─1 coach_profiles (autor)
routine_templates 1─* template_exercises *─1 exercises
routines (asignada a socio) 1─* routine_exercises *─1 exercises
workout_sessions 1─* set_logs *─1 routine_exercises

evaluations *─1 gym_members
load_suggestions *─1 routine_exercises
member_status (semáforo diario) *─1 gym_members
notifications *─1 users ; push_subscriptions *─1 users
products, membership_plans (catálogo) ; settings ; rule_runs ; sync_batches
```

## Espejo del gym

### `gym_members`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| external_id | text, único | ID de socio en el sistema del gym |
| first_name, last_name | text | |
| email | text, nullable | Normalizado a minúsculas |
| phone | text, nullable | |
| is_active | boolean | Según el sistema del gym |
| source_updated_at | timestamptz | Última modificación en origen |
| synced_at | timestamptz | |

### `gym_attendances`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| external_id | text, único | ID del registro en el gym (si no existe, hash de socio+fecha/hora) |
| member_id | uuid → gym_members | |
| checked_in_at | timestamptz | |
| attendance_date | date | Fecha local del gym, para reglas por día |

Índice: `(member_id, attendance_date)`.

### `gym_memberships`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| external_id | text, único | |
| member_id | uuid → gym_members | |
| plan_name | text | |
| starts_on, ends_on | date | |
| status | text | `active`, `expired`, `cancelled` (mapeado desde el gym) |

### `gym_payments`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| external_id | text, único | |
| member_id | uuid → gym_members | |
| membership_id | uuid → gym_memberships, nullable | |
| amount_cents | integer | MXN en centavos |
| paid_at | timestamptz | |
| method | text, nullable | Efectivo, tarjeta, etc. (recepción) |

> Los campos exactos dependen del esquema MySQL del gym. Ver `SINCRONIZACION.md` y `PENDIENTES.md`.

## Usuarios y coaches

### `users`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| role | enum `admin`, `coach`, `member` | |
| email | text, único | |
| password_hash | text, nullable | Solo admin y coach |
| member_id | uuid → gym_members, nullable, único | Solo socios |
| display_name | text | |
| last_login_at | timestamptz | |
| accepted_terms_at | timestamptz, nullable | Términos y privacidad aceptados |
| disabled_at | timestamptz, nullable | |

### `login_codes`
Códigos de un solo uso para el acceso de socios: `user_id`, `code_hash`, `expires_at`, `used_at`, `attempts`.

### `sessions`
`id`, `user_id`, `expires_at`, `user_agent`.

### `coach_profiles`
`id`, `user_id` (único), `specialty`, `bio`, `photo_url` (opcional; foto del coach, no del socio).

### `coach_assignments`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| coach_id | uuid → coach_profiles | |
| member_id | uuid → gym_members | |
| started_on | date | |
| ended_on | date, nullable | null = asignación vigente |

Restricción: un socio tiene como máximo una asignación vigente. Se guarda historial para el reporte de renovaciones por coach.

## Entrenamiento

### `exercises` (biblioteca)
`id`, `name`, `muscle_group`, `category` (`upper`, `lower`, `core`, `cardio`), `youtube_video_id` (nullable), `instructions`, `created_by` (coach), `is_archived`.

### `routine_templates` y `template_exercises`
Plantilla reutilizable de un coach: `name`, `description`, `coach_id`. Cada ejercicio: `exercise_id`, `day_label` (p. ej. "Día A"), `order`, `target_sets`, `target_reps_min`, `target_reps_max`, `suggested_weight_kg`, `rest_seconds`, `notes`.

### `routines` y `routine_exercises`
Rutina asignada a un socio (copia de plantilla o desde cero): `member_id`, `coach_id`, `name`, `starts_on`, `is_current`. Los ejercicios tienen los mismos campos que en plantilla más `current_weight_kg` (carga vigente que ve el socio).

### `workout_sessions`
`id`, `member_id`, `routine_id`, `day_label`, `performed_on` (date), `notes`.

### `set_logs`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| session_id | uuid → workout_sessions | |
| routine_exercise_id | uuid → routine_exercises | |
| set_number | smallint | |
| weight_kg | numeric(5,1) | |
| reps | smallint | |

## Evaluaciones

### `evaluations`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| member_id | uuid | |
| coach_id | uuid | |
| kind | enum `initial`, `monthly` | |
| evaluated_on | date | |
| weight_kg | numeric(5,1) | Peso corporal |
| goal | text | Objetivo (bajar grasa, ganar masa, etc.) |
| benchmark | jsonb | Marcas de referencia por ejercicio, p. ej. `{ "<exercise_id>": { "weight_kg": 60, "reps": 8 } }` |
| notes | text | |

> No se guardan fotos, medidas corporales ni lesiones (fuera de alcance).

## Reglas y avisos

### `member_status`
Foto diaria del semáforo: `member_id`, `as_of` (date), `status` (`active`, `dropping`, `inactive`), `baseline_per_week` (numeric), `last_7d_count`, `days_since_last_visit`, `current_streak_weeks`. Único por `(member_id, as_of)`.

### `load_suggestions`
| Campo | Tipo | Nota |
|---|---|---|
| id | uuid | |
| routine_exercise_id | uuid | |
| member_id, coach_id | uuid | |
| current_weight_kg, suggested_weight_kg | numeric(5,1) | |
| reason | text | Texto explicativo generado ("3 sesiones completando 10 reps con 40 kg") |
| status | enum `pending`, `approved`, `rejected`, `expired` | |
| decided_at, decided_by | | |

Al aprobar: se actualiza `routine_exercises.current_weight_kg` y se avisa al socio.

### `coach_alerts`
`id`, `coach_id`, `member_id`, `kind` (`absence_7d`, `stagnation`, `membership_expiring`), `payload jsonb`, `resolved_at`. Único por `(kind, member_id, fecha)`.

### `notifications` (bandeja interna)
`id`, `user_id`, `kind`, `title`, `body`, `url`, `read_at`, `dedupe_key` (único), `push_sent_at`.

### `push_subscriptions`
`id`, `user_id`, `endpoint` (único), `p256dh`, `auth`, `user_agent`, `last_success_at`.

## Catálogo

### `products`
`id`, `name`, `category` (`ropa`, `shakers`, `proteinas`, `suplementos`, `otros`), `description`, `price_cents`, `image_url`, `is_visible`, `sort_order`.

### `membership_plans` (informativo)
`id`, `name`, `description`, `price_cents`, `duration_days`, `is_visible`, `sort_order`.

## Sistema

### `settings`
`key` (text, PK), `value jsonb`, `updated_by`, `updated_at`. Valores por defecto en código (`src/modules/rules/defaults.ts`); la tabla solo guarda lo que el admin cambió.

### `rule_runs`
`id`, `started_at`, `finished_at`, `status`, `summary jsonb` (conteos por regla), `error`.

### `sync_batches`
`id`, `entity` (`members`, `attendances`, `memberships`, `payments`), `received_at`, `records`, `inserted`, `updated`, `errors jsonb`.
