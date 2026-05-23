# Barber Life - Sistema para Barberías

Bienvenido a la documentación oficial de Barber Life. Este proyecto surge como una solución tecnológica moderna, organizada y escalable para resolver las problemáticas operativas y administrativas que afectan a las barberías tradicionales en su día a día.

El sistema implementa una arquitectura cliente-servidor robusta utilizando Angular, Django, Python, PostgreSQL, Docker y la API de Mercado Pago para automatizar procesos críticos como la reserva de turnos, gestión de agendas y pasarela de pagos online.

---

## Índice de Contenidos Temáticos

Para conocer en detalle los diferentes aspectos abordados durante el diseño, desarrollo e implementación del proyecto, se estructuraron las siguientes secciones en la documentación:

### 1. Problemática y Contexto del Negocio
* Análisis del mercado tradicional y diagnóstico de las fallas operativas comunes.
* Impacto del manejo manual de agendas (WhatsApp, papel) en la pérdida de clientes y rentabilidad.
* Identificación de las demandas de los consumidores modernos en el sector de estética.

### 2. Gestión de Disponibilidad y Lógica de Horarios
* Lógica de backend para absorber la complejidad de agendas individuales y rangos rotativos.
* Diseño conceptual de la asignación de franjas horarias y control estricto de disponibilidad.
* Mecanismos de validación orientados a erradicar la superposición de turnos.

### 3. Estructura de Datos y Modelado (DER)
* Diseño del Diagrama Entidad-Relación y estructuración de la base de datos relacional.
* Definición de entidades clave y cardinalidades: Clientes, Barberos, Turnos, Servicios y Pagos.
* Estrategias de persistencia de datos para asegurar el control histórico y la generación de estadísticas.

### 4. Arquitectura Tecnológica y Backend
* Fundamentos y ventajas del patrón arquitectónico Cliente-Servidor en aplicaciones web.
* Configuración del entorno de desarrollo y lógica de negocio mediante Python y Django.
* Implementación de base de datos en PostgreSQL y contenedorización del ecosistema con Docker.

### 5. Frontend e Integraciones Externas
* Desarrollo de la interfaz de usuario interactiva (SPA) y flujos de navegación utilizando Angular.
* Consumo de servicios de backend y pasarela de automatización de cobros mediante la API de Mercado Pago.
* Optimización de la experiencia de usuario (UX) para clientes y administradores del local.

---

## Integrantes del Proyecto (LigaDevPro)

* Ignacio Cantoni
* Fabricio Agustín Gibaut
* Agustín Ceballos
* Pablo Peralta
* Rodrigo Rojas
* Miguel Scaccia

---
Nota para el lector: Podés usar el menú lateral derecho ("Pages") para navegar de forma rápida por los contenidos de cada sección listada arriba.