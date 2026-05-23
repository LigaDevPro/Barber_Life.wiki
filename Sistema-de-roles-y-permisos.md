# 🔐 Sistema de Roles y Permisos (Seguridad y Accesos)

El sistema implementa un control de acceso basado en roles (**RBAC - Role-Based Access Control**) tanto en el Backend como en el Frontend. Esto garantiza que cada tipo de usuario interactúe únicamente con los recursos y datos que le corresponden por su función en el negocio.

---

## 👥 Definición de Roles

El sistema se estructura en base a tres roles principales con responsabilidades y alcances claramente delimitados:

*   **Cliente:** Usuario final del sistema. Su objetivo principal es consultar la oferta de la barbería, verificar la disponibilidad de los profesionales, reservar sus turnos y gestionar sus propios pagos digitales.
*   **Barbero:** Profesional prestador del servicio. Su acceso está limitado a la gestión de su propia agenda laboral, visualización de sus turnos asignados y edición de la información pública de su perfil profesional.
*   **Administrador:** Dueño o encargado del negocio (perfil gerencial). Cuenta con acceso total al sistema para dar de alta personal, modificar precios, configurar horarios generales y auditar las métricas financieras del local.

---

## 📊 Matriz de Control de Acceso

La siguiente tabla define qué acciones tiene permitidas cada rol sobre las entidades y módulos principales del sistema:

| Módulo / Recurso | Cliente | Barbero | Administrador |
| :--- | :---: | :---: | :---: |
| **Catálogo de Servicios** | 👁️ Solo Ver | 👁️ Solo Ver | 📝 Crear / Editar / Borrar |
| **Perfiles de Barberos** | 👁️ Solo Ver | 📝 Editar Propio | 📝 Crear / Editar / Borrar |
| **Reserva de Turnos** | 📝 Crear / Cancelar Propios | ❌ Denegado | 📝 Control Total (Asignar/Mover) |
| **Agenda de Disponibilidad** | 👁️ Ver Franjas Libres | 📝 Configurar Propia | 📝 Control Total |
| **Historial de Pagos** | 👁️ Ver Propios | ❌ Denegado | 👁️ Acceso e Historial Total |
| **Panel de Analytics y KPIs** | ❌ Denegado | ❌ Denegado | 👁️ Acceso Total |

---

## 🚫 Restricciones Críticas de Negocio

Para asegurar la integridad de la base de datos y evitar fallas operativas o fraudes, se aplican las siguientes restricciones duras a nivel de lógica:

*   **Aislamiento de Clientes:** Ningún cliente puede listar turnos, ver notas internas de perfiles o acceder al historial de pagos de otro usuario bajo ninguna circunstancia.
*   **Restricción Financiera para Barberos:** Los barberos no tienen acceso a las métricas de recaudación total, facturación acumulada del local ni métodos de pago de la empresa. Su interfaz solo muestra volumen de trabajo (cantidad de turnos).
*   **Políticas de Cancelación Extensibles:** Los clientes pueden cancelar sus reservas de manera autónoma solo si se encuentran dentro del límite de tiempo permitido por la administración (ej. hasta 2 horas antes del turno). Fuera de ese rango, la acción queda bloqueada y requiere intervención del administrador.

---

## 🛡️ Implementación de Seguridad y Middleware

La seguridad del sistema se ejecuta en dos capas complementarias para ofrecer una experiencia fluida y blindada:

```text
  [ Petición HTTP ] 
         ↓
+---------------------------------+
|  JWT Middleware (Django)        | -> ¿Token válido y vigente? No → 401 Unauthorized
+---------------------------------+
         ↓ Sí
+---------------------------------+
|  Role Check Middleware (Django) | -> ¿El rol tiene permiso al endpoint? No → 403 Forbidden
+---------------------------------+
         ↓ Sí
   [ Ejecuta Vista / Lógica ]