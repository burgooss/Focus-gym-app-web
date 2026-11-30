# Roles y permisos

Tres roles: **admin**, **coach** y **socio** (`member`). Los permisos se validan siempre en el servidor (layouts, Server Actions y rutas API), nunca solo ocultando botones.

## Matriz

| Acción | Socio | Coach | Admin |
|---|---|---|---|
| Ver catálogo y membresías (público) | ✅ | ✅ | ✅ |
| Editar catálogo y membresías informativas | ❌ | ❌ | ✅ |
| Ver su rutina y registrar pesos | ✅ (propia) | ❌ | ❌ |
| Ver su progreso y estadísticas | ✅ (propio) | ✅ (sus clientes) | ✅ (todos) |
| Ver su asistencia y rachas | ✅ (propia) | ✅ (sus clientes) | ✅ (todos) |
| Recibir avisos | ✅ | ✅ | ✅ |
| Lista de clientes con semáforo | ❌ | ✅ (sus clientes) | ✅ (todos) |
| Crear/editar rutinas y asignarlas | ❌ | ✅ (sus clientes) | ✅ (lectura) |
| Plantillas de rutina | ❌ | ✅ (propias) | ✅ (lectura) |
| Biblioteca de ejercicios | ✅ (ver) | ✅ (crear y editar las suyas; ver todas) | ✅ (todo) |
| Evaluación inicial y mensual | ✅ (ver las suyas) | ✅ (sus clientes) | ✅ (lectura) |
| Aprobar/rechazar sugerencias de carga | ❌ | ✅ (sus clientes) | ❌ |
| Alertas de ausencia y estancamiento | ❌ | ✅ (sus clientes) | ✅ (socios sin coach + resumen) |
| Perfil de coach (especialidad, bio) | ✅ (ver) | ✅ (propio) | ✅ |
| Crear cuentas de coach | ❌ | ❌ | ✅ |
| Asignar/reasignar socio a coach | ❌ | ❌ | ✅ |
| Reporte por coach (clientes, renovaciones) | ❌ | ❌ | ✅ |
| Membresías y pagos (registrados en recepción) | ✅ (ver los suyos) | ❌ | ✅ (ver todos) |
| Ajustes de umbrales y textos de mensajes | ❌ | ❌ | ✅ |
| Estado de la sincronización | ❌ | ❌ | ✅ |
| Editar datos del gym (socios, asistencias, membresías) | ❌ | ❌ | ❌ (vienen del sistema del gym) |

## Reglas clave

1. **Un coach solo ve a sus clientes.** Toda consulta de coach se filtra por una asignación vigente en `coach_assignments` (`ended_on IS NULL`). Usar el helper `assertCoachOwnsMember(coachId, memberId)` en cada acción que reciba un `memberId`.
2. **Reasignación:** al cambiar de coach, el anterior deja de ver al socio de inmediato. Las rutinas, evaluaciones e historial se conservan y los ve el nuevo coach.
3. **Socio sin coach:** ve la biblioteca y puede tener una rutina asignada por el admin (opcional), no recibe sugerencias de carga, y sus alertas van al admin.
4. **Socio solo ve lo suyo.** Toda consulta del socio usa el `member_id` de la sesión, nunca uno que venga en la URL o el formulario.
5. **Acceso del socio:** solo socios presentes en `gym_members` con membresía activa o vencida hace menos de `auth.grace_days` (30) días. Después de eso ve una pantalla de "renueva en recepción" y su historial queda guardado.
6. **Admin** no edita rutinas de coaches para no pisar su trabajo; solo lectura. Puede desactivar cuentas.

## Implementación

- `src/lib/auth/guards.ts`: `requireUser()`, `requireRole("coach")`, `assertCoachOwnsMember()`.
- Layouts `app/app/layout.tsx`, `app/coach/layout.tsx`, `app/admin/layout.tsx` llaman al guard correspondiente.
- Cada Server Action vuelve a validar rol y propiedad (los layouts no protegen acciones).
- Pruebas: por cada acción de coach, una prueba que confirme que un coach no puede leer ni modificar al cliente de otro coach.
