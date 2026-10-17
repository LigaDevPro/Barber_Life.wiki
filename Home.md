<html>
<body>
<!--StartFragment--><html><head></head><body><h1>💈 Barber Life - Sistema Integral para Barberías y Peluquerías</h1>
<p>Bienvenido a la documentación oficial de <strong>Barber Life</strong>, una plataforma web diseñada para optimizar la gestión operativa y administrativa de barberías y peluquerías mediante la digitalización de turnos, agendas, servicios y pagos.</p>
<p>El sistema busca reemplazar los procesos manuales tradicionales, brindando una solución moderna, escalable y accesible tanto para clientes como para propietarios y profesionales del sector.</p>
<hr>
<h2>🎯 Objetivo del Proyecto</h2>
<p>Desarrollar una plataforma web que permita:</p>
<ul>
<li>Gestionar reservas y cancelaciones de turnos de forma online.</li>
<li>Administrar agendas, horarios y servicios de barberos y peluqueros.</li>
<li>Gestionar servicios y precios.</li>
<li>Procesar pagos digitales mediante Mercado Pago.</li>
<li>Filtrar turnos y exportarlos a CSV.</li>
<li>Notificar a los usuarios en tiempo real y por correo electrónico.</li>
<li>Permitir el ingreso con correo y contraseña o con una cuenta de Google.</li>
<li>Generar estadísticas e información relevante para la toma de decisiones.</li>
<li>Mejorar la experiencia de clientes y administradores.</li>
</ul>
<hr>
<h2>🏗️ Arquitectura Tecnológica</h2>
<p>El proyecto implementa una arquitectura (Monolito) basada en tecnologías modernas.</p>
<h3>Frontend</h3>
<ul>
<li>Angular 21 (standalone components y signals)</li>
<li>TypeScript</li>
<li>HTML5</li>
<li>Tailwind v4</li>
</ul>
<h3>Backend</h3>
<ul>
<li>Django 6 y Django REST Framework</li>
<li>Python</li>
<li>Autenticación JWT (SimpleJWT) y Google Identity Services</li>
<li>Django Channels y Daphne (ASGI) para notificaciones en tiempo real por WebSocket</li>
<li>Envío de correos por SMTP</li>
</ul>
<h3>Base de Datos</h3>
<ul>
<li>PostgreSQL (datos relacionales: usuarios, turnos, pagos)</li>
<li>MongoDB (notificaciones y log de auditoría)</li>
</ul>
<h3>Infraestructura</h3>
<ul>
<li>Docker y Docker Compose</li>
</ul>
<h3>Integraciones Externas</h3>
<ul>
<li>Mercado Pago API (Checkout Pro)</li>
<li>Google Identity Services (inicio de sesión con Google)</li>
<li>Servidor SMTP (correos electrónicos)</li>
</ul>
<hr>
<h2>📚 Documentación del Proyecto</h2>
<p>La documentación se encuentra organizada en las siguientes secciones:</p>
<h3>📖 Análisis del Negocio</h3>
<ul>
<li>Problemática identificada</li>
<li>Contexto del sector</li>
<li>Objetivos y alcance</li>
</ul>
<h3>📋 Requerimientos</h3>
<ul>
<li>Requerimientos funcionales</li>
<li>Requerimientos no funcionales</li>
<li>Historias de usuario (US01 a US21)</li>
<li>Especificación IEEE 830</li>
<li>Matriz de trazabilidad</li>
</ul>
<h3>🎨 Diseño UX/UI</h3>
<ul>
<li>Wireframes</li>
<li>Mockups</li>
<li>Guía de estilos</li>
</ul>
<h3>🏗️ Gestión de proyecto y Ingeniería de Software</h3>
<ul>
<li>Modelo Entidad-Relación (DER)</li>
<li>Diagrama de Gantt</li>
<li>Documentación Riesgos y Mantenimiento</li>
<li>Plan de Gestión de la Configuración (PGC) y Changelog</li>
</ul>
<h3>📅 Gestión del Proyecto</h3>
<ul>
<li>Product Backlog</li>
<li>Sprint Backlog</li>
<li>Registro de reuniones</li>
<li>Informe de avances</li>
<li>Manual de usuario</li>
</ul>
<hr>
<h1>✅ Definition of Done — Barber Life</h1>
<p>La siguiente lista define cuándo una historia de usuario o funcionalidad puede considerarse <strong>"terminada"</strong> en el proyecto Barber Life:</p>
<h2>📌 Criterios generales</h2>
<ul>
<li>[x] El código implementa correctamente lo descrito en la historia de usuario.</li>
<li>[x] Se cumplen todos los criterios de aceptación.</li>
<li>[x] El código fue revisado por al menos un integrante del equipo (code review).</li>
<li>[x] La funcionalidad fue probada (pruebas unitarias o manuales).</li>
<li>[x] Está integrada a la rama principal del proyecto (<code>main</code>).</li>
<li>[x] No se generan errores en consola ni fallos visibles al usarla.</li>
<li>[x] Se actualizó la documentación, si corresponde.</li>
<li>[x] La interfaz es comprensible y funcional para el usuario final.</li>
<li>[x] La issue en GitHub fue cerrada correctamente y con comentarios claros.</li>
</ul>
<hr>
<h1>Sistema de branching</h1>
<p>El proyecto usa un sistema de ramas basado en Git para organizar el desarrollo de forma colaborativa:</p>
<pre><code>main ← develop ← rama-de-cada-integrante
</code></pre>
<blockquote>
<p>main</p>
</blockquote>
<ul>
<li>Rama principal del proyecto: contiene la versión estable, que representa las líneas base (<code>v0.1.0</code>, <code>v0.2.0</code>, <code>v0.3.0</code>).</li>
<li>Solo se actualiza mediante merges desde <code>develop</code> al cerrar un sprint o un hito, y cada línea base se marca con un <strong>tag de versión</strong>.</li>
<li>No se permite hacer commits directos en esta rama.</li>
</ul>
<blockquote>
<p>develop</p>
</blockquote>
<ul>
<li>Rama de integración para el desarrollo activo.</li>
<li>Se combinan todas las funcionalidades nuevas y correcciones, siempre mediante Pull Request y después de una revisión.</li>
</ul>
<blockquote>
<p>Ramas individuales</p>
</blockquote>
<ul>
<li>Cada integrante trabaja en su propia rama, creada a partir de <code>develop</code> y nombrada con su nombre y apellido (<code>ignacio-cantoni</code>, <code>pablo-peralta</code>).</li>
<li>Al completar una funcionalidad se abre un Pull Request hacia <code>develop</code>, separado en uno de backend (<code>[backend]: ...</code>) y otro de frontend (<code>[frontend]: ...</code>).</li>
</ul>
<p>Más detalle en el Plan de Gestión de la Configuración (<code>docs/PGC.md</code>).</p>
<hr>
<h2>👥 Equipo de Desarrollo - LigaDevPro</h2>

Integrante | Rol
-- | --
Ignacio Cantoni | Scrum Master
Agustín Ceballos | Backend
Pablo Peralta | Frontend & UX
Rodrigo Rojas | Backend
Miguel Scaccia | Product Owner
Fabricio Agustín Gibaut | QA & DevOps (hasta el Sprint 3)


<hr>
<h2>📈 Estado del Proyecto</h2>
<ul>
<li>✅ Análisis del problema</li>
<li>✅ Relevamiento de requerimientos</li>
<li>✅ Diseño de arquitectura</li>
<li>✅ Modelado de base de datos</li>
<li>✅ Desarrollo de funcionalidades</li>
<li>✅ Testing e integración</li>
<li>✅ Documentación final</li>
</ul>
<p><strong>Versión actual:</strong> <code>v0.3.0</code> (cierre del Sprint 4). El detalle de cada versión está en el <a href="https://github.com/LigaDevPro/Barber_Life/blob/main/CHANGELOG.md">CHANGELOG</a>.</p>
<hr>
<h2>📌 Navegación</h2>
<p>Utilice el menú lateral de la Wiki para acceder a cada una de las secciones de documentación del proyecto.</p>
<h3>🔗 Accesos rápidos</h3>
<ul>
<li><a href="https://github.com/LigaDevPro/Barber_Life/wiki">Wiki del Proyecto</a></li>
<li><a href="https://github.com/LigaDevPro/Barber_Life">Repositorio Principal</a></li>
<li><a href="https://github.com/LigaDevPro/Barber_Life/issues?q=is%3Aissue">Issues</a></li>
<li><a href="https://github.com/orgs/LigaDevPro/projects/5">Project Board</a></li>
</ul>
<hr>
<h3>© LigaDevPro - 2026</h3>
<p>Proyecto académico desarrollado para la gestión integral de barberías y peluquerías mediante tecnologías web modernas.</p></body></html><!-- web modernas.