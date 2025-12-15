# Casos de uso principales

A continuación, se describen los casos de uso principales del sistema **EcoAventura**, enfocados en los usuarios finales y administradores de la plataforma.

## Usuario
- Registrarse en la plataforma
- Iniciar sesión
- Visualizar rutas ecoturísticas
- Consultar información de municipios
- Ver mapa interactivo con puntos de interés
- Enviar comentarios o sugerencias

## Administrador
- Iniciar sesión como administrador
- Gestionar rutas ecoturísticas (crear, editar, eliminar)
- Gestionar información de municipios
- Administrar usuarios
- Moderar comentarios

---

# Flujo del sistema

El flujo general del sistema se describe de la siguiente manera:

1. El usuario accede a la aplicación web desde el navegador.
2. El frontend en **React** carga la interfaz de usuario.
3. El usuario puede navegar libremente por las rutas ecoturísticas y la información turística.
4. Para funcionalidades avanzadas, el usuario se registra o inicia sesión.
5. El frontend envía solicitudes HTTP a la **API REST en Laravel**.
6. El backend procesa la solicitud, accede a la base de datos y devuelve una respuesta en formato JSON.
7. El frontend actualiza la interfaz de manera dinámica sin recargar la página.
8. El administrador accede a funcionalidades de gestión mediante autenticación y permisos.

---

# Demostración (capturas de pantalla opcional)

La demostración del sistema se realiza en **entorno local (localhost)**.

Se pueden incluir capturas de pantalla que evidencien:
- Pantalla de inicio de la aplicación
- Registro e inicio de sesión de usuarios
- Listado de rutas ecoturísticas
- Vista de detalle de un municipio
- Panel de administración
- Envío de comentarios

> Nota: Las capturas de pantalla son opcionales y se utilizan como evidencia del funcionamiento del sistema.
