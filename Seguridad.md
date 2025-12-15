# Contratos entre servicios
# Medidas implementadas

# Historias de arquitectura de seguridad

Las historias de arquitectura de seguridad describen las decisiones técnicas y funcionalidades implementadas para proteger la información del sistema y garantizar un acceso controlado a la plataforma **EcoAventura**.

- Como **arquitecto del sistema**, quiero implementar un mecanismo de **autenticación de usuarios**, para asegurar que solo usuarios autorizados puedan acceder a las funcionalidades del sistema.

- Como **arquitecto del sistema**, quiero proteger los **endpoints de la API** mediante middleware de autenticación, para evitar accesos no autorizados a los recursos.

- Como **arquitecto del sistema**, quiero validar los **datos de entrada** en el backend, para prevenir errores y vulnerabilidades comunes como inyección de datos.

- Como **arquitecto del sistema**, quiero gestionar las **credenciales y configuraciones sensibles** mediante variables de entorno, para evitar la exposición de información confidencial en el código fuente.

- Como **arquitecto del sistema**, quiero manejar correctamente los **errores y excepciones**, para evitar la exposición de información sensible al usuario final.

- Como **arquitecto del sistema**, quiero separar las responsabilidades entre **frontend y backend**, para reducir riesgos de seguridad y mejorar el control de acceso a la información.

- Como **arquitecto del sistema**, quiero implementar control de **roles y permisos** (usuario / administrador), para limitar las acciones según el tipo de usuario.

Estas historias permiten establecer una base de seguridad sólida durante la fase de desarrollo y facilitan la implementación de mejoras futuras en entornos de producción.
