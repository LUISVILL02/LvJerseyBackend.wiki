Opté por implementar una arquitectura monolítica modular por lo beneficios que ofrece, permitiendo tener escalabilidad a medida que el sistema crece y la posibilidad de poder migrar a microservicios cuando sea necesario. Proporciona tambien mantenibilidad al separar responsabilidades en módulos claramente definidos.

![Diagrama de arquitectura LVJersey drawio - finally 1](https://github.com/user-attachments/assets/8fee9b72-c3e5-4987-83b0-ff9ddbaa793f)

**Descripción:**
- **Cliente Web:** Consume los endpoints del backend a través de HTTP/HTTPS.
- **Servidor Backend:** Contiene la lógica de negocio, validación y enrutamiento.
- **Base de Datos:** Maneja la persistencia y relaciones de la información.
- **Servicios externos:** Procesadores de pago, APIs de terceros y almacenamiento de imágenes.
- **Autenticación:** Sistema basado en JWT para sesiones seguras y tambien la posibilida de usar OAuth2.0 para autenticarse con servicios externos.
