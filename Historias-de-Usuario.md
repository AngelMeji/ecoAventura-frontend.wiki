#  Historias de Usuario - EcoAventura

Este espacio contiene las Historias de Usuario (HU) del proyecto **EcoAventura**, estructuradas bajo el estándar INVEST y adaptadas a la funcionalidad real del sistema.

---

##  Índice de Historias de Usuario

| ID | Historia | Resumen | Categoría |
| :--- | :--- | :--- | :--- |
| [**HU001**](#hu001---registro-e-inicio-de-sesión) | Registro e Inicio de Sesión | Acceso al sistema y perfil de usuario. | Autenticación |
| [**HU002**](#hu002---recuperación-de-contraseña) | Recuperación de Contraseña | Restablecimiento seguro de clave mediante email. | Autenticación |
| [**HU003**](#hu003---exploración-de-destinos-ecoturísticos) | Exploración de Destinos | Listado de sitios con fotos y descripciones. | Navegación |
| [**HU004**](#hu004---filtros-por-categoría) | Filtros por Categoría | Búsqueda eficiente por categorías dinámicas. | Navegación |
| [**HU005**](#hu005---mapa-interactivo-y-geolocalización) | Mapa Interactivo | Visualización geográfica de los destinos. | Navegación |
| [**HU006**](#hu006---guardar-lugares-favoritos) | Guardar Lugares Favoritos | Lista personalizada de destinos de interés. | Interacción |
| [**HU007**](#hu007---calificación-y-comentarios) | Calificación y Comentarios | Sistema de valoración y reseñas comunitarias. | Interacción |
| [**HU008**](#hu008---asistente-virtual-chatbot-ia) | Asistente Virtual (IA) | Chatbot para resolver dudas en tiempo real. | Interacción |
| [**HU009**](#hu009---moderación-de-reseñas) | Moderación de Reseñas | Gestión de comentarios por administradores. | Administración |
| [**HU010**](#hu010---panel-de-moderación-y-gestión) | Panel de Moderación | Herramientas para gestionar usuarios y socios. | Administración |
| [**HU011**](#hu011---gestión-de-lugares-y-optimización-de-imágenes) | Gestión de Lugares | Creación de destinos con optimización de fotos. | Administración |
| [**HU012**](#hu012---estadísticas-de-visitas) | Estadísticas de Visitas | Métricas de popularidad y tendencias. | Administración |
| [**HU013**](#hu013---notificaciones) | Notificaciones | Avisos personalizados sobre estados y solicitudes. | Sistema |
| [**HU014**](#hu014---multiplataforma-web-y-móvil) | Multiplataforma | Acceso sincronizado y diseño adaptativo. | Sistema |
| [**HU015**](#hu015---accesibilidad-e-inclusión) | Accesibilidad e Inclusión | Estándares WCAG para usuarios con discapacidad. | Sistema |

---

##  Categoría: Autenticación y Acceso

### HU001 - Registro e Inicio de Sesión

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Registro e Inicio de Sesión          | Como turista, quiero registrarme e iniciar sesión para acceder a mi perfil y guardar mis sitios favoritos. |
| *Criterios de aceptación*          | - Registro con nombre, correo único y contraseña.<br>- Inicio de sesión seguro con entrega de token JWT/Sanctum.<br>- El usuario puede cerrar sesión invalidando el token.<br>- Acceso al perfil personal tras autenticación. |
| *Prototipo de la información detallada* |<img width="800" height="500" alt="Captura de pantalla 2026-02-25 080604" src="https://github.com/user-attachments/assets/2103240c-e3e8-45d3-92cf-a39d56c0c512" /><img width="500" height="500" alt="Captura de pantalla 2026-02-03 083430" src="https://github.com/user-attachments/assets/cb1db61f-d5df-4e6b-8ba9-6b8f24924188" />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Se puede desarrollar y probar sin depender de la gestión de lugares.                    |
| Negociable    | Los campos adicionales del perfil pueden ajustarse según disponibilidad de la base de datos.|
| Valiosa       | Es la base para la personalización y seguridad del usuario.                              |
| Estimable     | Requisitos de API y Frontend claramente definidos.                                       |
| Pequeña       | Implementable en un solo sprint de autenticación.                                        |
| Testeable     | Verificable mediante pruebas de login, registro y logout.                                |

---

### HU002 - Recuperación de Contraseña

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Restablecer acceso                   | Como usuario, quiero recuperar mi acceso al sistema si olvidé mi contraseña mediante un método seguro. |
| *Criterios de aceptación*          | - Enlace "Olvidé mi contraseña" en la pantalla de login.<br>- Envío de email con token único y temporal.<br>- Formulario de cambio de clave con validaciones de complejidad.<br>- Notificación de éxito al finalizar el proceso. |
| *Prototipo de la información detallada* | <img width="400" height="300" alt="Vista Reset Password" src="https://github.com/user-attachments/assets/404226d1-447a-426b-876a-360492da54fa" /> |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Requiere HU001 pero funciona de forma modular en el backend.                            |
| Negociable    | El tiempo de expiración del token es ajustable.                                         |
| Valiosa       | Crucial para la retención del usuario y seguridad de la cuenta.                          |
| Estimable     | Basado en la integración de servicios de correo (Mailtrap/SMTP).                         |
| Pequeña       | Módulo específico de autenticación.                                                      |
| Testeable     | Verificable enviando un correo y cambiando la clave exitosamente.                        |

---

##  Categoría: Navegación y Búsqueda

### HU003 - Exploración de Destinos Ecoturísticos

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Visualización de Sitios              | Como usuario, quiero ver un listado de los sitios ecoturísticos de Risaralda con sus fotos y descripciones. |
| *Criterios de aceptación*          | - Listado con tarjetas que incluyen imagen, título y descripción corta.<br>- Despliegue de categorías de cada sitio.<br>- Acceso al detalle completo del lugar al hacer clic. |
| *Prototipo de la información detallada* |<img width="802" height="766" alt="Captura de pantalla 2026-02-11 115439" src="https://github.com/user-attachments/assets/a1eb8ded-859d-42c9-a47d-dde3c4d1a7db" /><img width="917" height="799" alt="Captura de pantalla 2026-02-25 084704" src="https://github.com/user-attachments/assets/44458316-d7e8-4731-a0db-dbd5e218e45f" /> |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Se puede desarrollar usando datos estáticos o mockups de la API.                         |
| Negociable    | El diseño de las tarjetas y la paginación son ajustables.                                |
| Valiosa       | Es la funcionalidad central de descubrimiento de la plataforma.                          |
| Estimable     | Basado en el número de componentes de UI y servicios de consulta.                        |
| Pequeña       | El listado base es funcional y conciso.                                                  |
| Testeable     | Verificable mediante la carga correcta de imágenes y textos desde la BD.                 |

---

### HU004 - Filtros por Categoría

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Filtros de Búsqueda                  | Como usuario, quiero filtrar sitios por categorías para encontrar rápidamente lo que busco.        |
| *Criterios de aceptación*          | - Filtros dinámicos basados en categorías reales (Glamping, Senderismo, etc.).<br>- Actualización instantánea del listado al seleccionar categorías.<br>- Funcionamiento óptimo en dispositivos móviles. |
| *Prototipo de la información detallada* | <img width="1888" height="441" alt="Captura de pantalla 2026-02-10 092501" src="https://github.com/user-attachments/assets/0cd8f9f0-92bb-4131-a6d1-96cf0a300c23"/><img width="1887" height="818" alt="image" src="https://github.com/user-attachments/assets/f619a3f6-caea-4227-89ca-cc636393076b" />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Depende del listado de sitios pero se desarrolla como un módulo lógico aparte.           |
| Negociable    | La forma de selección (checkboxes, botones, etc.) puede variar.                          |
| Valiosa       | Mejora drásticamente la experiencia de búsqueda del usuario.                             |
| Estimable     | Se mide por la cantidad de categorías y la lógica de filtrado en el frontend.            |
| Pequeña       | Funcionalidad específica acotada a la búsqueda.                                          |
| Testeable     | Verificable filtrando por categorías y comprobando los resultados.                       |

---

### HU005 - Mapa Interactivo y Geolocalización

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Localización Geográfica              | Como usuario, quiero visualizar los sitios en un mapa interactivo para planear mi ruta.            |
| *Criterios de aceptación*          | - Mapa interactivo (Leaflet) con marcadores de cada destino.<br>- Popups informativos al hacer clic en los marcadores.<br>- Funciones de zoom y desplazamiento fluido. |
| *Prototipo de la información detallada* | <img width="1656" height="748" alt="image" src="https://github.com/user-attachments/assets/bcc7e325-960e-421f-a770-8cf344dd1a5b" />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Módulo de mapas independiente de la navegación por lista.                               |
| Negociable    | El proveedor del mapa y el estilo de los iconos pueden cambiar.                          |
| Valiosa       | Aporta una dimensión geográfica necesaria para el turismo.                               |
| Estimable     | Basado en la complejidad de integración de la librería de mapas.                         |
| Pequeña       | Se limita a visualización y posicionamiento básico.                                      |
| Testeable     | Verificable comprobando la precisión de los marcadores en el mapa.                       |

---

##  Categoría: Interacción y Comunidad

### HU006 - Guardar Lugares Favoritos

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Mi Lista de Interés                 | Como usuario registrado, quiero guardar sitios en una lista de favoritos para mi próxima aventura. |
| *Criterios de aceptación*          | - Botón de favorito (corazón) disponible en tarjetas y vista de detalle.<br>- Estado persistente vinculado a la cuenta del usuario.<br>- Sección dedicada en el panel del usuario para ver favoritos.<br>- Opción de quitar favorito con un solo clic. |
| *Prototipo de la información detallada* | <img width="917" height="799" alt="Favoritos" src="https://github.com/user-attachments/assets/404226d1-447a-426b-876a-360492da54fa" /> |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Se desarrolla tras la autenticación y el catálogo de lugares.                           |
| Negociable    | La ubicación del botón de favorito en la interfaz es flexible.                           |
| Valiosa       | Mejora la retención y facilita la planeación al turista.                                |
| Estimable     | Basado en servicios de API para favoritos y actualización de estado en UI.               |
| Pequeña       | Gestión de estado simple vinculada al ID de usuario.                                     |
| Testeable     | Verificable guardando un lugar y comprobando que aparezca en el panel.                   |

---

### HU007 - Calificación y Comentarios

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Sistema de Reseñas                   | Como turista registrado, quiero calificar y dejar comentarios sobre los sitios que visité.         |
| *Criterios de aceptación*          | - Calificación por estrellas (1 a 5).<br>- Formulario para comentarios de texto.<br>- Visualización pública del promedio de calificaciones.<br>- Permitido solo para usuarios autenticados. |
| *Prototipo de la información detallada* |<img width="971" height="830" alt="Captura de pantalla 2026-02-10 081013" src="https://github.com/user-attachments/assets/2a3ebc4b-f1ef-463e-8ee6-cc4c8fc7b51c" />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Se desarrolla tras la autenticación y el detalle del lugar.                             |
| Negociable    | Los campos de la reseña y el diseño de las estrellas son editables.                     |
| Valiosa       | Fomenta la confianza en la comunidad y guía a otros viajeros.                            |
| Estimable     | Medible por los componentes de formulario y la API de reseñas.                           |
| Pequeña       | Funcionalidad modular y concisa.                                                         |
| Testeable     | Verificable publicando y visualizando una reseña nueva.                                  |

---

### HU008 - Asistente Virtual (Chatbot IA)

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Asistente con IA                     | Como usuario, quiero interactuar con un chatbot para resolver dudas sobre un destino específico.   |
| *Criterios de aceptación*          | - Chat disponible en la página de detalle de cada destino.<br>- Respuestas basadas en la información técnica del lugar.<br>- Interfaz fluida y amigable. |
| *Prototipo de la información detallada* | <img width="1147" height="717" alt="image" src="https://github.com/user-attachments/assets/ea89264c-3b41-496e-acb0-cc5458700885" />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Módulo que consume un servicio externo de IA (Gemini).                                   |
| Negociable    | El tono de la respuesta y el prompt base pueden afinarse.                                |
| Valiosa       | Diferenciador tecnológico que ofrece atención 24/7.                                      |
| Estimable     | Basado en la integración de la API de IA y el historial de mensajes.                     |
| Pequeña       | Se implementa como un componente de chat dentro de la vista de detalle.                  |
| Testeable     | Verificable realizando preguntas y recibiendo respuestas coherentes.                     |

---

##  Categoría: Administración y Gestión

### HU009 - Moderación de Reseñas

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Supervisión de contenido             | Como administrador, quiero moderar las reseñas para asegurar que el feedback sea constructivo y respetuoso. |
| *Criterios de aceptación*          | - Listado de reseñas reportadas o recientes.<br>- Opción para ocultar reseñas inapropiadas.<br>- El usuario autor del comentario recibe una notificación si su comentario es ocultado. |
| *Prototipo de la información detallada* | <img width="1017" height="793" alt="Moderación de Reseñas" src="https://github.com/user-attachments/assets/3083cedc-f8e4-4284-81e7-6e847556e07e" /> |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Se desarrolla tras el sistema de comentarios.                                           |
| Negociable    | Los motivos de rechazo de comentarios pueden ser predefinidos o libres.                 |
| Valiosa       | Mantiene la integridad y calidad del contenido de la plataforma.                        |
| Estimable     | Basado en acciones de base de datos y triggers de notificación.                          |
| Pequeña       | Funcionalidad específica de panel de administración.                                     |
| Testeable     | Verificable ocultando una reseña y comprobando que no aparezca en el perfil del lugar.   |

---

### HU010 - Panel de Moderación y Gestión

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Dashboard de Control                 | Como administrador, quiero gestionar usuarios y comentarios para mantener la calidad de la plataforma. |
| *Criterios de aceptación*          | - Listado completo de usuarios y roles.<br>- Opción para ocultar comentarios inapropiados.<br>- Aprobación de solicitudes de nuevos socios turísticos. |
| *Prototipo de la información detallada* | <img width="1017" height="793" alt="image" src="https://github.com/user-attachments/assets/3083cedc-f8e4-4284-81e7-6e847556e07e" /> |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Se desarrolla como un acceso privilegiado dentro del sistema.                            |
| Negociable    | Las métricas a mostrar en el dashboard pueden cambiar.                                  |
| Valiosa       | Vital para el mantenimiento y la gobernanza del sitio.                                   |
| Estimable     | Basado en la cantidad de tablas y acciones administrativas.                              |
| Pequeña       | Se puede implementar por módulos (usuarios -> comentarios -> socios).                   |
| Testeable     | Verificable realizando acciones de moderación y viendo el cambio reflejado.              |

---

### HU011 - Gestión de Lugares y Optimización de Imágenes

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Publicación de Destinos              | Como socio o administrador, quiero crear y editar lugares con carga de múltiples imágenes optimizadas.|
| *Criterios de aceptación*          | - Formulario con múltiples campos (dificultad, coordenadas, temporada).<br>- Carga de hasta 10 fotos con previsualización.<br>- Compresión automática de imágenes (frontend/backend).<br>- Selección de imagen principal para la galería. |
| *Prototipo de la información detallada* | <img width="1017" height="793" alt="Gestión de Lugares" src="https://github.com/user-attachments/assets/3083cedc-f8e4-4284-81e7-6e847556e07e" /> |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | CRUD esencial para la creación de contenido.                                             |
| Negociable    | Los campos obligatorios vs opcionales pueden ajustarse.                                  |
| Valiosa       | Permite escalar el contenido de la plataforma eficientemente.                            |
| Estimable     | Basado en la complejidad de subida de archivos y reglas de validación.                   |
| Pequeña       | Modularizado por secciones (datos básicos, ubicación, fotos).                            |
| Testeable     | Verificable creando un lugar y viendo las imágenes optimizadas en el sitio.              |

---

### HU012 - Estadísticas de Visitas

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Métricas de plataforma               | Como administrador, quiero visualizar estadísticas sobre los sitios más visitados y comentarios. |
| *Criterios de aceptación*          | - Panel con gráficos/estadísticas de visitas.<br>- Filtros por categoría y popularidad.<br>- Sección de comentarios recientes. |
| *Prototipo de la información detallada* | <img width="1899" height="657" alt="Captura de pantalla 2026-02-25 113743" src="https://github.com/user-attachments/assets/1eca6eea-014f-4da5-abca-c6b08a369a92" /> |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Desarrollable como módulo de visualización de datos.                                     |
| Negociable    | Métricas y formatos de visualización pueden adaptarse.                                   |
| Valiosa       | Proporciona datos para la toma de decisiones estratégicas.                               |
| Estimable     | Definición clara de métricas y flujos.                                                   |
| Pequeña       | Funcionalidad acotada y modular.                                                        |
| Testeable     | Pruebas con datos reales o simulados.                                                   |

---

##  Categoría: Sistema y Accesibilidad

### HU013 - Notificaciones

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Notificaciones personalizadas        | Como usuario registrado, quiero recibir notificaciones sobre mi solicitud de socio. |
| *Criterios de aceptación*          | - Poder cerrar la notificación.<br>- Envío por email o push.<br>- Contenido relevante y claro. |
| *Prototipo de la información detallada* | <img width="431" height="228" alt="image" src="https://github.com/user-attachments/assets/4eeb4dc6-4e4d-4788-b57f-d44c6ecc60fe" />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Funciona de forma modular.                                                              |
| Negociable    | Canales y formato pueden adaptarse.                                                      |
| Valiosa       | Mantiene a los usuarios informados.                                                      |
| Estimable     | Definición clara de triggers y formatos.                                                 |
| Pequeña       | Implementación por tipos de notificación.                                                |
| Testeable     | Pruebas de envío y recepción en cada canal.                                              |

---

### HU014 - Multiplataforma (Web y Móvil)

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Multiplataforma (Web y Móvil)        | Como usuario, quiero acceder desde la web y la app móvil para mayor comodidad. |
| *Criterios de aceptación*          | - Funcionalidades clave disponibles en ambas plataformas.<br>- Sincronización de datos y acciones.<br>- Diseño adaptativo a pantalla.<br>- Pruebas en diferentes dispositivos. |
| *Prototipo de la información detallada* | <img width="348" height="753" alt="image" src="https://github.com/user-attachments/assets/fd8e9e4c-fc06-44dc-96a9-d1221c0f3308" />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Desarrollo paralelo de web y móvil.                                                     |
| Negociable    | Nivel de paridad de funciones puede variar.                                             |
| Valiosa       | Aumenta la comodidad y alcance.                                                          |
| Estimable     | Basado en módulos y funcionalidades definidas.                                            |
| Pequeña       | Divisible por entorno (web/app).                                                         |
| Testeable     | Pruebas en navegadores y sistemas operativos.                                            |

---

### HU015 - Accesibilidad e Inclusión

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Accesibilidad e Inclusión          | Como usuario con discapacidad, quiero que la plataforma sea accesible y fácil de navegar. |
| *Criterios de aceptación*          | - Compatible con lectores de pantalla.<br>- Contraste de colores adecuado.<br>- Textos alternativos en imágenes. |
| *Prototipo de la información detallada* | <img width="477" height="441" alt="image" src="https://github.com/user-attachments/assets/c9028d43-a58c-4c9a-96be-f3744b968448" />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Implementable en paralelo con otras funciones.                                           |
| Negociable    | Detalles técnicos pueden ajustarse manteniendo accesibilidad.                           |
| Valiosa       | Garantiza el acceso a todos los usuarios.                                                |
| Estimable     | Basado en estándares WCAG.                                                               |
| Pequeña       | Alcance limitado a pautas de accesibilidad.                                              |
| Testeable     | Verificable con herramientas automáticas y pruebas de usuario.                           |

---
*Historias de Usuario validadas para el Proyecto EcoAventura - 2026*
