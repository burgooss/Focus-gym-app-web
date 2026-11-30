# Alcance — Etapa 1

Basado en la guía de alcance aprobada por el dueño de Focus Gym (29 de noviembre de 2026).

**La idea en una frase:** una app web propia del gym, estilo Smart Fit, que el socio abre desde su celular y puede instalar como app desde el navegador, sin depender de App Store, Play Store ni de una Mac.

## Objetivos de negocio

- **Retener socios:** detectar cuando alguien empieza a faltar y avisar al coach antes de que deje de renovar.
- **Medir a los coaches:** cuántos clientes tiene cada uno y cuántos renuevan.
- **Imagen del gym:** app propia con su marca.
- **Sin costos de tiendas:** al ser web, no hay cuotas de Apple ni Google y las actualizaciones llegan al instante.
- **Usar lo que ya existe:** conectarse con el registro de asistencias actual del gym.

## Incluye

### Usuarios
- Tres roles: administrador, socio y coach.
- Cada coach solo ve a sus propios clientes.
- Registro/acceso del socio con su ID de socio y su correo, validados contra los datos sincronizados del gym.

### Página y catálogo
- Promoción de membresías y productos: ropa, shakers, proteínas y suplementos.
- **Catálogo informativo:** el socio ve productos y precios; compra o aparta en recepción.
- El admin da de alta, edita y oculta productos y precios.

### Entrenamiento del socio
- Rutinas personalizadas asignadas por su coach.
- Registro de peso (y repeticiones) por serie en cada ejercicio.
- Progreso mes a mes y estadísticas de avance.

### Asistencia y motivación
- Días de entrenamiento tomados del registro de asistencias del gym (sincronizado).
- Detección de cuando un socio baja de su ritmo normal.
- Mensajes motivacionales si lleva días sin ir y felicitaciones por rachas y metas.
- Aviso al coach si el socio sigue sin ir después de una semana.

### Sugerencias automáticas
- Estadísticas calculadas automáticamente.
- Si el socio sube peso de forma constante en un ejercicio, se sugiere aumentar la carga.
- **El coach aprueba la sugerencia antes de que le llegue al socio.**
- Alerta al coach cuando un cliente lleva semanas estancado.

### Panel del coach
- Lista de clientes con semáforo: activo, bajando o inactivo.
- Evaluación inicial (peso y objetivo) y re-evaluaciones mensuales con comparación de números.
- Envío de rutinas y plantillas reutilizables.
- Biblioteca de ejercicios con videos grabados por los coaches (YouTube no listado).
- Perfil del coach con su especialidad.

### Panel del administrador
- Reporte por coach: clientes y renovaciones.
- Control de membresías y pagos registrados en recepción (consulta de lo sincronizado; ver `PENDIENTES.md`).
- Gestión de coaches, asignación de socios a coach, catálogo y ajustes de umbrales.

### Avisos
- Notificaciones push de la propia app (Web Push).
- Bandeja interna de avisos dentro de la app (respaldo para quien no tiene push; en iPhone el push solo llega con la app instalada y iOS 16.4 o superior).

### Legal básico
- Términos y condiciones.
- Aviso de privacidad sencillo (la LFPDPPP lo exige al guardar nombre, teléfono o correo).

## NO incluye (fuera de esta etapa)

| Fuera de esta etapa | Motivo / alternativa |
|---|---|
| Tienda con carrito y pago en línea | Es catálogo; se compra en recepción. Puede convertirse en tienda después. |
| Pagos en línea con Mercado Pago (renovaciones y asesorías) | Segunda etapa. Mientras, se paga en recepción y se registra en el sistema del gym. |
| Fotos y videos de progreso, antes y después, lesiones y medidas corporales | No se guardan datos sensibles. Menos riesgo legal y sistema más simple. |
| Revisión de videos de técnica del socio | Los coaches corrigen en persona. La biblioteca de ejercicios sí tiene videos. |
| App nativa en tiendas | Es PWA. |
| Varias sucursales | Una sola sucursal. El modelo deja un `branch_id` opcional para no rehacer después. |

**Comunicación:** no se vende como inteligencia artificial. Son cálculos automáticos con el historial de cada socio, y el coach tiene la última palabra.

## Preparar para la etapa 2 (sin construirlo)

- Mantener el catálogo con precios y existencias en una tabla que pueda crecer a carrito.
- Mantener un módulo `payments` vacío o con interfaz, para conectar Mercado Pago sin rehacer membresías.
