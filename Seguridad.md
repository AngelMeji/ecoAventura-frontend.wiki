#  Seguridad del Sistema - EcoAventura

Este documento detalla las medidas de seguridad, contratos entre servicios e historias de arquitectura implementadas para proteger la plataforma **EcoAventura**.

---

##  Historias de Arquitectura de Seguridad

Las historias de arquitectura de seguridad describen las decisiones técnicas y funcionalidades implementadas para proteger la información del sistema y garantizar un acceso controlado.

- **Autenticación:** Como arquitecto del sistema, quiero implementar un mecanismo de autenticación de usuarios para asegurar que solo usuarios autorizados puedan acceder a las funcionalidades del sistema.
- **Protección de API:** Como arquitecto del sistema, quiero proteger los endpoints de la API mediante middleware de autenticación para evitar accesos no autorizados a los recursos.
- **Validación de Datos:** Como arquitecto del sistema, quiero validar los datos de entrada en el backend para prevenir errores y vulnerabilidades comunes como inyección de datos.
- **Variables de Entorno:** Como arquitecto del sistema, quiero gestionar las credenciales y configuraciones sensibles mediante variables de entorno para evitar la exposición de información confidencial en el código fuente.
- **Manejo de Errores:** Como arquitecto del sistema, quiero manejar correctamente los errores y excepciones para evitar la exposición de información sensible al usuario final.
- **Separación de Responsabilidades:** Como arquitecto del sistema, quiero separar las responsabilidades entre frontend y backend para reducir riesgos de seguridad y mejorar el control de acceso a la información.
- **Roles y Permisos:** Como arquitecto del sistema, quiero implementar control de roles y permisos (usuario / administrador / socio) para limitar las acciones según el tipo de usuario.

---

##  Contratos entre Servicios
Para garantizar la integridad de la comunicación entre el Frontend (React) y el Backend (Laravel), se han definido los siguientes contratos:

1. **Protocolo de Comunicación:** Uso estricto de HTTPS (en producción) y JSON para el intercambio de datos.
2. **Esquema de Autenticación:** Intercambio de tokens vía Bearer Tokens (Laravel Sanctum). El frontend almacena de forma segura el token y lo adjunta en los headers de cada petición protegida.
3. **Consistencia de Datos:** El backend garantiza que las respuestas siempre incluyan un código de estado HTTP adecuado (200, 201, 401, 403, 422, etc.) y una estructura de mensaje predecible.

---

##  Medidas Implementadas

### En el Frontend (React)
- **Rutas Protegidas:** Implementación de componentes de nivel superior que verifican el estado del token antes de renderizar vistas privadas.
- **Sanitización de Salida:** Los datos provenientes de la API son procesados de forma segura para evitar ataques XSS.
- **Manejo Seguro de Sesión:** Limpieza automática del local storage al expirar la sesión (error 401) o al cerrar sesión.

### En el Backend (Laravel)
- **Laravel Sanctum:** Gestión de sesiones ligera y segura basada en tokens.
- **Validación mediante Form Requests:** Cada entrada de usuario es filtrada y validada según reglas estrictas antes de llegar a la lógica de negocio.
- **Middlewares de Rol:** Verificación de capacidades (can) y roles para restringir el acceso a módulos de administración y gestión de socios.
- **Protección contra CSRF y Inyecciones:** Aprovechamiento de las protecciones nativas funcionales de Laravel mediante Eloquent ORM.

---
*Edición basada en la documentación oficial del proyecto - Dic 15, 2025*
