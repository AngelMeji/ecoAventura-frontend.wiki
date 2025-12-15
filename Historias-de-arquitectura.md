# Backlog de arquitectura

El backlog de arquitectura del proyecto **EcoAventura** define las decisiones técnicas y tareas arquitectónicas implementadas para garantizar un sistema escalable, mantenible y seguro.

- Definición de arquitectura monolítica con separación cliente-servidor
- Implementación de API REST en Laravel
- Separación de frontend (React) y backend (Laravel) en repositorios independientes
- Configuración de autenticación y autorización de usuarios
- Diseño de estructura de carpetas basada en buenas prácticas
- Gestión de configuración mediante variables de entorno (.env)
- Control de versiones con Git y documentación en la Wiki de GitHub
- Preparación del sistema para una futura migración a microservicios

---

# Historias implementadas

A continuación, se listan algunas de las historias de usuario implementadas en el proyecto:

- Como **usuario**, quiero registrarme en la plataforma para acceder a las funcionalidades del sistema.
- Como **usuario**, quiero iniciar sesión para gestionar mi información personal.
- Como **usuario**, quiero visualizar rutas ecoturísticas para planear mis actividades.
- Como **usuario**, quiero consultar información de municipios turísticos.
- Como **usuario**, quiero enviar comentarios para compartir mi experiencia.
- Como **administrador**, quiero gestionar rutas ecoturísticas desde el sistema.
- Como **administrador**, quiero administrar usuarios para mantener el control de la plataforma.

---

# Impacto en la seguridad / rendimiento / disponibilidad

## Seguridad
- Implementación de autenticación de usuarios mediante Laravel
- Protección de endpoints con middleware de autenticación
- Validación de datos de entrada para prevenir errores y ataques comunes
- Uso de variables de entorno para proteger credenciales sensibles

## Rendimiento
- Consumo de la API mediante peticiones asíncronas desde el frontend en React
- Separación de responsabilidades entre cliente y servidor
- Optimización del manejo de consultas y respuestas en formato JSON

## Disponibilidad
- Arquitectura monolítica que facilita el despliegue y mantenimiento
- Control de errores y manejo de excepciones en el backend
- Preparación para escalar el sistema en futuras versiones

