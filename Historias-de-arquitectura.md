Historias de Arquitectura - EcoAventura

Este documento registra las decisiones técnicas y la evolución de la arquitectura del proyecto **EcoAventura**, garantizando un sistema escalable, mantenible y robusto.

---

##  Definición de Arquitectura
El sistema sigue una arquitectura de **Separación Cliente-Servidor** (Decoupled Architecture), lo que permite independencia entre el desarrollo del frontend y el backend.

### Decisiones Clave:
1. **API RESTful:** Implementación de una interfaz de comunicación basada en JSON utilizando **Laravel 11**.
2. **Frontend React:** Cliente ligero y dinámico desarrollado con **React + Vite**, optimizado para una experiencia de usuario rápida.
3. **Repositorios Independientes:** Separación total del código de frontend (`ecoAventura-frontend`) y backend (`ecoAventura-backend`).
4. **Estructura Modular:** Organización de carpetas basada en responsabilidades (Services, Models, Controllers/Views en frontend; Controllers, Models, Middleware en backend).
5. **Autenticación Centralizada:** Uso de **Laravel Sanctum** para la gestión de sesiones mediante Bearer Tokens.

---

##  Backlog de Tareas Arquitectónicas

### Fase 1: Cimentación (Completado ✅)
- [x] Configuración inicial de Laravel y React.
- [x] Diseño de la base de datos y migraciones iniciales.
- [x] Implementación de variables de entorno (`.env`) para seguridad.
- [x] Configuración de CORS para permitir la comunicación entre puertos locales.

### Fase 2: Seguridad y Roles (Completado ✅)
- [x] Sistema de autenticación (Login/Registro).
- [x] Implementación de Middlewares para protección de rutas.
- [x] Diferenciación de roles: **Administrador, Usuario y Socio (Partner)**.
- [x] Validación de datos mediante Form Requests en el backend.

### Fase 3: Funcionalidades Core (Completado ✅)
- [x] CRUD de lugares turísticos (Places).
- [x] Integración de Chatbot con IA.
- [x] Sistema de reseñas y calificaciones.
- [x] Gestión de favoritos.

### Fase 4: Escalabilidad (En progreso 🚀)
- [x] Preparación estructural para futura migración a microservicios.
- [ ] Implementación de caché para optimizar la carga de lugares populares.
- [ ] Integración de WebSockets para notificaciones instantáneas.

---

##  Historias de Usuario Implementadas

- **Registro y Acceso:** Como usuario, quiero registrarme e iniciar sesión para acceder a las funcionalidades personalizadas.
- **Descubrimiento:** Como usuario, quiero visualizar rutas y destinos ecoturísticos en los 14 municipios de Risaralda.
- **Interacción:** Como usuario, quiero enviar comentarios y calificar mis experiencias en los destinos.
- **Gestión Operativa:** Como socio, quiero registrar y actualizar la información de mis destinos turísticos.
- **Control Administrativo:** Como administrador, quiero gestionar usuarios y moderar contenidos para mantener la integridad de la plataforma.

---

##  Impacto de Decisiones Arquitectónicas

###  Seguridad
- **Middleware:** Protección de endpoints sensibles contra acceso no autorizado.
- **Sanitización:** Validación estricta de entradas para prevenir ataques SQL Injection o XSS.
- **Tokens:** Tiempo de vida de sesión controlado mediante tokens seguros.

###  Rendimiento
- **Peticiones Asíncronas:** El uso de **Axios** permite que la interfaz no se bloquee mientras se cargan los datos.
- **Lazy Loading:** Los componentes de React se cargan de manera eficiente.
- **JSON nativo:** Comunicación optimizada eliminando el overhead de renderizado en el servidor.

###  Disponibilidad
- **Arquitectura Monolítica Modular:** Facilita el despliegue inicial en servidores compartidos o VPS.
- **Git Flow:** Control de versiones estricto para evitar despliegues con errores.
- **Documentación Técnica:** El uso de archivos `.md` asegura que el conocimiento sea transferible entre desarrolladores.

---
*Documentación técnica del backlog de arquitectura - Proyecto EcoAventura.*


