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

## Estrategia de pruebas

Se combinan pruebas manuales documentadas en la planilla (simulando flujos de trabajo e interacciones con la API) con pruebas automatizadas en tres capas: backend (Django APITestCase + coverage.py), API (Postman + Newman) y E2E (Playwright con Page Object Model). Tipos de prueba: funcional, negativa, regresión, smoke, integración, seguridad/RBAC y accesibilidad. Técnicas de diseño: partición de equivalencia, valores límite (longitud de email, contraseña mínima, precio y duración, paginación fuera de rango) y tablas de decisión para permisos por rol.

Entorno de pruebas:
- Cliente Frontend: Angular 21 (TypeScript 5.9, Node 22, pnpm 11.22.0) en localhost:4200.
- Servidor Backend: Django 6.1 + Django REST Framework 3.18, Python 3.14 (Docker; el CI usa 3.13), en localhost:8000.
- Base de datos: PostgreSQL 16 (relacional) y MongoDB 7 (notificaciones y auditoría).

---

## Criterios de veredicto,entrada, salida y suspensión

**Veredicto uniforme:** un caso es Aprobado solo si el resultado obtenido coincide con el esperado tal como está escrito antes de ejecutar. Si difiere en algo verificable es Fallido, aunque el objetivo general se cumpla. Los hallazgos de análisis van en Observaciones, nunca en el Resultado esperado.

**Entrada:** código integrado en develop, CI en verde, entorno levantado con Docker Compose, datos cargados con seed_demo y casos revisados por otro integrante.

**Salida / aceptación:** 100% de los casos críticos y altos ejecutados, 0 defectos críticos abiertos, cobertura de backend ≥ 75% (umbral del CI) y cada caso fallido con su bug asociado.

**Rechazo:** algún defecto crítico abierto o cobertura por debajo del umbral.

**Suspensión:** el entorno no levanta, el CI está roto en develop o falta un servicio externo sin mock disponible. Se reanuda al corregirlo.

---

## Estrategia de automatizacíon (Píramide)

- Base — Unitaria/integración backend: 103 tests (APITestCase sobre PostgreSQL, patrón AAA, cobertura 93%). Corren en cada commit en el CI
- Medio — API: colección Postman v2.1 con entorno local, ejecutada con Newman (reportes HTML y JUnit).
- Cima — UI/E2E: 3 flujos críticos con Playwright y Page Object Model (autenticación, CRUD de servicios y reserva de turno).
- Accesibilidad: axe-core, Lighthouse (meta ≥ 90) y checklist manual WCAG 2.2 AA.
- Se automatiza lo repetitivo, determinista y de costo menor al de ejecutar a mano varias veces. No se automatizan pruebas exploratorias ni de usabilidad. La planilla de trazabilidad lista los tests representativos; el total y la cobertura están en el reporte de coverage.

---

## Resumen

**31 casos ejecutados**

| Resultado | Cantidad |
|---|---:|
| Aprobados | 28 |
| Fallidos | 3 |
| Bloqueados | 0 |
| **Total** | **31** |