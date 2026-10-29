# Barber Life — Testing
 
Punto de entrada único a la documentación de calidad del proyecto. Última actualización: 29/10/2026 (cierre del Sprint 4).
 
## Integrantes
 
- Ignacio Cantoni — Scrum Master (coordinación de QA, Plan de Pruebas, planilla, retests y Wiki; tests de turnos y de métodos no permitidos, y E2E de accesibilidad)
- Miguel Scaccia — Product Owner (criterios de aceptación y validación de HU; base de los tests de backend y estructura E2E con Playwright)
- Agustín Ceballos — Backend (tests de catálogo, perfiles, notificaciones y reseñas, emails, filtros y exportación de turnos, WebSocket)
- Rodrigo Rojas — Backend (tests de pagos y notificaciones; colección Postman de Autenticación y RBAC)
- Pablo Peralta — Frontend y UX (tests de autenticación, catálogo, perfiles, foto de perfil y login con Google; colección Postman de Catálogo y turnos; accesibilidad de login y registro)
 
- Autoría verificada con el historial de Git, detallada en [`docs/Participacion_Individual.md`](https://github.com/LigaDevPro/Barber_Life/blob/develop/docs/Participacion_Individual.md).
 
Fabricio Agustín Gibaut participó hasta el Sprint 3 y dejó el equipo.
 
---
 
## Introducción
 
**Barber Life** es una aplicación web de gestión integral de una barbería (turnos, servicios, pagos, reseñas, notificaciones y estadísticas). El **Plan de Pruebas (QA)** define cómo se verifica y valida el sistema a partir del código de la rama `develop` (`backend/gestion/` y `frontend/src/app/`).
 
La ejecución manual del Sprint 3 corresponde al 16/09/2026 – 17/09/2026. En el Sprint 4 se incorporó la automatización en tres capas (backend, API y E2E), el análisis de accesibilidad (WCAG 2.2 AA) y la matriz de trazabilidad extendida. El Plan de Pruebas está en su versión 3.0 e incluye el Reporte de Bugs.
 
---
 
## 1. Documentación de calidad
 
| Documento | Enlace |
|---|---|
| Plan de Pruebas y Reporte de Bugs (Google Docs) | [Plan de Pruebas y Reporte de Bugs — Barber Life](https://docs.google.com/document/d/1dg9J-clHbRHBnNaeFK72XMScFXutIeO_rqgU-WmFUEM/edit?usp=sharing) |
| Planilla de Test Cases (Google Sheets) | [Casos de Pruebas — Barber Life](https://docs.google.com/spreadsheets/d/1rHwTccO6PDEzEKJEwf7A-S_jyi6Byszlh4furdDF_IU/edit?usp=sharing) |
| Matriz de Trazabilidad extendida (HU → caso → test automatizado → resultado → bug) | [Matriz Trazabilidad](https://docs.google.com/spreadsheets/d/1nl5xzTtTvCRvyk13FkRRCvyF5CGLA6B-lZ803TmNSPU/edit?usp=sharing) |
| Reporte de Bugs | Sección *Reporte de bugs* del Plan de Pruebas. Seguimiento en [Issues con la etiqueta `bug`](https://github.com/LigaDevPro/Barber_Life/issues?q=is%3Aissue+label%3Abug) |
| Informe de Accesibilidad | [`docs/accesibilidad/Informe_Accesibilidad.md`](https://github.com/LigaDevPro/Barber_Life/blob/develop/docs/accesibilidad/Informe_Accesibilidad.md) |
| Participación individual (autoría de tests y hallazgos por integrante) | [`docs/Participacion_Individual.md`](https://github.com/LigaDevPro/Barber_Life/blob/develop/docs/Participacion_Individual.md) |
| Tablero Kanban y Milestone | [Proyecto Kanban](https://github.com/orgs/LigaDevPro/projects/5) · [Milestone *Sprint 4 - Octubre 2026*](https://github.com/LigaDevPro/Barber_Life/milestone/5) |
| Modelo ABP | [ModeloABP](https://docs.google.com/document/d/1We2IBkI9ZAH1vCh_nK16PxFEja6SLCyf/edit?usp=sharing&ouid=107615273479965966277&rtpof=true&sd=true) |
| POSTER | [PosterABP](https://drive.google.com/file/d/1nbFNXhrZX0DGNTCqafbAiK4d49gmMn6M/view?usp=sharing) |
 
Los casos de prueba se vinculan con los criterios de aceptación de cada Historia de Usuario en la columna **HU** de la matriz (por ejemplo `TA-BE-001` → US06, criterios de registro de cliente). La Matriz tiene cinco hojas: *Matriz Trazabilidad* (los 312 tests, cada uno con su historia, caso manual, resultado, bug y quién lo diseñó), *Trazabilidad inversa* (los 48 casos manuales y los tests que los cubren), *Trazabilidad por HU* (las historias US01 a US21 del Product Backlog con sus casos, tests, resultado y bugs), *Bugs* (defectos, hallazgo de usabilidad y hallazgos de accesibilidad con su Issue) y *Resumen*.
 
## Requerimientos funcionales considerados
 
| ID | Requerimiento |
|---|---|
| RF01 | Registro de un nuevo cliente con datos válidos. |
| RF06 | Un barbero visualiza únicamente sus propios turnos. |
| RF13 | Filtrado de turnos por estado y búsqueda. |
| RF17 | Cálculo del ranking de servicios más solicitados. |
| RF18 | Inclusión de los ingresos del mes en el Dashboard de Admin. |
| RF22 | Aislamiento de datos por barbero a nivel de queryset y restricción del dashboard según el rol. |
| RF23 | Acceso a la ruta raíz de la aplicación. |
 
Además, la automatización del Sprint 4 cubre RF07–RF12 (servicios, horarios y turnos), RF14–RF16 (pagos), RF26–RF32 (reseñas, perfiles, notificaciones) y los RNF de accesibilidad (RNF03–RNF05).
 
## Resumen de la ejecución manual
 
32 casos manuales ejecutados el 17/09/2026, con re-test de evidencia el 15/10/2026 (módulos 1 a 5):
 
| Resultado | Cantidad |
|---|---:|
| Aprobados | 28 |
| Fallidos | 4 |
| Bloqueados | 0 |
| **Total** | **32** |
 
Fallidos: TEST-L-001 (#47), TEST-L-005 (#48), TEST-T-006 (#49) y TEST-T-007 (#197; reserva de turnos, RF10, no implementada en ese momento). Los tres primeros están corregidos en `develop` y re-testeados; el re-test de TEST-L-001 (email con tilde) se registró con captura el 15/10/2026. La reserva de turnos se implementó después y la cubre TEST-UI-003 (automatizado). Los 16 casos de los módulos 6 a 8 (interfaz, accesibilidad y valores límite) se ejecutaron el 14/10/2026 y están aprobados, para un total de 48 casos en la planilla.
 
### Diseñador y ejecutor de los casos manuales
 
Los 32 casos de los módulos 1 a 5 los diseñó y ejecutó Ignacio Cantoni el 17/09/2026. Para el intercambio de roles, el 28/10/2026 otra persona del equipo volvió a ejecutar un caso de cada módulo siguiendo los pasos de la Planilla, y los cinco dieron el resultado esperado:
 
| Caso | Diseñó | Re-ejecutó (28/10/2026) | Estado |
|---|---|---|---|
| TEST-G-003 | Ignacio Cantoni | Agustín Ceballos | Aprobado |
| TEST-L-009 | Ignacio Cantoni | Rodrigo Rojas | Aprobado |
| TEST-T-003 | Ignacio Cantoni | Pablo Peralta | Aprobado |
| TEST-DB-001 | Ignacio Cantoni | Miguel Scaccia | Aprobado |
| TEST-F-004 | Ignacio Cantoni | Miguel Scaccia | Aprobado |
 
La Planilla tiene las columnas *Diseñó*, *Ejecutó* y las de la re-ejecución. En los tests automatizados, quién diseñó cada uno está en la Matriz y en [`docs/Participacion_Individual.md`](https://github.com/LigaDevPro/Barber_Life/blob/develop/docs/Participacion_Individual.md).
 
## 2. Estrategia de automatización
 
Se decidió qué automatizar con el checklist de la consigna: ejecución repetitiva, resultado determinista y costo de automatizar menor que el de ejecutar a mano N veces. Las pruebas exploratorias, de usabilidad y de un solo uso se dejan manuales.
 
| Capa de la pirámide | Herramienta | Tests | Código |
|---|---|---|---|
| Unitaria / integración (backend) | Django `APITestCase` + coverage.py (PostgreSQL) | 192 (13 archivos) | AUT-BE |
| API | Postman + Newman (2 colecciones) | 75 requests, 349 aserciones | AUT-API |
| UI / E2E | Playwright + pytest (Page Object Model) + axe-core | 45 (8 de flujos críticos, 33 de accesibilidad por pantalla y 4 de teclado) | AUT-E2E, ACC |
| **Total** | | **312** (192 + 75 + 45) | |
 
La base de la pirámide son los 192 tests de backend (rápidos, corren en cada commit en CI); la capa media cubre el contrato HTTP; en la punta hay pocos E2E de flujos críticos y de accesibilidad.
 
#### Qué se automatizó y por qué
- Backend: reglas de negocio, permisos por rol (RBAC), validaciones, pagos con Mercado Pago simulado, notificaciones. Son repetitivos, deterministas y baratos.
- API: contrato (códigos HTTP, estructura de respuesta) con casos positivos y negativos, desde afuera.
- E2E: login, CRUD de servicios, reserva de turno, horarios ya pasados y accesibilidad (axe-core, título e idioma, reflow a 320 px, teclado, foco al cambiar de vista, `aria-pressed`).
#### Qué se dejó manual
- Recorrido con lector de pantalla (NVDA) y revisión visual de contraste: dependen de percepción humana. El recorrido con NVDA está documentado en el Informe de Accesibilidad.
- Pruebas exploratorias de usabilidad (SUS) y pagos reales con Mercado Pago.
## 3. Cómo ejecutar las pruebas
 
### Requisitos previos
- Docker Desktop, Python 3.10+ (para E2E) y Node.js (para Newman).
- Levantar el stack: `docker compose up --build` (frontend en `:4200`, API en `:8000`).
- Cargar datos demo (una vez): `docker compose exec backend python manage.py seed_demo`.
  Cuentas: `admin@barberlife.com` / `admin1234`, `barbero@barberlife.com` / `barbero1234`, clientes con contraseña `cliente1234`.
### Backend (AUT-BE)
```bash
docker compose exec backend python manage.py test gestion -v 2
# con cobertura (como en CI)
docker compose exec backend sh -c "coverage run manage.py test gestion && coverage report --fail-under=75"
```
Variables: las del `docker-compose.yml`. En CI se usa PostgreSQL 16 como servicio.
 
**Base de datos de prueba:** los tests no tocan la base de desarrollo. Django crea una base temporal `test_barberlife` en el mismo PostgreSQL al empezar, aplica las migraciones y la elimina al terminar (el usuario `barberlife` del compose tiene permiso para crear bases). Si una corrida se interrumpe y queda una `test_barberlife` colgada, Django pregunta si la borra. MongoDB, Mercado Pago y los emails están simulados (`tests/base.py`, `mail.outbox`), así que no se necesita Mongo ni internet.
 
**Reporte de cobertura (HTML):** para verlo en local: `docker compose exec backend sh -c "coverage run manage.py test gestion && coverage html"` y abrir `backend/htmlcov/index.html`. En CI queda publicado en cada ejecución: [Actions → CI](https://github.com/LigaDevPro/Barber_Life/actions/workflows/ci.yml) → ejecución → *Artifacts* → `reporte-cobertura-backend` (`htmlcov` y `coverage.xml`).
 
### API con Newman (AUT-API)
```bash
npm install -g newman newman-reporter-html
cd tests/api/auth-rbac
newman run AuthRBAC.postman_collection.json -e entorno.local.json -r cli,html,junit,json
cd ../catalogo-turnos
newman run CatalogoTurnos.postman_collection.json -e entorno.local.json -r cli,html,junit,json
```
Requiere la API en `localhost:8000` con `seed_demo`. Cada carpeta guarda su reporte (`reporte_newman.html`) y un `resultados.md` que se genera con `python tests/api/generar_resultados.py <carpeta>`. Cada request valida código HTTP, tiempo de respuesta (< 3000 ms), cabecera `Content-Type` y cuerpo JSON. Detalle completo en [`tests/api/README.md`](https://github.com/LigaDevPro/Barber_Life/blob/develop/tests/api/README.md).
 
### E2E con Playwright (AUT-E2E y ACC)
```bash
cd e2e
python -m venv .venv
source .venv/Scripts/activate        # Windows (Git Bash); en Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium
python -m pytest -v                   # headless
python -m pytest -v --headed          # viendo el navegador
```
Variables opcionales: `BASE_URL` (por defecto `http://localhost:4200`), `API_URL` (`http://localhost:8000/api`), `ADMIN_EMAIL`, `ADMIN_PASSWORD`.
 
**Reporte HTML de Playwright:** cada corrida genera `e2e/reportes/reporte_e2e.html` (autocontenido, se abre con el navegador). Las capturas, videos y traces de los fallos quedan en `e2e/reportes/artefactos/`. En CI se publican como artefactos `reporte-playwright` y `reporte-newman` de cada ejecución en [Actions → CI](https://github.com/LigaDevPro/Barber_Life/actions/workflows/ci.yml).
 
Convenciones: selectores `data-testid` → rol ARIA → texto (sin XPath ni clases CSS); un Page Object por pantalla, sin aserciones; patrón AAA con comentarios; sin `sleep`; cada cliente de prueba se crea por API (hermético).
 
## 4. Resultados
 
Última corrida: **27/10/2026** sobre `develop`.
 
| Suite | Resultado | Evidencia |
|---|---|---|
| Backend | **192/192 OK** · cobertura 95 % (umbral de CI: 75 %) | Job *Backend* de CI; artefacto `reporte-cobertura-backend` (`htmlcov`, `coverage.xml`) |
| API — Auth y RBAC | 26 requests, 115 aserciones, **0 fallidas** | [`tests/api/auth-rbac/`](https://github.com/LigaDevPro/Barber_Life/tree/develop/tests/api/auth-rbac) (`reporte_newman.html`, `resultados.md`) |
| API — Catálogo y turnos | 49 requests, 234 aserciones, **0 fallidas** | [`tests/api/catalogo-turnos/`](https://github.com/LigaDevPro/Barber_Life/tree/develop/tests/api/catalogo-turnos) |
| E2E (flujos) | **8/8 OK** (login, CRUD de servicios, reserva, horarios ya pasados) | [`e2e/reportes/reporte_e2e.html`](https://github.com/LigaDevPro/Barber_Life/blob/develop/e2e/reportes/reporte_e2e.html) y artefacto `reporte-playwright` |
| E2E (accesibilidad) | **33/33 + 4/4 OK** (axe, título e idioma, reflow en 11 pantallas; teclado; foco; `aria-pressed`) | idem |
 
Estado del pipeline: el CI ejecuta en cada Pull Request y push a `develop` o `main` tres trabajos: **Backend** (migraciones al día y suite completa con cobertura mínima del 75 %), **Frontend** (build de Angular) y **API (Newman) y E2E (Playwright)**, que levanta Docker Compose, carga `seed_demo` y corre las dos colecciones y los 45 tests de Playwright. Los reportes de cada ejecución quedan como artefactos. `docker compose up` levanta el stack completo con un solo comando (corregido en el PR #155 con el `.dockerignore` del frontend).
 
**Evidencia de la corrida del 27/10/2026** (ejecución del CI sobre `develop`, con los tres trabajos en verde):
 
| Evidencia | Enlace |
|---|---|
| Ejecución del CI (log de los tres trabajos) | [Actions → CI, corrida del 27/10/2026](https://github.com/LigaDevPro/Barber_Life/actions/runs/40613573745) |
| Reporte HTML de Playwright (45 tests) | [Artefacto `reporte-playwright`](https://github.com/LigaDevPro/Barber_Life/actions/runs/40613573745/artifacts/12783759929) · copia versionada: [`e2e/reportes/reporte_e2e.html`](https://github.com/LigaDevPro/Barber_Life/blob/develop/e2e/reportes/reporte_e2e.html) |
| Reportes de Newman (75 requests, 349 aserciones) | Artefacto `reporte-newman` de la misma [ejecución](https://github.com/LigaDevPro/Barber_Life/actions/runs/40613573745) · copia versionada en `tests/api/*/reporte_newman.html` |
| Cobertura del backend (95 %) | Artefacto `reporte-cobertura-backend` de la misma [ejecución](https://github.com/LigaDevPro/Barber_Life/actions/runs/40613573745) (`htmlcov/index.html`) |
| Copia de respaldo de los tres reportes (zip) | [Carpeta de Drive: Reportes (cobertura, Newman y Playwright)](https://drive.google.com/drive/folders/1-HDk2fXviVmj4Q1g3mTB0dWmQ9j6Kmu1) |
 
Los artefactos de Actions requieren iniciar sesión en GitHub y se conservan 90 días; por eso se guarda además una copia en Drive. Los archivos `.html` no se muestran en GitHub: hay que descargarlos y abrirlos en el navegador.
 
Las aserciones de Newman crecieron de 124 a 349 al sumar, a nivel de colección, tres verificaciones comunes a los 75 requests: tiempo de respuesta, cabecera `Content-Type` y cuerpo JSON válido.
 
### Bugs funcionales y hallazgo de usabilidad
 
| ID | Issue | Caso | Severidad | Corrección |
|---|---|---|---|---|
| BUG-001 Login rechazado con email con tilde | [#47](https://github.com/LigaDevPro/Barber_Life/issues/47) | TEST-L-001 | Crítica | PR #94 (Agustín Ceballos); regresión automatizada |
| BUG-002 Mensaje incorrecto para cuenta inactiva | [#48](https://github.com/LigaDevPro/Barber_Life/issues/48) | TEST-L-005 | Media | PR #96 (Rodrigo Rojas) |
| BUG-003 Estado inválido devuelve el mensaje del framework | [#49](https://github.com/LigaDevPro/Barber_Life/issues/49) | TEST-T-006 | Media | PR #94 (Agustín Ceballos) |
| BUG-004 La reserva de turnos (RF10) no estaba implementada | [#197](https://github.com/LigaDevPro/Barber_Life/issues/197) | TEST-T-007 | Crítica | Implementada en los Sprints 3 y 4; cubierta por TEST-UI-003 y los tests de reserva |
| BUG-005 Respuestas de error inconsistentes en perfiles, notificaciones y reseñas | [#90](https://github.com/LigaDevPro/Barber_Life/issues/90) | TEST-LIM-002, TEST-LIM-005 | Media | PR #156 (Agustín Ceballos), con 2 tests de regresión nuevos (TA-BE-108 y TA-BE-109) y 2 de perfiles actualizados |
| HALLAZGO Solicitar turno ofrecía horarios de hoy que ya pasaron | [#198](https://github.com/LigaDevPro/Barber_Life/issues/198) | TEST-UI-003 | Baja | Commit `b4b341b` |
 
Los hallazgos de accesibilidad (A11Y-01 a A11Y-13) están en la sección 5.
 
Los 83 tests agregados el 16/10/2026 (PR #158 a #165: `test_emails`, `test_foto_perfil`, `test_login_google`, `test_turnos_filtros_exportacion` y `test_websocket_notificaciones`) están registrados en la Matriz de trazabilidad con su autor.
 
## 5. Accesibilidad
 
- **Informe completo:** [`docs/accesibilidad/Informe_Accesibilidad.md`](https://github.com/LigaDevPro/Barber_Life/blob/develop/docs/accesibilidad/Informe_Accesibilidad.md) (WCAG 2.2 AA, 11 pantallas).
- **Método:** axe-core en Playwright (0 violaciones críticas o serias en las 11 pantallas, escritorio y celular), Lighthouse (≥ 94 antes y 100 después en escritorio, 100 en celular), checklist manual y recorrido con NVDA (login → solicitar turno).
- **Hallazgos:** 13 bugs `A11Y-01` a `A11Y-13` con la etiqueta `accessibility`, todos corregidos y verificados. Dos salieron del recorrido manual con NVDA: A11Y-12 (foco al cambiar de ruta) y A11Y-13 (estado de selección con `aria-pressed`).
- **Issues:** [filtrar por la etiqueta `accessibility`](https://github.com/LigaDevPro/Barber_Life/issues?q=is%3Aissue+label%3Aaccessibility).
- **Tests automáticos:** `e2e/tests/test_accesibilidad.py` (ACC-01 a ACC-03, 11 pantallas) y `e2e/tests/test_accesibilidad_teclado.py` (ACC-04, ACC-05, A11Y-12, A11Y-13).
 
### Criterio WCAG por caso de prueba
| Caso | Qué verifica | Criterio WCAG |
|---|---|---|
| ACC-01 | 0 violaciones críticas o serias de axe-core en cada pantalla | 1.1.1, 1.3.1, 1.4.3, 2.4.x, 4.1.2 (reglas `wcag2a`, `wcag2aa`, `wcag21aa` y `wcag22aa`) |
| ACC-02 | Título propio por ruta e idioma `es` | 2.4.2, 3.1.1 |
| ACC-03 | Sin scroll horizontal a 320 px | 1.4.10 |
| ACC-04 | El foco entra al diálogo y Tab no sale | 2.4.3 |
| ACC-05 | Esc cierra el diálogo | 2.1.2 |
| A11Y-12 | El foco pasa al título al cambiar de vista | 2.4.3 |
| A11Y-13 | La opción elegida se anuncia (`aria-pressed`) | 4.1.2 |
| Manual (NVDA) | Recorrido login → solicitar turno con lector de pantalla; encontró A11Y-12 y A11Y-13, que axe no detecta | 2.4.3, 4.1.2 |
### Bugs de accesibilidad corregidos
 
| Bug | Issue | Criterio WCAG |
|---|---|---|
| A11Y-01 Atributo `lang="en"` en la etiqueta html con contenido en español | [#132](https://github.com/LigaDevPro/Barber_Life/issues/132) | 3.1.1 |
| A11Y-02 Todas las rutas con el mismo título | [#133](https://github.com/LigaDevPro/Barber_Life/issues/133) | 2.4.2 |
| A11Y-03 Campos del login sin etiqueta accesible | [#134](https://github.com/LigaDevPro/Barber_Life/issues/134) | 1.3.1, 3.3.2, 4.1.2 |
| A11Y-04 Errores de campo no anunciados ni asociados | [#135](https://github.com/LigaDevPro/Barber_Life/issues/135) | 3.3.1, 4.1.3 |
| A11Y-05 Insignia de notificaciones con contraste 3.84:1 | [#137](https://github.com/LigaDevPro/Barber_Life/issues/137) | 1.4.3 |
| A11Y-06 Nombre accesible sin el texto visible (campanita y avatar) | [#138](https://github.com/LigaDevPro/Barber_Life/issues/138) | 2.5.3 |
| A11Y-07 Modales sin gestión de foco, Esc ni trampa de Tab | [#140](https://github.com/LigaDevPro/Barber_Life/issues/140) | 2.1.2, 2.4.3 |
| A11Y-08 Login y registro sin landmark `main` | [#141](https://github.com/LigaDevPro/Barber_Life/issues/141) | 1.3.1 |
| A11Y-09 Logo con `alt` redundante | [#142](https://github.com/LigaDevPro/Barber_Life/issues/142) | 1.1.1 |
| A11Y-10 Botón "Sí, cancelar turno" con contraste 3.84:1 | [#143](https://github.com/LigaDevPro/Barber_Life/issues/143) | 1.4.3 |
| A11Y-11 Texto blanco sobre degradado con contraste insuficiente | [#144](https://github.com/LigaDevPro/Barber_Life/issues/144) | 1.4.3 |
| A11Y-12 Sin gestión del foco al navegar entre vistas | [#145](https://github.com/LigaDevPro/Barber_Life/issues/145) | 2.4.3 |
| A11Y-13 Opción elegida sin estado anunciado (`aria-pressed`) | [#154](https://github.com/LigaDevPro/Barber_Life/issues/154) | 4.1.2 |
 
## 6. Evidencia del Kanban
 
<img width="1897" height="840" alt="image" src="https://github.com/user-attachments/assets/5e4111e2-5eef-49fd-a060-22f0487bbbc2" />
<img width="270" height="745" alt="image" src="https://github.com/user-attachments/assets/12db1593-cadf-4d9f-b225-3cdc46e0c2eb" />
<img width="248" height="735" alt="image" src="https://github.com/user-attachments/assets/1f130849-7ae1-4711-995f-3e238095d5c5" />
<img width="248" height="735" alt="image" src="https://github.com/user-attachments/assets/7d5396b5-9542-4b26-9070-3b5001fc5b91" />
<img width="247" height="726" alt="image" src="https://github.com/user-attachments/assets/3bbf4dde-f63d-458f-a952-bd0c35f9a0dd" />
<img width="238" height="738" alt="image" src="https://github.com/user-attachments/assets/88a9b347-88f2-415b-9a96-25078f128e85" />
<img width="255" height="704" alt="image" src="https://github.com/user-attachments/assets/3551d4c7-fe71-4493-af6e-382a7c3c980a" />
