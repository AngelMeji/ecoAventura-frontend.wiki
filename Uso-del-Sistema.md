#  Casos de Uso y Flujo del Sistema - EcoAventura

Este documento detalla los casos de uso principales para los distintos roles de usuario y describe el flujo de funcionamiento técnico de la plataforma **EcoAventura**.

---

##  Casos de Uso Principales

###  Usuario (Visitante / Autenticado)
- **Registrarse en la plataforma:** Crear una cuenta para acceder a funciones personalizadas.
- **Iniciar sesión:** Acceder al perfil personal y gestionar datos.
- **Visualizar destinos ecoturísticos:** Explorar la lista de lugares disponibles con fotos y descripciones.
- **Consultar información de municipios:** Ver datos específicos de los 14 municipios de Risaralda.
- **Mapa Interactivo:** Visualizar geográficamente los puntos de interés y rutas.
- **Interacción Social:** Enviar comentarios, calificar lugares y gestionar favoritos.

###  Administrador / Socio
- **Gestión de Destinos:** Crear, editar y eliminar rutas o lugares ecoturísticos.
- **Gestión de Municipios:** Actualizar la información turística de cada localidad.
- **Administración de Usuarios:** Controlar el acceso y roles de los usuarios registrados.
- **Moderación:** Revisar y moderar los comentarios y calificaciones de la comunidad.
- **Panel de Control:** Visualizar métricas y estadísticas del sistema.

---

##  Flujo del Sistema

El funcionamiento técnico de la plataforma sigue este ciclo de interacción:

1. **Acceso:** El usuario ingresa a la aplicación web (React) desde su navegador.
2. **Carga Iniciada:** El frontend carga la interfaz y los componentes base de manera asíncrona.
3. **Navegación Pública:** El usuario explora lugares y municipios de forma libre.
4. **Interacción Protegida:** Para reservar, comentar o marcar favoritos, el sistema solicita autenticación.
5. **Comunicación API:** El frontend envía solicitudes HTTP (vía Axios) a la API REST en Laravel.
6. **Procesamiento:** El backend procesa la lógica, consulta la base de datos y devuelve una respuesta estructurada en **JSON**.
7. **Actualización Dinámica:** El frontend recibe la respuesta y actualiza la UI instantáneamente sin recargar la página (SPA).

---

##  Demostración y Evidencia (Entorno Local)

El sistema opera actualmente en entorno de desarrollo (`localhost`). Para evidencias del funcionamiento, se consideran las siguientes vistas críticas:

- **Home Page:** Interfaz de bienvenida con buscador y destacados.
- **Auth:** Formularios de Registro e Inicio de sesión.
- **Catálogo:** Listado dinámico de destinos con filtros por categoría.
- **Detalle de Lugar:** Vista completa con galería de imágenes, mapa y sección de reseñas.
- **Dashboard Admin:** Panel privado para la gestión de recursos y usuarios.

> *Nota: Las capturas de pantalla pueden adjuntarse en la carpeta `/docs/screenshots` para mayor soporte visual.*

---
*Documentación de flujo y casos de uso - EcoAventura 2026*
