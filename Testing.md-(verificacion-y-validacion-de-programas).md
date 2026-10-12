# Barber Life — Plan de Pruebas

## Integrantes

- Ignacio Cantoni
- Miguel Scaccia
- Agustin Ceballos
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

## Entregables del Proyecto

A continuación se presentan los artefactos y documentos de prueba generados durante el proceso de Aseguramiento de Calidad (QA):

- [Casos de Pruebas — Barber Life (Google Sheets)](https://docs.google.com/spreadsheets/d/1rHwTccO6PDEzEKJEwf7A-S_jyi6Byszlh4furdDF_IU/edit?usp=sharing)
- [Plan de Pruebas — Barber Life (Google Docs)](https://docs.google.com/document/d/1dg9J-clHbRHBnNaeFK72XMScFXutIeO_rqgU-WmFUEM/edit?usp=sharing)
- [Reporte de Bugs — Barber Life (PDF en Drive)](https://drive.google.com/file/d/1NqkQMmuEykua5kmbd1AzBt14hhFudaEl/view?usp=sharing)
- [Reporte de Bugs — KANBAN](https://github.com/orgs/LigaDevPro/projects/5)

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