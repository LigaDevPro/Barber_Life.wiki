<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Base de Datos Relacional</h1>
<p>Este documento describe el modelo de base de datos de <strong>Barber Life</strong>. El diagrama entidad-relación puede consultarse en el siguiente enlace:</p>
<p>🔗 <a href="https://dbdiagram.io/d/6a80d97dc6a866c90774b1e0">Diagrama Relacional</a></p>
<p><img src="https://i.ibb.co/qMG6wdD3/Untitled.png" alt="Diagrama Relacional - Barber Life"></p>
<hr>
<h2>1. Descripción general</h2>
<p>El sistema gestiona turnos de una barbería, con usuarios que pueden ser <strong>administradores</strong>, <strong>barberos</strong> o <strong>clientes</strong>, servicios ofrecibles, horarios de atención por barbero, turnos reservados, pagos asociados y estadísticas diarias de rendimiento.</p>
<hr>
<h2>2. Enums (tipos enumerados)</h2>

Enum | Valores | Uso
-- | -- | --
rol_usuario | admin, barbero | Rol del usuario dentro del sistema
estado_usuario | activo, inactivo | Estado general de la cuenta
estado_turno | pendiente, confirmado, completado, cancelado | Estado del ciclo de vida de un turno
metodo_pago | mercado_pago, efectivo | Medio de pago utilizado
estado_pago | pendiente, aprobado, rechazado, reembolsado | Estado del pago


<hr>
<h2>5. Notas de diseño</h2>
<ul>
<li>El modelo separa <code>USUARIOS</code> de <code>BARBEROS</code>/<code>CLIENTES</code> para centralizar autenticación y rol, evitando duplicar campos comunes.</li>
<li><code>BARBERO_SERVICIO</code> es una tabla intermedia que resuelve la relación N:M entre barberos y servicios, e incorpora además el horario asociado y un precio personalizado por barbero.</li>
<li>La relación <code>TURNOS</code>–<code>PAGOS</code> es 1:1, asumiendo que cada turno genera un único pago (no se contemplan pagos parciales en este modelo).</li>
<li><code>ESTADISTICAS_DIARIAS</code> funciona como tabla de agregación para reportes, evitando recalcular métricas sobre <code>TURNOS</code> en cada consulta.</li>
</ul></body></html><!--EndFragment-->
</body>

---

## 1. Descripción general

El sistema gestiona turnos de una barbería, con usuarios que pueden ser **administradores**, **barberos** o **clientes**, servicios ofrecibles, horarios de atención por barbero, turnos reservados, pagos asociados y estadísticas diarias de rendimiento.

---

## 2. Enums (tipos enumerados)

| Enum | Valores | Uso |
|---|---|---|
| `rol_usuario` | `admin`, `barbero` | Rol del usuario dentro del sistema |
| `estado_usuario` | `activo`, `inactivo` | Estado general de la cuenta |
| `estado_turno` | `pendiente`, `confirmado`, `completado`, `cancelado` | Estado del ciclo de vida de un turno |
| `metodo_pago` | `mercado_pago`, `efectivo` | Medio de pago utilizado |
| `estado_pago` | `pendiente`, `aprobado`, `rechazado`, `reembolsado` | Estado del pago |

---

## 3. Tablas

### 3.1 USUARIOS
Tabla base de autenticación/identidad. Tanto barberos como clientes tienen un registro asociado acá.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_usuario` | `int` (PK, auto-increment) | Identificador único del usuario |
| `rol` | `rol_usuario` | Rol: `admin` o `barbero` (los clientes se distinguen por su registro en `CLIENTES`) |
| `estado` | `estado_usuario` | `activo` / `inactivo` |
| `fecha_creacion` | `datetime` | Fecha de alta del usuario |

---

### 3.2 BARBEROS
Datos específicos de los usuarios que son barberos.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_barbero` | `int` (PK, auto-increment) | Identificador único del barbero |
| `id_usuario` | `int` (FK → `USUARIOS.id_usuario`, único, obligatorio) | Usuario asociado |
| `foto_perfil_url` | `varchar(500)` | URL de la foto de perfil |
| `activo` | `boolean` | Si el barbero está actualmente operativo |
| `fecha_creacion` | `datetime` | Fecha de alta como barbero |

---

### 3.3 CLIENTES
Datos específicos de los usuarios que son clientes.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_cliente` | `int` (PK, auto-increment) | Identificador único del cliente |
| `id_usuario` | `int` (FK → `USUARIOS.id_usuario`, único, obligatorio) | Usuario asociado |
| `fecha_nacimiento` | `date` | Fecha de nacimiento |
| `fecha_registro` | `datetime` | Fecha de registro como cliente |
| `activo` | `boolean` | Si la cuenta del cliente está activa |

---

### 3.4 HORARIOS
Disponibilidad horaria de cada barbero.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_horario` | `int` (PK, auto-increment) | Identificador único del horario |
| `id_barbero` | `int` (FK → `BARBEROS.id_barbero`, obligatorio) | Barbero al que pertenece el horario |
| `dia_semana` | `tinyint` | Día de la semana (1 a 7) |
| `hora_inicio` | `time` | Hora de inicio de atención |
| `hora_fin` | `time` | Hora de fin de atención |
| `intervalo_minutos` | `int` | Duración de cada bloque/turno disponible |
| `activo` | `boolean` | Si el horario está vigente |

---

### 3.5 SERVICIOS
Catálogo de servicios que ofrece la barbería.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_servicio` | `int` (PK, auto-increment) | Identificador único del servicio |
| `nombre` | `varchar(150)` | Nombre del servicio (ej. "Corte clásico") |
| `duracion_minutos` | `int` | Duración estimada del servicio |
| `precio` | `decimal(10,2)` | Precio base del servicio |
| `activo` | `boolean` | Si el servicio está disponible actualmente |

---

### 3.6 BARBERO_SERVICIO
Tabla intermedia (N:M) que vincula qué servicios ofrece cada barbero, en qué horario y a qué precio personalizado.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_barbero_servicio` | `int` (PK, auto-increment) | Identificador único del registro |
| `id_barbero` | `int` (FK → `BARBEROS.id_barbero`, obligatorio) | Barbero que ofrece el servicio |
| `id_servicio` | `int` (FK → `SERVICIOS.id_servicio`, obligatorio) | Servicio ofrecido |
| `id_horario` | `int` (FK → `HORARIOS.id_horario`, obligatorio) | Horario en el que se ofrece el servicio |
| `precio_personalizado` | `decimal(10,2)` | Precio particular de ese barbero para el servicio (puede diferir del precio base) |
| `activo` | `boolean` | Si la combinación barbero-servicio está activa |
| `fecha_creacion` | `datetime` | Fecha de creación del registro |

---

### 3.7 TURNOS
Reservas realizadas por los clientes.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_turno` | `int` (PK, auto-increment) | Identificador único del turno |
| `id_cliente` | `int` (FK → `CLIENTES.id_cliente`, obligatorio) | Cliente que reserva |
| `id_barbero` | `int` (FK → `BARBEROS.id_barbero`, obligatorio) | Barbero asignado |
| `id_servicio` | `int` (FK → `SERVICIOS.id_servicio`, obligatorio) | Servicio solicitado |
| `fecha_turno` | `date` | Fecha del turno |
| `hora_inicio` | `time` | Hora de inicio |
| `hora_fin` | `time` | Hora de finalización |
| `estado` | `estado_turno` | `pendiente`, `confirmado`, `completado` o `cancelado` |
| `observaciones` | `text` | Notas adicionales del turno |
| `fecha_creacion` | `datetime` | Fecha de creación de la reserva |

---

### 3.8 PAGOS
Pago asociado a cada turno (relación 1 a 1).

| Campo | Tipo | Descripción |
|---|---|---|
| `id_pago` | `int` (PK, auto-increment) | Identificador único del pago |
| `id_turno` | `int` (FK → `TURNOS.id_turno`, único, obligatorio) | Turno al que corresponde el pago |
| `monto_total` | `decimal(10,2)` | Monto total abonado |
| `metodo_pago` | `metodo_pago` | `mercado_pago` o `efectivo` |
| `estado` | `estado_pago` | `pendiente`, `aprobado`, `rechazado` o `reembolsado` |
| `fecha_pago` | `datetime` | Fecha y hora del pago |
| `comprobante_url` | `varchar(500)` | URL del comprobante (si aplica) |
| `transaction_id` | `varchar(255)` | ID de transacción (ej. Mercado Pago) |
| `fecha_creacion` | `datetime` | Fecha de creación del registro |

---

### 3.9 ESTADISTICAS_DIARIAS
Métricas agregadas de rendimiento por barbero y por día.

| Campo | Tipo | Descripción |
|---|---|---|
| `id_estadistica` | `int` (PK, auto-increment) | Identificador único |
| `fecha` | `date` | Fecha de la estadística |
| `id_barbero` | `int` (FK → `BARBEROS.id_barbero`, obligatorio) | Barbero al que corresponde |
| `turnos_realizados` | `int` | Cantidad de turnos completados ese día |
| `ingresos_totales` | `decimal(10,2)` | Ingresos generados ese día |
| `clientes_unicos` | `int` | Cantidad de clientes distintos atendidos |
| `servicio_mas_solicitado` | `int` | ID del servicio más solicitado ese día |
| `fecha_creacion` | `datetime` | Fecha de creación del registro |

---

## 4. Relaciones entre tablas

| Relación | Tipo | Descripción |
|---|---|---|
| `USUARIOS` ↔ `BARBEROS` | 1 a 1 | Cada usuario con rol barbero tiene un registro en `BARBEROS` |
| `USUARIOS` ↔ `CLIENTES` | 1 a 1 | Cada usuario cliente tiene un registro en `CLIENTES` |
| `BARBEROS` → `HORARIOS` | 1 a N | Un barbero tiene múltiples horarios de atención |
| `BARBEROS` → `BARBERO_SERVICIO` | 1 a N | Un barbero puede ofrecer varios servicios |
| `SERVICIOS` → `BARBERO_SERVICIO` | 1 a N | Un servicio puede ser ofrecido por varios barberos |
| `HORARIOS` → `BARBERO_SERVICIO` | 1 a N | Un horario puede estar vinculado a varias combinaciones barbero-servicio |
| `CLIENTES` → `TURNOS` | 1 a N | Un cliente puede reservar múltiples turnos |
| `BARBEROS` → `TURNOS` | 1 a N | Un barbero puede tener múltiples turnos asignados |
| `SERVICIOS` → `TURNOS` | 1 a N | Un servicio puede estar presente en múltiples turnos |
| `TURNOS` ↔ `PAGOS` | 1 a 1 | Cada turno tiene un único pago asociado |
| `BARBEROS` → `ESTADISTICAS_DIARIAS` | 1 a N | Un barbero acumula estadísticas por cada día |

---

## 5. Notas de diseño

- El modelo separa `USUARIOS` de `BARBEROS`/`CLIENTES` para centralizar autenticación y rol, evitando duplicar campos comunes.
- `BARBERO_SERVICIO` es una tabla intermedia que resuelve la relación N:M entre barberos y servicios, e incorpora además el horario asociado y un precio personalizado por barbero.
- La relación `TURNOS`–`PAGOS` es 1:1, asumiendo que cada turno genera un único pago (no se contemplan pagos parciales en este modelo).
- `ESTADISTICAS_DIARIAS` funciona como tabla de agregación para reportes, evitando recalcular métricas sobre `TURNOS` en cada consulta.
<hr>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Base de Datos No Relacional (MongoDB)</h1>
<p>Este documento describe el modelo de datos no relacional de <strong>Barber Life</strong>, diseñado para <strong>MongoDB</strong>. Se derivó del modelo relacional original, pero no es una traducción literal: se rediseñó pensando en cómo se consultan los datos en la aplicación, aplicando <strong>embedding</strong> (documentos anidados) para datos que se leen siempre juntos y <strong>referencing</strong> (ObjectId) para datos que crecen sin límite o se comparten entre muchos documentos.</p>
<p>🔗 <a href="https://dbdiagram.io/d/68e2e69fd2b621e4225bb639">Diagrama no relacional</a></p>
<p><img src="https://i.ibb.co/G4CNwvSN/Untitled-1.png" alt="Diagrama No Relacional - Barber Life"></p>
<hr>
<h2>1. Criterios de diseño</h2>

Criterio | Decisión
-- | --
Relación 1:1 (USUARIOS↔BARBEROS/CLIENTES) | Embebido: el perfil se guarda dentro del propio documento de usuario
Relación 1:N acotada (BARBEROS→HORARIOS, BARBEROS→servicios ofrecidos) | Embebido como array dentro de barberos, porque un barbero tiene pocos horarios/servicios y siempre se consultan junto con su perfil
Relación 1:1 (TURNOS↔PAGOS) | Embebido: el pago se guarda dentro del turno, porque no tiene sentido consultarlo por separado
Relaciones N:1 que crecen sin límite (CLIENTES→TURNOS, BARBEROS→TURNOS) | Referenciado: los turnos son una colección propia, con id_cliente e id_barbero como referencias, porque un cliente puede acumular cientos de turnos
Datos que se repiten en cada turno (nombre del servicio, precio al momento de la reserva) | Snapshot embebido: se copia el dato relevante dentro del turno para no perder el histórico si el servicio cambia de precio después
Agregaciones (ESTADISTICAS_DIARIAS) | Colección propia, poblada por un job/cron o generada on-demand con el aggregation framework


<hr>
<h2>4. Diferencias clave frente al modelo relacional</h2>
<ul>
<li>No existe la tabla intermedia <code>BARBERO_SERVICIO</code>: se resolvió embebiendo <code>servicios_ofrecidos</code> dentro de cada documento de barbero, ya que esa relación siempre se consulta junto al perfil del barbero y no crece de forma independiente.</li>
<li><code>PAGOS</code> deja de ser una colección propia y pasa a ser un subdocumento de <code>turnos</code>, porque su ciclo de vida está atado 1:1 al turno.</li>
<li>Los turnos guardan una <strong>copia del servicio</strong> (nombre, precio, duración) en el momento de la reserva, para que un cambio futuro en <code>servicios</code> no altere el histórico de turnos ya realizados.</li>
<li><code>ESTADISTICAS_DIARIAS</code> se mantiene como colección separada por ser datos de solo lectura pensados para reportes, evitando recalcular agregaciones pesadas en cada consulta.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Base de Datos No Relacional (MongoDB)

Este documento describe el modelo de datos no relacional de **Barber Life**, diseñado para **MongoDB**. Se derivó del modelo relacional (Base-de-Datos) original, pero no es una traducción literal: se rediseñó pensando en cómo se consultan los datos en la aplicación, aplicando **embedding** (documentos anidados) para datos que se leen siempre juntos y **referencing** (ObjectId) para datos que crecen sin límite o se comparten entre muchos documentos.

---

## 1. Criterios de diseño

| Criterio | Decisión |
|---|---|
| Relación 1:1 (`USUARIOS`↔`BARBEROS`/`CLIENTES`) | **Embebido**: el perfil se guarda dentro del propio documento de usuario |
| Relación 1:N acotada (`BARBEROS`→`HORARIOS`, `BARBEROS`→`servicios ofrecidos`) | **Embebido** como array dentro de `barberos`, porque un barbero tiene pocos horarios/servicios y siempre se consultan junto con su perfil |
| Relación 1:1 (`TURNOS`↔`PAGOS`) | **Embebido**: el pago se guarda dentro del turno, porque no tiene sentido consultarlo por separado |
| Relaciones N:1 que crecen sin límite (`CLIENTES`→`TURNOS`, `BARBEROS`→`TURNOS`) | **Referenciado**: los turnos son una colección propia, con `id_cliente` e `id_barbero` como referencias, porque un cliente puede acumular cientos de turnos |
| Datos que se repiten en cada turno (nombre del servicio, precio al momento de la reserva) | **Snapshot embebido**: se copia el dato relevante dentro del turno para no perder el histórico si el servicio cambia de precio después |
| Agregaciones (`ESTADISTICAS_DIARIAS`) | Colección propia, poblada por un job/cron o generada on-demand con el *aggregation framework* |

---

## 2. Colecciones

### 2.1 `usuarios`

Une lo que antes eran `USUARIOS` + `BARBEROS` o `CLIENTES`. El perfil específico se embebe según el rol.

```json
{
  "_id": ObjectId("..."),
  "rol": "barbero",                 // "admin" | "barbero" | "cliente"
  "estado": "activo",               // "activo" | "inactivo"
  "fecha_creacion": ISODate("2026-01-10T12:00:00Z"),

  // presente solo si rol = "barbero"
  "perfil_barbero": {
    "foto_perfil_url": "https://...",
    "activo": true,
    "horarios": [
      {
        "dia_semana": 1,
        "hora_inicio": "09:00",
        "hora_fin": "18:00",
        "intervalo_minutos": 30,
        "activo": true
      }
    ],
    "servicios_ofrecidos": [
      {
        "id_servicio": ObjectId("..."),
        "precio_personalizado": 5500.00,
        "activo": true
      }
    ]
  },

  // presente solo si rol = "cliente"
  "perfil_cliente": {
    "fecha_nacimiento": ISODate("1998-03-20"),
    "fecha_registro": ISODate("2026-02-01T10:00:00Z"),
    "activo": true
  }
}
```
---

### 2.2 `servicios`

Catálogo general de servicios. Se mantiene como colección propia porque es consultado por varios barberos y por el catálogo público.

```json
{
  "_id": ObjectId("..."),
  "nombre": "Corte clásico",
  "duracion_minutos": 30,
  "precio": 5000.00,
  "activo": true
}
```

---

### 2.3 `turnos`

Colección central del sistema. Referencia a `usuarios` (cliente y barbero) y embebe una copia (*snapshot*) del servicio y el pago.

```json
{
  "_id": ObjectId("..."),
  "id_cliente": ObjectId("..."),     // ref -> usuarios
  "id_barbero": ObjectId("..."),     // ref -> usuarios
  "servicio": {                      // snapshot del servicio al momento de reservar
    "id_servicio": ObjectId("..."),
    "nombre": "Corte clásico",
    "precio": 5500.00,
    "duracion_minutos": 30
  },
  "fecha_turno": ISODate("2026-09-01"),
  "hora_inicio": "10:00",
  "hora_fin": "10:30",
  "estado": "confirmado",            // "pendiente" | "confirmado" | "completado" | "cancelado"
  "observaciones": "",
  "pago": {                          // embebido: relación 1:1, no crece
    "monto_total": 5500.00,
    "metodo_pago": "mercado_pago",   // "mercado_pago" | "efectivo"
    "estado": "aprobado",            // "pendiente" | "aprobado" | "rechazado" | "reembolsado"
    "fecha_pago": ISODate("2026-09-01T09:55:00Z"),
    "comprobante_url": "https://...",
    "transaction_id": "MP-123456789"
  },
  "fecha_creacion": ISODate("2026-08-25T14:00:00Z")
}
```

---

### 2.4 `estadisticas_diarias`

Colección de agregados, pensada para lectura rápida en dashboards. Se puede poblar con un job diario o generar dinámicamente con `$group` sobre `turnos`.

```json
{
  "_id": ObjectId("..."),
  "fecha": ISODate("2026-08-24"),
  "id_barbero": ObjectId("..."),     // ref -> usuarios
  "turnos_realizados": 12,
  "ingresos_totales": 64000.00,
  "clientes_unicos": 10,
  "servicio_mas_solicitado": ObjectId("..."),  // ref -> servicios
  "fecha_creacion": ISODate("2026-08-25T00:05:00Z")
}
```

---

## 3. Índices recomendados

| Colección | Índice | Motivo |
|---|---|---|
| `usuarios` | `{ rol: 1, estado: 1 }` | Filtrar barberos/clientes activos rápidamente |
| `turnos` | `{ id_barbero: 1, fecha_turno: 1 }` | Agenda de un barbero por fecha |
| `turnos` | `{ id_cliente: 1, fecha_turno: -1 }` | Historial de turnos de un cliente |
| `turnos` | `{ estado: 1 }` | Filtrar turnos pendientes/confirmados |
| `servicios` | `{ activo: 1 }` | Catálogo público de servicios activos |
| `estadisticas_diarias` | `{ id_barbero: 1, fecha: -1 }` | Reportes por barbero ordenados por fecha |