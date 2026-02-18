# Documentación de Endpoints (URL específica de la API)

El backend del proyecto **EcoAventura**, desarrollado en **Laravel**, expone una **API REST** que permite la comunicación entre el frontend en **React** y el servidor.  
La API utiliza el formato **JSON** para el intercambio de datos y sigue buenas prácticas REST, incluyendo el uso de métodos HTTP y códigos de estado estándar.

## URL base de la API

http://localhost:8000/api




## Endpoints principales

### Autenticación

| Método | Endpoint | Descripción |
|------|--------|-------------|
| POST | `/login` | Inicio de sesión de usuarios |
| POST | `/register` | Registro de nuevos usuarios |
| POST | `/logout` | Cierre de sesión |

### Usuarios

| Método | Endpoint | Descripción |
|------|--------|-------------|
| GET | `/users` | Listar usuarios |
| GET | `/users/{id}` | Obtener usuario por ID |
| PUT | `/users/{id}` | Actualizar información del usuario |
| DELETE | `/users/{id}` | Eliminar usuario |

### Rutas Ecoturísticas

| Método | Endpoint | Descripción |
|------|--------|-------------|
| GET | `/rutas` | Listar rutas ecoturísticas |
| POST | `/rutas` | Crear una nueva ruta |
| GET | `/rutas/{id}` | Obtener detalle de una ruta |
| PUT | `/rutas/{id}` | Actualizar ruta |
| DELETE | `/rutas/{id}` | Eliminar ruta |

### Comentarios

| Método | Endpoint | Descripción |
|------|--------|-------------|
| GET | `/comentarios` | Listar comentarios |
| POST | `/comentarios` | Registrar un comentario |
| DELETE | `/comentarios/{id}` | Eliminar comentario |

---

# Mensajes asíncronos

El sistema **EcoAventura** maneja **mensajes asíncronos** para mejorar el rendimiento y la experiencia del usuario, evitando bloqueos durante la ejecución de procesos que no requieren respuesta inmediata.

Estos mensajes se gestionan principalmente a través de:

- **Peticiones HTTP asíncronas** desde el frontend en React mediante `fetch` o `axios`.
- **Respuestas JSON** con códigos de estado HTTP adecuados.
- **Manejo de promesas** para el control de éxito o error en las solicitudes.

## Ejemplo de mensaje asíncrono

```js
axios.get('/api/rutas')
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error(error);
  });
