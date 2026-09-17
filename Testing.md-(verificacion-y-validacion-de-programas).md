<html><head></head><body><h1>Barber Life — Plan de Pruebas</h1><h2>Integrantes</h2><ul><li><p>Ignacio Cantoni</p></li><li><p>Miguel Scaccia</p></li><li><p>Agustin Ceballo</p></li><li><p>Rodrigo Rojas</p></li><li><p>Pablo Peralta</p></li><li><p>Agustin Gibaut</p></li></ul><hr><h2>Introducción</h2><p><strong>Barber Life</strong> es una aplicación web orientada a la gestión integral de una barbería.</p><p>El presente documento contiene el <strong>Plan de Pruebas (QA)</strong> realizado sobre los flujos funcionales implementados en el sistema, relevados directamente desde el código fuente:</p><ul><li><p><code inline="">backend/gestión/</code></p></li><li><p><code inline="">frontend/src/app/</code></p></li></ul><p>La ejecución de las pruebas corresponde al período <strong>16/09/2026 – 17/09/2026</strong>.</p><p>El objetivo es verificar el correcto funcionamiento de los principales módulos, la autenticación, la gestión de turnos, la persistencia de datos y los dashboards según el rol del usuario.</p><hr><h1>Requerimientos Funcionales</h1><p>Los requerimientos considerados durante las pruebas fueron:</p>
ID | Requerimiento
-- | --
RF01 | Registro de un nuevo cliente con datos válidos.
RF06 | Un barbero visualiza únicamente sus propios turnos.
RF13 | Filtrado de turnos por estado y búsqueda.
RF17 | Cálculo del ranking de servicios más solicitados.
RF18 | Inclusión de los ingresos del mes en el Dashboard de Admin.
RF22 | Aislamiento de datos por barbero a nivel de queryset y restricción del dashboard según el rol.
RF23 | Acceso a la ruta raíz de la aplicación.

<h3>Resumen</h3><p><strong>31 casos ejecutados</strong></p><ul><li><p><strong>28 aprobados</strong></p></li><li><p><strong>3 fallidos</strong></p></li><li><p><strong>0 bloqueados</strong></p></li></ul></body></html>