A cada módulo he decidido aplacarle arquitectura limpia, lo cual ofrece diversos beneficios como la mantenibilidad y la escalabilidad a largo plazo.
Para este proyecto es adecuada debido a sus naturaleza de manejo de usuarios tan fluctuante y esta arquitectura ayuda a estar siempre tolerante cualquier eventualidad.

Estructura de Carpetas

![Lvjersey estructura de carpetas backend drawio](https://github.com/user-attachments/assets/7efed304-8134-45f8-af50-814f6f98fc5f)


**Descripción:**
- **Domain:** Core de la aplicación y toda la lógica de negocio.
- **Domain/Entities:** Todas las entidades que se mapean de la base de datos y sus relaciones.
- **Domain/use cases:** definición dela lógica de negocio que permite el funcionamiento del sistema.
- **Domain/interfaces:** Interfaces para comunicar la lógica de negocio con los demás componentes que lo requieran.
- **Infraestructure:** Encapsula comunicaciones a servicios externos como la base de datos y los controladores que expone el módulo.
- **Infraestructure/Repositories:** Contiene todos las interfaces de las entidades que permiten hacer consultas con EF a la base de datos.
- **Infraestructure/controllers:** Envuelve todos los endpoint necesarios de la API del módulo.
- **Applicatión:**