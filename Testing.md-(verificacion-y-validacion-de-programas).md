# Barber Life — Plan de Pruebas

## Integrantes

- Ignacio Cantoni
- Miguel Scaccia
- Agustin Ceballo
- Rodrigo Rojas
- Pablo Peralta
- Agustin Gibaut

---

## Introducción

**Barber Life** es una aplicación web orientada a la gestión integral de una barbería.

El presente documento contiene el **Plan de Pruebas (QA)** realizado sobre los flujos funcionales implementados en el sistema, relevados directamente desde el código fuente:

- `backend/gestión/`
- `frontend/src/app/`

La ejecución de las pruebas corresponde al período **16/09/2026 – 17/09/2026**.

El objetivo es verificar el correcto funcionamiento de los principales módulos, la autenticación, la gestión de turnos, la persistencia de datos y los dashboards según el rol del usuario.

---

# Requerimientos Funcionales

Los requerimientos considerados durante las pruebas fueron:

| ID | Requerimiento |
|---|---|
| RF01 | Registro de un nuevo cliente con datos válidos. |
| RF06 | Un barbero visualiza únicamente sus propios turnos. |
| RF13 | Filtrado de turnos por estado y búsqueda. |
| RF17 | Cálculo del ranking de servicios más solicitados. |
| RF18 | Inclusión de los ingresos del mes en el Dashboard de Admin. |
| RF22 | Aislamiento de datos por barbero a nivel de queryset y restricción del dashboard según el rol. |
| RF23 | Acceso a la ruta raíz de la aplicación. |

---

## Resumen

**31 casos ejecutados**

| Resultado | Cantidad |
|---|---:|
| Aprobados | 28 |
| Fallidos | 3 |
| Bloqueados | 0 |
| **Total** | **31** |