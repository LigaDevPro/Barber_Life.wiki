Entrega de la materia Full Stack II (Interfaz de usuario) del proyecto **Barber Life**, sistema web de gestión de turnos para barberías. Incluye la investigación de usuarios, los wireframes de baja y alta fidelidad, el prototipo navegable, la guía de estilos con su kit de componentes y la evaluación de usabilidad con SUS.

## LINKS DE ENTREGA

FIGMA : [Ui Kit + Wireframes baja/alta fidelidad + User Persona](https://www.figma.com/design/KfqGOpFNqyS4Wwub5045JS/Barber-Life---Figma?node-id=3-22&t=wae4AfUBGRBHboZV-1)

Documento Requisitos funcionales : [Documento RF-RNF](https://drive.google.com/file/d/1f_GJvaezNWH9g8P-ndm7-U1QejEhlia9/view?usp=sharing)

Formulario de test de usabilidad (SUS) : [Formulario](https://docs.google.com/forms/d/e/1FAIpQLScKxScrdX3R3J9qg0MNvqCxJjDTz_ul6DYxJH_sTmU2Fy8wKw/viewform)

Diagrama de Gantt : [Diagrama de Gantt](https://docs.google.com/spreadsheets/d/1-1rpVG_TN0dvAdmzdq3IxBQVsTqJz8x0/edit?usp=sharing&ouid=107615273479965966277&rtpof=true&sd=true)

Planilla de resultados SUS : [Planilla](https://docs.google.com/spreadsheets/d/1BtT-ea0Ve0izuiMXyfOBrilanCkeB1KE04qGNyRBVqE/edit)

Matriz de Trazabilidad extendida: [Matriz Trazabilidad](https://docs.google.com/spreadsheets/d/1nl5xzTtTvCRvyk13FkRRCvyF5CGLA6B-lZ803TmNSPU/edit?usp=sharing)

POSTER Full Stack II : [Poster ABP](https://drive.google.com/file/d/1ey2PlY5eYLZYBnEgkexVU5aFaTHgXqoN/view?usp=sharing)

## CONTENIDO DEL ARCHIVO DE FIGMA

| Página | Qué contiene |
|---|---|
| [Baja fidelidad](https://www.figma.com/design/KfqGOpFNqyS4Wwub5045JS/Barber-Life---Figma?node-id=0-1) | 10 wireframes en mobile (390 px) y 10 en desktop (1440 px) |
| [Alta fidelidad](https://www.figma.com/design/KfqGOpFNqyS4Wwub5045JS/Barber-Life---Figma?node-id=3-21) | 10 pantallas finales en mobile y desktop (con sus variantes), prototipo navegable con 4 flujos |
| [Investigación UX y Guía de estilos](https://www.figma.com/design/KfqGOpFNqyS4Wwub5045JS/Barber-Life---Figma?node-id=3-22) | User Personas, guía de estilos, kit de componentes, contraste, test SUS, informe y mejoras |

## USER PERSONAS

- **Martín Gómez** (27, Córdoba): cliente que reserva turnos.
- **Carlos Ruiz** (34): barbero que administra turnos, servicios y horarios.

## PANTALLAS (10 en baja y 10 en alta fidelidad)

1. Login
2. Registro
3. Cliente · Inicio
4. Cliente · Solicitar turno
5. Cliente · Mis turnos
6. Perfil
7. Barbero · Dashboard
8. Barbero · Gestión de turnos
9. Barbero · Catálogo (Servicios, Horarios y Mi oferta)
10. Notificaciones

**Prototipo navegable:** 4 flujos, dos en mobile y dos en desktop.
- Cliente: login → reservar turno.
- Barbero/Admin: dashboard → gestión.

## GUÍA DE ESTILOS Y KIT DE COMPONENTES

- Paleta basada en los colores de **Discord** (fondo `#313338`, superficies `#2B2D31` y `#1E1F22`, acento `#5865F2`, además de verde, rojo, amarillo y celeste de estado).
- Tipografía **Syne** en alta fidelidad e **Inter** en los wireframes.
- Tokens como variables de Figma (colores, radios y espaciados).
- Kit de componentes: botones, inputs, badges de estado, chips, íconos y tarjetas.

### Contraste (accesibilidad)

La docente observó que el contraste era bajo. Se corrigieron los textos rojo y blurple sobre fondo oscuro.

La tabla completa de ratios está en la lámina **"Guía de estilos · Contraste"** de Figma.

## TEST DE USABILIDAD (SUS)

- **Instrumento:** cuestionario SUS de 10 ítems (escala 1 a 5), con 3 tareas por rol y 2 preguntas abiertas, aplicado con Google Forms.
- **Participantes:** 6 (4 clientes y 2 barberos).
- **Resultado:** puntaje SUS promedio de **74,6** sobre 100, nivel *Bueno* (por encima del 68 de la industria). Tareas completadas: 14 de 16.
- **Informe completo:** lámina "Informe de usabilidad · Barber Life" en Figma.

## MEJORAS IMPLEMENTADAS EN EL PROTOTIPO

Capturas antes/después en la lámina **"Mejoras · Antes y después"** de Figma.

| # | Hallazgo | Mejora aplicada |
|---|---|---|
| 1 | Textos con poco contraste | Rojo y blurple como texto pasan a `#FF7A7C` y `#949CF7` |
| 2 | Cancelar turno poco visible (P4) | Botón Cancelar en rojo y diálogo de confirmación |
| 3 | Sin confirmación al guardar un horario (P6) | Aviso verde "Horario agregado" |
| 4 | Precio no visible al elegir barbero (P3) | Precio y duración en cada tarjeta de barbero |
| 5 | Sin filtro por fecha en Gestión de turnos (P5) | Chips Hoy / Mañana / Esta semana y selector de fecha |