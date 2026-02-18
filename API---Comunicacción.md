# Documentación de Endpoints (URL específica de la API)

El backend del proyecto **EcoAventura**, desarrollado en **Laravel**, expone una **API REST** que permite la comunicación entre el frontend en **React** y el servidor.  
La API utiliza el formato **JSON** para el intercambio de datos y sigue buenas prácticas REST, incluyendo el uso de métodos HTTP y códigos de estado estándar.

## URL base de la API

http://localhost:8000/api




## Endpoints principales

## Autenticación (Público)
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `POST` | `/login` | Inicia sesión y devuelve un `access_token`. |
| `POST` | `/register` | Registra un nuevo usuario en la plataforma. |
| `POST` | `/password/email` | Envía un enlace de recuperación de contraseña. |
| `POST` | `/password/reset` | Actualiza la contraseña usando un token de recuperación. |

---

##  Perfil y Usuario (Protegido)
*Requiere `Authorization: Bearer [token]`*

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/me` | Obtiene la información detallada del usuario autenticado. |
| `POST` | `/me/profile` | Actualiza datos del perfil (nombre, bio) y carga de avatar. |
| `PUT` | `/me/password` | Cambia la contraseña del usuario actual. |
| `POST` | `/logout` | Invalida el token actual y cierra la sesión. |

---

##  Lugares y Destinos
| Método | Endpoint | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/places` | Público | Lista todos los lugares turísticos activos. |
| `GET` | `/places/{id}` | Público | Obtiene los detalles, fotos y reseñas de un lugar. |
| `GET` | `/categories` | Público | Lista las categorías (Ecoturismo, Glamping, etc.). |
| `POST` | `/places` | Protegido | Crea un nuevo lugar (Solo socios/admins). |
| `POST` | `/places/{id}/chat` | Público | Consulta al Chatbot especializado de ese lugar. |

---

##  Interacción y Social (Protegido)
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `POST` | `/places/{id}/reviews` | Publica una reseña y calificación para un lugar. |
| `GET` | `/favorites` | Lista los lugares guardados como favoritos del usuario. |
| `POST` | `/favorites` | Agrega un lugar a favoritos (body: `place_id`). |
| `DELETE` | `/favorites/{id}` | Elimina un lugar de la lista de favoritos. |
| `GET` | `/notifications` | Lista de notificaciones (respuestas a solicitudes, etc.). |

---

##  Administración (Solo Admin)
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/admin/dashboard` | Obtiene métricas y estadísticas del sistema. |
| `GET` | `/admin/users` | Lista y gestión de todos los usuarios registrados. |
| `GET` | `/admin/places/pending` | Lista de lugares que requieren aprobación para ser públicos. |
| `PATCH` | `/admin/partner-requests/{id}/approve` | Aprueba la solicitud de un usuario para ser socio. |
| `GET` | `/admin/reviews` | Monitor de todos los comentarios para moderación. |

---

##  Notas de Implementación
1. **Headers:** Asegúrate de enviar `Accept: application/json` en todas las peticiones.
2. **Imágenes:** El endpoint `/me/profile` acepta `multipart/form-data` para procesar la subida del avatar.
3. **CORS:** La API está configurada para permitir peticiones desde el origen del frontend (usualmente `http://localhost:5173`).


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
