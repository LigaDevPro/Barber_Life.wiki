# Flujo Completo de Reserva de Turnos

## Descripción General

El sistema de reservas de Barber Life fue diseñado para automatizar completamente el proceso de asignación de turnos dentro de la barbería, garantizando disponibilidad en tiempo real, control de pagos y reducción de errores operativos.

La plataforma centraliza la interacción entre clientes, barberos y administradores mediante un flujo automatizado que conecta la gestión de agendas con la validación de pagos digitales.

---

# Flujo Funcional de Reserva

A continuación se describe el flujo completo que realiza un cliente desde la selección del servicio hasta la confirmación final del turno.

```text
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

---

# Explicación Paso a Paso

## 1. Selección del Servicio

El cliente accede al catálogo de servicios disponibles dentro de la plataforma y selecciona el servicio deseado.

### Información visualizada
- Nombre del servicio
- Descripción
- Precio
- Duración estimada

### Objetivo
Permitir que el usuario conozca claramente el servicio antes de iniciar la reserva.

---

## 2. Selección del Barbero

Una vez elegido el servicio, el sistema muestra los barberos disponibles para realizar dicha atención.

### Información visualizada
- Nombre del profesional
- Especialidad
- Calificación promedio
- Descripción profesional

### Objetivo
Brindar una experiencia personalizada y permitir la libre elección del profesional.

---

## 3. Consulta de Disponibilidad

El sistema consulta automáticamente la agenda del barbero seleccionado y filtra únicamente los horarios disponibles.

### Validaciones realizadas
- Horarios laborales configurados
- Turnos ya reservados
- Bloqueos manuales
- Duración del servicio solicitado

### Resultado
El cliente únicamente puede seleccionar horarios válidos y disponibles.

---

## 4. Generación de la Reserva

Una vez seleccionado el horario, el sistema crea una reserva preliminar con estado:

```text
PENDIENTE
```

### Datos registrados
- Cliente
- Servicio
- Barbero
- Fecha y hora
- Precio
- Estado inicial

### Objetivo
Mantener el turno bloqueado temporalmente mientras se procesa el pago.

---

## 5. Procesamiento del Pago

El sistema genera automáticamente una orden de pago utilizando la API de Mercado Pago.

### Funcionalidades
- Generación de preferencia de pago
- Integración con Checkout
- Validación de transacciones
- Recepción de Webhooks

### Métodos soportados
- Tarjetas de crédito
- Tarjetas de débito
- Transferencias
- Dinero en cuenta

---

## 6. Validación Automática del Pago

Mercado Pago notifica al backend el resultado de la operación mediante Webhooks.

### Resultado esperado
Si el pago es aprobado:

```text
PENDIENTE → CONFIRMADO
```

### Acciones automáticas
- Confirmación del turno
- Persistencia del pago
- Actualización de disponibilidad
- Envío de notificaciones

---

## 7. Envío de Notificaciones

Luego de la confirmación, el sistema envía notificaciones automáticas tanto al cliente como al barbero.

### Eventos notificados
- Confirmación de reserva
- Recordatorio previo al turno
- Cancelaciones
- Pagos aprobados

### Canales posibles
- Correo electrónico
- WhatsApp
- Notificaciones internas

---

# Casos Especiales y Validaciones

## Cancelaciones de Turnos

El sistema permite cancelar reservas bajo determinadas condiciones definidas por la barbería.

### Acciones automáticas
- Cambio de estado del turno
- Liberación inmediata del horario
- Actualización de disponibilidad

### Flujo

```text
CONFIRMADO → CANCELADO
```

---

## Pagos Rechazados

Si Mercado Pago rechaza la operación:

```text
PENDIENTE → CANCELADO
```

### Acciones automáticas
- Cancelación de la reserva
- Liberación del horario
- Posibilidad de reintento de pago

### Objetivo
Evitar bloqueos innecesarios de agenda.

---

## Prevención de Superposición de Turnos

El backend implementa validaciones estrictas para evitar reservas duplicadas o conflictos horarios.

### Validaciones aplicadas
- Verificación de horarios existentes
- Bloqueo transaccional
- Validación por rango horario
- Control de concurrencia

### Resultado
No pueden existir dos turnos simultáneos para el mismo barbero.

---

# Estados del Flujo de Reservas

El sistema utiliza distintos estados para representar el ciclo de vida de un turno.

## Estados principales

```text
PENDIENTE → CONFIRMADO → COMPLETADO
           ↓
       CANCELADO
```

---

## Descripción de Estados

| Estado | Descripción |
|---|---|
| PENDIENTE | Reserva creada esperando validación de pago |
| CONFIRMADO | Pago aprobado y turno reservado |
| COMPLETADO | Servicio realizado exitosamente |
| CANCELADO | Reserva anulada manual o automáticamente |

---

# Beneficios Operativos

La automatización del flujo de reservas aporta múltiples beneficios tanto para clientes como para administradores.

## Beneficios principales

### Reducción de errores humanos
Se elimina la gestión manual de agendas mediante papel o WhatsApp.

### Prevención de doble reserva
Las validaciones de disponibilidad evitan conflictos de horarios.

### Automatización administrativa
Los pagos, confirmaciones y recordatorios se procesan automáticamente.

### Mejor experiencia de usuario
El cliente puede reservar y pagar de forma rápida desde cualquier dispositivo.

### Optimización del negocio
La barbería obtiene mayor organización, control y trazabilidad de la operación diaria.