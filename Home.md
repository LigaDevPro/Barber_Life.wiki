# 💈 Barber Life - Sistema Integral para Barberías y Peluquerías

Bienvenido a la documentación oficial de **Barber Life**, una plataforma web diseñada para optimizar la gestión operativa y administrativa de barberías y peluquerías mediante la digitalización de turnos, agendas, servicios y pagos.

El sistema busca reemplazar los procesos manuales tradicionales, brindando una solución moderna, escalable y accesible tanto para clientes como para propietarios y profesionales del sector.

---

## 🎯 Objetivo del Proyecto

Desarrollar una plataforma web que permita:

- Gestionar reservas de turnos de forma online.
- Administrar agendas de barberos y peluqueros.
- Gestionar servicios y precios.
- Procesar pagos digitales mediante Mercado Pago.
- Generar estadísticas e información relevante para la toma de decisiones.
- Mejorar la experiencia de clientes y administradores.

---

## 🏗️ Arquitectura Tecnológica

El proyecto implementa una arquitectura (Monolito) basada en tecnologías modernas.

### Frontend

- Angular
- TypeScript
- HTML5
- Tailwind v4

### Backend

- Django
- Python

### Base de Datos

- PostgreSQL

### Infraestructura

- Docker

### Integraciones Externas

- Mercado Pago API

---

## 📚 Documentación del Proyecto

La documentación se encuentra organizada en las siguientes secciones:

### 📖 Análisis del Negocio

- Problemática identificada
- Contexto del sector
- Objetivos y alcance

### 📋 Requerimientos

- Requerimientos funcionales
- Requerimientos no funcionales
- Historias de usuario

### 🎨 Diseño UX/UI

- Wireframes
- Mockups
- Guía de estilos

### 🏗️ Gestión de proyecto y Ingeniería de Software

- Modelo Entidad-Relación (DER)
- Diagrama de Gantt
- Documentación Riesgos y Mantenimiento

### 📅 Gestión del Proyecto

- Product Backlog
- Sprint Backlog
- Registro de reuniones
- Definition of Done

---

# ✅ Definition of Done — Barber Life

La siguiente lista define cuándo una historia de usuario o funcionalidad puede considerarse **"terminada"** en el proyecto Barber Life:


## 📌 Criterios generales

- [x] El código implementa correctamente lo descrito en la historia de usuario.
- [ ] Se cumplen todos los criterios de aceptación.
- [x] El código fue revisado por al menos un integrante del equipo (code review).
- [x] La funcionalidad fue probada (pruebas unitarias o manuales).
- [x] Está integrada a la rama principal del proyecto (`main`).
- [ ] No se generan errores en consola ni fallos visibles al usarla.
- [x] Se actualizó la documentación, si corresponde.
- [ ] La interfaz es comprensible y funcional para el usuario final.
- [ ] La issue en GitHub fue cerrada correctamente y con comentarios claros.

---

# Sistema de branching

Nuestro proyecto utiliza un sistema de ramas basado en Git para organizar el desarrollo de manera eficiente y colaborativa. A continuación, se describen las ramas principales y las ramas individuales de los integrantes del equipo.

Ramas Principales

> main

* Rama principal del proyecto.
* Contiene el código en producción, es decir, la versión estable y funcional que está disponible para el usuario.
* Solo se actualiza mediante merges desde la rama develop cuando una versión está lista para ser lanzada.
* No se permite hacer commits directos en esta rama.

> release
* Rama intermedia entre `develop` y `main`.  
* Se crea cuando se decide preparar una nueva versión del proyecto.  
* Aquí se realizan pruebas finales, ajustes menores y preparación de documentación antes de pasar a producción.  
* Una vez validada, se hace *merge* a `main` y se genera un **tag de versión** (ejemplo: `v1.0.0`).  
* También puede recibir *fixes* críticos detectados durante la fase de pruebas antes de liberar la versión.  

> develop

* Rama de integración para el desarrollo activo.
* Aquí se combinan todas las funcionalidades nuevas y correcciones antes de pasar a producción.
* Los integrantes del equipo realizan merges desde sus ramas individuales a develop después de revisiones.

# Ramas Individuales

Cada integrante del equipo tiene una rama propia para trabajar en sus tareas asignadas. Estas ramas se crean a partir de develop y se nombran con el nombre del integrante. Una vez completada una funcionalidad, se realiza un pull request hacia develop.

---


## 👥 Equipo de Desarrollo - LigaDevPro

| Integrante | Rol |
|------------|-----|
| Ignacio Cantoni | Scrum Master |
| Agustín Ceballos | Backend |
| Pablo Peralta | Frontend & UX |
| Rodrigo Rojas | Backend |
| Miguel Scaccia | Product Owner |
| Fabricio Agustín Gibaut | QA & DevOps |

---

## 📈 Estado del Proyecto

- ✅ Análisis del problema
- ✅ Relevamiento de requerimientos
- ✅ Diseño de arquitectura
- ✅ Modelado de base de datos
- 🔄 Desarrollo de funcionalidades
- 🔄 Testing e integración
- ⏳ Despliegue final

---

## 📌 Navegación

Utilice el menú lateral de la Wiki para acceder a cada una de las secciones de documentación del proyecto.

### 🔗 Accesos rápidos

- [Wiki del Proyecto](https://github.com/LigaDevPro/Barber_Life/wiki)
- [Repositorio Principal](https://github.com/LigaDevPro/Barber_Life)
- [Issues](https://github.com/LigaDevPro/Barber_Life/issues?q=is%3Aissue%20state%3Aclosed)
- [Project Board](https://github.com/orgs/LigaDevPro/projects/5)
---

### © LigaDevPro - 2026

Proyecto académico desarrollado para la gestión integral de barberías y peluquerías mediante tecnologías web modernas.