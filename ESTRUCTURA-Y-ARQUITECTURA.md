# Estructura y Arquitectura

Sistema de Gestión y Reservas para Barbería — **Barber Life**

---

## Descripción General

La plataforma es un sistema web de gestión y reservas para barberías, orientado tanto a clientes como a administradores del negocio.

Permite consultar la disponibilidad de los barberos, visualizar los servicios ofrecidos, reservar turnos y procesar pagos digitales de forma anticipada. Incorpora además un panel administrativo con métricas comerciales y estadísticas en tiempo real.

---

## Módulos del Sistema

El software está dividido en módulos interconectados, cada uno con responsabilidades específicas.

### 1. Gestión de Usuarios y Roles (`USERS`)

Módulo encargado de la autenticación y administración de usuarios.

**Roles principales**

| Rol | Descripción |
|---|---|
| Cliente | Usuario que reserva turnos y consume servicios |
| Barbero | Profesional encargado de prestar los servicios |
| Administrador | Usuario con acceso total al sistema y panel de estadísticas |

**Datos almacenados**
- Nombre completo
- Correo electrónico único
- Contraseña encriptada
- Número de teléfono
- Rol de usuario
- Fecha de registro
- Estado de la cuenta (activo/inactivo)

---

### 2. Gestión de Perfiles de Clientes (`CLIENT_PROFILES`)

Extensión del perfil de usuario orientada exclusivamente a clientes.

**Datos almacenados**
- Fecha de nacimiento
- Dirección
- Observaciones o notas internas sobre el cliente

---

### 3. Gestión de Barberos (`BARBERS`)

Administra la información de los profesionales disponibles en la barbería.

**Datos almacenados**
- Especialidad
- Descripción profesional
- Foto de perfil
- Calificación promedio
- Estado del perfil (activo/inactivo)

---

### 4. Gestión de Agenda y Disponibilidad (`SCHEDULES`)

Permite que cada barbero configure y administre su disponibilidad laboral.

**Datos almacenados**
- Día de la semana
- Hora de inicio
- Hora de finalización
- Intervalo entre turnos
- Estado de disponibilidad

---

### 5. Catálogo de Servicios (`SERVICES`)

Gestiona los servicios ofrecidos por la barbería.

**Datos almacenados**
- Nombre del servicio
- Descripción
- Duración en minutos
- Precio
- Estado del servicio (activo/inactivo)

---

### 6. Gestión de Turnos y Reservas (`APPOINTMENTS`)

Núcleo principal del sistema. Administra todas las reservas realizadas por los clientes.

**Datos almacenados**
- Fecha y hora de inicio del turno
- Fecha y hora de finalización
- Cliente asociado
- Barbero asignado
- Servicio solicitado
- Estado del turno
- Precio total
- Observaciones
- Fecha de creación

**Estados del turno**

| Estado | Descripción |
|---|---|
| `PENDIENTE` | Reserva creada, esperando validación de pago |
| `CONFIRMADO` | Pago aprobado y turno reservado |
| `COMPLETADO` | Servicio realizado exitosamente |
| `CANCELADO` | Reserva anulada manual o automáticamente |

---

### 7. Procesamiento de Pagos (`PAYMENTS`)

Registra y valida los pagos asociados a cada turno.

**Datos almacenados**
- Monto abonado
- Método de pago
- Fecha del pago
- URL del comprobante digital
- ID de transacción

**Estados del pago**

| Estado | Descripción |
|---|---|
| `PENDIENTE` | Pago generado, esperando resultado |
| `APROBADO` | Transacción exitosa |
| `RECHAZADO` | Transacción fallida |
| `REEMBOLSADO` | Pago devuelto al cliente |

---

### 8. Panel de Estadísticas y Analíticas (`ANALYTICS`)

Módulo exclusivo para administradores. Consolida métricas comerciales en tiempo real.

**Funcionalidades**
- Monitoreo de turnos semanales
- Visualización de ingresos diarios, semanales y mensuales
- Identificación del barbero más solicitado
- Identificación de clientes recurrentes
- Servicios más demandados
- Facturación total acumulada
- Seguimiento del rendimiento general del negocio

---

### 9. Sistema de Notificaciones (`NOTIFICATIONS`)

Envío automático de notificaciones y recordatorios a clientes y barberos.

**Eventos notificados**
- Confirmación de reserva
- Cancelación de turnos
- Confirmación de pagos
- Recordatorios automáticos previos al turno

**Canales posibles**
- Correo electrónico
- WhatsApp
- Notificaciones internas

---

### 10. Sistema de Reseñas y Calificaciones (`REVIEWS`)

Permite que los clientes califiquen la atención recibida luego de completar un servicio.

**Datos almacenados**
- Puntaje
- Comentario
- Fecha de la reseña
- Cliente asociado
- Barbero asociado

---

## Flujo Completo de Reserva de Turnos

### Descripción General

El sistema de reservas automatiza completamente el proceso de asignación de turnos, garantizando disponibilidad en tiempo real, control de pagos y reducción de errores operativos.

### Flujo Principal

```
Cliente selecciona servicio
        ↓
Selecciona barbero
        ↓
Consulta disponibilidad
        ↓
Reserva turno
        ↓
Sistema genera pago
        ↓
Mercado Pago valida operación
        ↓
Turno confirmado automáticamente
        ↓
Sistema envía notificación
```

### Paso a Paso

**1. Selección del Servicio**

El cliente accede al catálogo y selecciona el servicio deseado. Se muestra nombre, descripción, precio y duración estimada.

**2. Selección del Barbero**

El sistema muestra los barberos disponibles para ese servicio con nombre, especialidad, calificación promedio y descripción profesional.

**3. Consulta de Disponibilidad**

El sistema filtra automáticamente los horarios disponibles validando:
- Horarios laborales configurados
- Turnos ya reservados
- Bloqueos manuales
- Duración del servicio solicitado

**4. Generación de la Reserva**

Se crea una reserva preliminar con estado `PENDIENTE`, bloqueando el horario mientras se procesa el pago.

**5. Procesamiento del Pago**

Se genera automáticamente una orden de pago vía API de Mercado Pago (Checkout Pro).

Métodos soportados: tarjetas de crédito/débito, transferencias, dinero en cuenta.

**6. Validación Automática**

Mercado Pago notifica al backend mediante Webhooks:

```
PENDIENTE → CONFIRMADO  (pago aprobado)
PENDIENTE → CANCELADO   (pago rechazado)
```

**7. Envío de Notificaciones**

Se notifica automáticamente al cliente y al barbero con confirmación, recordatorios y estados del turno.

---

## Casos Especiales y Validaciones

### Cancelaciones

```
CONFIRMADO → CANCELADO
```
- Liberación inmediata del horario
- Actualización de disponibilidad

### Pagos Rechazados

```
PENDIENTE → CANCELADO
```
- Cancelación automática de la reserva
- Liberación del horario
- Posibilidad de reintento de pago

### Prevención de Superposición de Turnos

El backend implementa validaciones estrictas:
- Verificación de horarios existentes
- Bloqueo transaccional
- Validación por rango horario
- Control de concurrencia

> No pueden existir dos turnos simultáneos para el mismo barbero.

---

## Integración con Mercado Pago

El sistema implementa el modelo **Checkout Pro**, delegando la captura de datos sensibles a Mercado Pago.

### Arquitectura del Flujo de Pago

```
Frontend (Angular)     Backend (Django)       Mercado Pago (API)
       |                      |                       |
       | 1. Solicitar turno   |                       |
       |--------------------> |                       |
       |                      | 2. Crear preferencia  |
       |                      |---------------------->|
       |                      | 3. Retorna init_point |
       |                      |<----------------------|
       | 4. Redirección       |                       |
       |<---------------------|                       |
       |                                              |
       | 5. Paga en la plataforma                     |
       |--------------------------------------------->|
       |                      |                       |
       |                      | 6. Webhook/IPN        |
       |                      |<----------------------|
       |                      | 7. Valida y cambia estado
       |                      |------+                |
       |                      |<-----+                |
```

---

## Sistema de Roles y Permisos (RBAC)

El sistema implementa **Role-Based Access Control** en backend y frontend.

### Definición de Roles

| Rol | Alcance |
|---|---|
| **Cliente** | Consulta oferta, verifica disponibilidad, reserva turnos y gestiona sus pagos |
| **Barbero** | Gestiona su propia agenda, visualiza sus turnos y edita su perfil profesional |
| **Administrador** | Acceso total al sistema: personal, precios, horarios y métricas financieras |

### Matriz de Control de Acceso

| Módulo / Recurso | Cliente | Barbero | Administrador |
|---|---|---|---|
| Catálogo de Servicios | Solo ver | Solo ver | Crear / Editar / Borrar |
| Perfiles de Barberos | Solo ver | Editar propio | Crear / Editar / Borrar |
| Reserva de Turnos | Crear / Cancelar propios | ❌ Denegado | Control total |
| Agenda de Disponibilidad | Ver franjas libres | Configurar propia | Control total |
| Historial de Pagos | Ver propios | ❌ Denegado | Acceso total |
| Panel de Analytics y KPIs | ❌ Denegado | ❌ Denegado | Acceso total |

### Restricciones Críticas de Negocio

- **Aislamiento de clientes:** Ningún cliente puede ver turnos, notas internas o pagos de otro usuario.
- **Restricción financiera para barberos:** Los barberos solo ven volumen de trabajo (cantidad de turnos), no métricas de recaudación.
- **Políticas de cancelación:** Los clientes pueden cancelar de forma autónoma solo dentro del límite de tiempo definido por la administración (ej. hasta 2 horas antes). Fuera de ese rango requiere intervención del administrador.

### Implementación de Seguridad

```
[ Petición HTTP ]
        ↓
+----------------------------------+
| JWT Middleware (Django)          |  → Token inválido → 401 Unauthorized
+----------------------------------+
        ↓ Token válido
+----------------------------------+
| Role Check Middleware (Django)   |  → Sin permiso → 403 Forbidden
+----------------------------------+
        ↓ Autorizado
[ Ejecuta Vista / Lógica ]
```

---

## Automatización de Estados

| Evento | Transición automática |
|---|---|
| Pago aprobado | `PENDIENTE` → `CONFIRMADO` |
| Pago rechazado | `PENDIENTE` → `CANCELADO` |
| Servicio completado | `CONFIRMADO` → `COMPLETADO` (habilita reseñas) |
| Cancelación manual | `CONFIRMADO` → `CANCELADO` |

---

## Requerimientos del Sistema

### Funcionales

**Usuarios y Perfiles**
- Registro y login con asignación de roles (admin, barbero, cliente)
- Gestión de datos personales de clientes con activación/desactivación
- Gestión de perfil del barbero (foto, estado activo)

**Servicios y Disponibilidad**
- El administrador puede crear, editar y desactivar servicios (nombre, duración, precio)
- El barbero puede seleccionar los servicios que ofrece con precios personalizados opcionales
- El barbero define su disponibilidad semanal (días, franjas horarias, intervalos)

**Turnos**
- El cliente agenda turnos seleccionando barbero, servicio y horario
- Ciclo de vida completo: pendiente → confirmado → completado / cancelado
- Posibilidad de agregar observaciones a los turnos

**Pagos**
- Registro de pagos con monto, método y estado de transacción
- Asociación de comprobantes e IDs de transacciones externas

**Reportes**
- Reporte diario automático por barbero: total de turnos, ingresos, clientes únicos y servicio más solicitado

### No Funcionales

| Requisito | Descripción |
|---|---|
| **Integridad referencial** | Uso estricto de claves foráneas, sin registros huérfanos |
| **Disponibilidad** | Sistema operativo sin interrupciones para reservas |
| **Escalabilidad** | Base de datos preparada para crecer sin degradar consultas de estadísticas |
| **Seguridad y auditoría** | Todos los registros conservan fecha de creación; cambios de estado son lógicos para preservar historial |
| **Consistencia de datos** | Los precios personalizados del barbero tienen prioridad sobre el precio estándar del catálogo |

---

## Gestión de Disponibilidad — Lógica de Horarios

La lógica de disponibilidad responde a tres factores críticos del negocio:

**Evitar superposición de turnos**
La gestión manual (papel, WhatsApp) frecuentemente genera doble asignación. El sistema automatiza este control eliminando el error humano.

**Absorber la complejidad de agendas individuales**
Cada barbero tiene dinámicas distintas (días alternados, solo por la tarde, días libres). La tabla `SCHEDULES` vinculada a `BARBERS` gestiona esta variabilidad automáticamente.

**Garantizar integridad en el backend**
El sistema valida que no se puedan registrar reservas fuera de la jornada laboral o en días inactivos, antes de que impacten en la base de datos.

> Centralizar la disponibilidad en el código transforma una agenda caótica en un proceso automatizado, predecible y escalable.

