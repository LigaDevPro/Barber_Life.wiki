# Especificacion de Requerimientos del Sistema (Barber Life)

## Requerimientos Funcionales

### Gestion de Usuarios y Perfiles
* Registro y Login: El sistema debe permitir el registro y autenticacion de usuarios, asignando roles de admin o barbero.
* Gestion de Clientes: El sistema debe registrar los datos personales de los clientes, vinculando su cuenta de usuario y permitiendo su activacion o desactivacion.
* Gestion de Perfiles de Barbero: El sistema debe permitir a los barberos gestionar su perfil, incluyendo carga de foto y configuracion de estado activo.

### Gestion de Servicios y Disponibilidad
* Catalogo de Servicios: El administrador debe poder crear, editar y desactivar servicios, definiendo nombre, duracion y precio estandar.
* Asignacion de Servicios: El barbero debe poder seleccionar los servicios que ofrece, estableciendo precios personalizados si aplica.
* Configuracion de Horarios: El barbero debe definir su disponibilidad semanal, especificando dias, franjas horarias e intervalos de tiempo.

### Gestion de Turnos
* Reserva de Turnos: El cliente debe poder agendar un turno seleccionando barbero, servicio y disponibilidad horaria.
* Ciclo de Vida del Turno: El sistema debe permitir cambiar el estado de los turnos entre pendiente, confirmado, completado o cancelado.
* Registro de Notas: El sistema debe permitir agregar observaciones adicionales al registrar o modificar un turno.

### Gestion de Pagos
* Procesamiento de Pagos: El sistema debe registrar los pagos asociados a un turno, capturando el monto, metodo de pago y estado de la transaccion.
* Validacion de Pagos: El sistema debe permitir asociar comprobantes y IDs de transacciones externas para verificar el estado del pago.

### Reportes y Estadisticas
* Generacion de Estadisticas: El sistema debe generar automaticamente un reporte diario por barbero que incluya: total de turnos, ingresos totales, conteo de clientes unicos y servicio mas solicitado.

## Requerimientos No Funcionales

* Integridad Referencial: El sistema debe garantizar que todas las transacciones mantengan la integridad mediante el uso estricto de claves foraneas, evitando registros huerfanos.
* Disponibilidad: El sistema debe estar operativo para permitir la reserva de turnos por parte de los clientes sin interrupciones.
* Escalabilidad: La estructura de la base de datos debe permitir el crecimiento del historial de turnos y pagos sin degradar el rendimiento de las consultas de estadisticas.
* Seguridad y Auditoria: Todos los registros deben conservar una fecha de creacion para fines de auditoria historica. Los cambios de estado deben realizarse de forma logica para preservar el historial de registros previos.
* Consistencia de Datos: El sistema debe validar que los precios personalizados tengan prioridad sobre los precios estandar definidos en el catalogo de servicios.