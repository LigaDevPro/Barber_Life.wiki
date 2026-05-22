# Sistema de Gestión y Reservas para Barbería

## Descripción General

El proyecto consiste en el desarrollo de una plataforma web de gestión y reservas para barberías, orientada tanto a clientes como a administradores del negocio.

El sistema permite consultar la disponibilidad de los barberos, visualizar los servicios ofrecidos, reservar turnos y procesar pagos digitales de forma anticipada. Además, incorpora un panel administrativo con métricas comerciales y estadísticas en tiempo real para optimizar la operación del establecimiento.

---

# Módulos y Componentes del Sistema

El software se encuentra dividido en módulos interconectados, cada uno con responsabilidades específicas dentro de la plataforma.

## 1. Gestión de Usuarios y Roles (USERS)

Módulo encargado de la autenticación y administración de usuarios dentro del sistema.

### Roles principales

* Cliente: Usuario que reserva turnos y consume servicios.
* Barbero: Profesional encargado de prestar los servicios.
* Administrador: Usuario con acceso total al sistema y panel de estadísticas.

### Datos almacenados

* Nombre completo
* Correo electrónico único
* Contraseña encriptada
* Número de teléfono
* Rol de usuario
* Fecha de registro
* Estado de la cuenta (activo/inactivo)

---

## 2. Gestión de Perfiles de Clientes (CLIENT_PROFILES)

Extensión del perfil de usuario orientada exclusivamente a clientes, permitiendo personalizar la atención y almacenar información adicional.

### Datos almacenados

* Fecha de nacimiento
* Dirección
* Observaciones o notas internas sobre el cliente

---

## 3. Gestión de Barberos (BARBERS)

Módulo que administra la información de los profesionales disponibles dentro de la barbería.

### Datos almacenados

* Especialidad
* Descripción profesional
* Foto de perfil
* Calificación promedio
* Estado del perfil (activo/inactivo)

---

## 4. Gestión de Agenda y Disponibilidad (SCHEDULES)

Permite que cada barbero configure y administre su disponibilidad laboral.

### Datos almacenados

* Día de la semana
* Hora de inicio
* Hora de finalización
* Intervalo entre turnos
* Estado de disponibilidad

---

## 5. Catálogo de Servicios (SERVICES)

Módulo encargado de gestionar los servicios ofrecidos por la barbería.

### Datos almacenados

* Nombre del servicio
* Descripción
* Duración en minutos
* Precio
* Estado del servicio (activo/inactivo)

---

## 6. Gestión de Turnos y Reservas (APPOINTMENTS)

Núcleo principal del sistema encargado de administrar las reservas realizadas por los clientes.

### Datos almacenados

* Fecha y hora de inicio del turno
* Fecha y hora de finalización
* Cliente asociado
* Barbero asignado
* Servicio solicitado
* Estado del turno
* Precio total
* Observaciones
* Fecha de creación

### Estados del turno

* Pendiente
* Confirmado
* Cancelado
* Completado

---

## 7. Procesamiento de Pagos (PAYMENTS)

Módulo encargado de registrar y validar los pagos asociados a cada turno.

### Datos almacenados

* Monto abonado
* Método de pago
* Fecha del pago
* URL del comprobante digital
* ID de transacción

### Estados del pago

* Pendiente
* Aprobado
* Rechazado
* Reembolsado

---

## 8. Panel de Estadísticas y Analíticas (ANALYTICS)

Módulo exclusivo para administradores que consolida información estratégica y métricas comerciales en tiempo real.

### Funcionalidades principales

* Monitoreo de turnos semanales
* Visualización de ingresos diarios, semanales y mensuales
* Identificación del barbero más solicitado
* Identificación de clientes recurrentes
* Servicios más demandados
* Facturación total acumulada
* Seguimiento del rendimiento general del negocio

---

## 9. Sistema de Notificaciones (NOTIFICATIONS)

Módulo encargado del envío automático de notificaciones y recordatorios a clientes y barberos.

### Eventos principales

* Confirmación de reserva
* Cancelación de turnos
* Confirmación de pagos
* Recordatorios automáticos previos al turno

---

## 10. Sistema de Reseñas y Calificaciones (REVIEWS)

Permite que los clientes califiquen la atención recibida luego de completar un servicio.

### Datos almacenados

* Puntaje
* Comentario
* Fecha de la reseña
* Cliente asociado
* Barbero asociado

---

# Automatización de Estados

El sistema implementa automatizaciones para garantizar coherencia operativa entre reservas y pagos.

### Reglas automáticas

* Un turno pendiente pasa a confirmado una vez validado el pago.
* Los pagos rechazados cancelan automáticamente la reserva.
* Los turnos completados habilitan el sistema de reseñas y calificaciones.

---

# Funcionalidades del Dashboard Administrativo

El panel administrativo permite visualizar información estratégica del negocio mediante gráficos, métricas y reportes automáticos.

### Indicadores principales

* Cantidad de turnos por período
* Ingresos diarios, semanales y mensuales
* Servicios más solicitados
* Barberos con mayor demanda
* Clientes frecuentes
* Historial de pagos
* Tasa de cancelación de turnos
* Facturación total acumulada

#
