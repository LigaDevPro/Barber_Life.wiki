## 🛠️ Flujo de Pago y Arquitectura
El sistema implementa un modelo de **Checkout Pro** de Mercado Pago, delegando la captura de datos sensibles y garantizando la seguridad del proceso.

```text
+------------+               +------------+               +--------------+
|  Frontend  |               |  Backend   |               | Mercado Pago |
|  (Angular) |               |  (Django)  |               |    (API)     |
+------------+               +------------+               +--------------+
      |                            |                             |
      | 1. Solicitar Turno         |                             |
      |--------------------------->|                             |
      |                            | 2. Crear Preferencia        |
      |                            |---------------------------->|
      |                            | 3. Retorna Init_Point       |
      |                            |<----------------------------|
      | 4. Redirección / Checkout  |                             |
      |<---------------------------|                             |
      |                            |                             |
      | 5. Paga en la plataforma   |                             |
      |--------------------------------------------------------->|
      |                            |                             |
      |                            | 6. Notificación IPN/Webhook |
      |                            |<----------------------------|
      |                            | 7. Valida y Cambia Estado   |
      |                            |--+                          |
      |                            |  |                          |
      |                            |<-+                          |
      |                            |                             |