# Reglas automáticas

Todas las reglas corren en el cron diario (`/api/cron/daily`, sugerido 06:00 hora del gym) y viven en `src/modules/rules/` como funciones puras con pruebas.

**Todos los números de este documento son valores por defecto.** El admin puede cambiarlos desde *Admin → Ajustes*. En código se leen así: `getSetting("attendance.inactive_days")`, con el valor por defecto en `src/modules/rules/defaults.ts`.

No es inteligencia artificial: son cálculos con el historial de cada socio, y el coach decide.

## 1. Ritmo normal del socio

Promedio de días distintos que asistió por semana en las últimas `attendance.baseline_weeks` semanas completas.

| Clave | Default | Significado |
|---|---|---|
| `attendance.baseline_weeks` | 4 | Semanas para calcular el ritmo |
| `attendance.min_history_days` | 14 | Antes de esto el socio es "nuevo" y no se evalúa bajada de ritmo |

## 2. Semáforo (activo / bajando / inactivo)

Se calcula para cada socio con membresía activa y se guarda en `member_status`.

| Estado | Condición (default) |
|---|---|
| 🔴 **Inactivo** | `days_since_last_visit >= attendance.inactive_days` (7) |
| 🟡 **Bajando** | No es inactivo, y asistencias de los últimos 7 días `<` ritmo × `attendance.dropping_ratio` (0.6), o `days_since_last_visit >= attendance.dropping_days` (4) |
| 🟢 **Activo** | Ninguna de las anteriores |

| Clave | Default |
|---|---|
| `attendance.inactive_days` | 7 |
| `attendance.dropping_days` | 4 |
| `attendance.dropping_ratio` | 0.6 |

Socios nuevos (menos de `min_history_days`) solo pueden ser activos o inactivos.

## 3. Mensajes motivacionales por ausencia

| Clave | Default | Significado |
|---|---|---|
| `motivation.absence_days` | 3 | Días sin ir para enviar el primer mensaje |
| `motivation.repeat_every_days` | 3 | Si sigue sin ir, otro mensaje cada N días |
| `motivation.max_per_absence` | 3 | Máximo de mensajes en una misma ausencia |

Los textos salen de una lista editable por el admin (varios mensajes para no repetir siempre el mismo).

## 4. Aviso al coach por ausencia

Si el socio tiene coach y lleva `coach_alert.absence_days` (7) días sin ir, se crea una alerta para su coach (push + bandeja + marca en el panel). Una sola alerta por ausencia; se cierra sola cuando el socio vuelve.

Si el socio no tiene coach, la alerta va al admin.

## 5. Rachas y felicitaciones

Una semana "cumplida" es una semana (lunes a domingo) con al menos `streak.weekly_goal` (3) asistencias. El socio puede ajustar su meta semanal entre 1 y 7 si `streak.member_can_set_goal` (true).

| Clave | Default |
|---|---|
| `streak.weekly_goal` | 3 |
| `streak.milestones_weeks` | [2, 4, 8, 12, 26, 52] |
| `streak.member_can_set_goal` | true |

Felicitación al alcanzar cada hito. También al cumplir metas de carga (ver 6, cuando el coach aprueba y el socio la logra).

## 6. Sugerencia de aumento de carga

Por cada ejercicio de la rutina vigente, mirando las últimas `load.sessions_window` sesiones de ese ejercicio:

- Si en **todas** completó todas las series con reps `>=` `target_reps_max` usando la carga actual (o mayor), se crea una sugerencia.
- Carga sugerida: carga actual + incremento por categoría, redondeado a 0.5 kg.

| Clave | Default |
|---|---|
| `load.sessions_window` | 3 |
| `load.increment_upper_kg` | 2.5 |
| `load.increment_lower_kg` | 5 |
| `load.increment_other_kg` | 2.5 |
| `load.suggestion_expires_days` | 14 |

Flujo: se crea `load_suggestions` en `pending` → el coach la ve en su panel → **aprueba** (se actualiza la carga y se avisa al socio), **ajusta** el valor y aprueba, o **rechaza**. Si no decide en 14 días, expira. Nunca llega al socio sin aprobación.

Si el socio no tiene coach, no se generan sugerencias.

No se crea otra sugerencia del mismo ejercicio mientras haya una pendiente.

## 7. Alerta de estancamiento

Un ejercicio está estancado si durante `stagnation.weeks` (3) semanas, con al menos `stagnation.min_sessions` (4) sesiones registradas, no mejoró ni la carga máxima ni las reps máximas con esa carga.

Si `stagnation.min_exercises` (2) o más ejercicios de la rutina están estancados, se alerta al coach (una vez por periodo, se repite como máximo cada 3 semanas).

| Clave | Default |
|---|---|
| `stagnation.weeks` | 3 |
| `stagnation.min_sessions` | 4 |
| `stagnation.min_exercises` | 2 |

## 8. Membresía por vencer

`membership.expiring_days` (5) días antes de `ends_on`: aviso al socio ("renueva en recepción") y, si tiene coach, marca en su panel. No hay pago en línea en esta etapa.

## 9. Límites de envío

| Clave | Default |
|---|---|
| `notifications.max_push_per_day` | 2 por socio |
| `notifications.quiet_hours` | 22:00–07:00 (no se envía push; queda en bandeja y se envía después) |

Prioridad si hay más avisos que el límite: sugerencia aprobada > membresía por vencer > felicitación > motivacional.

## Seguridad de las reglas

- Si la última sincronización de asistencias tiene más de 24 h, no se ejecutan las reglas 2, 3 y 4 (se avisa al admin).
- Cada aviso tiene `dedupe_key` (`regla:usuario:fecha`) para no duplicar si el cron corre dos veces.
- Toda corrida queda en `rule_runs` con conteos.
