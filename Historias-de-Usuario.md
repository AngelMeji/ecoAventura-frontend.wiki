#  Historias de Usuario - EcoAventura

Este espacio contiene las Historias de Usuario (HU) del proyecto **EcoAventura**, estructuradas bajo el estándar INVEST y adaptadas a la funcionalidad real del sistema.

---

##  Índice de Historias de Usuario

| ID | Historia | Resumen |
| :--- | :--- | :--- |
| [**HU001**](#hu001---registro-e-inicio-de-sesión) | Registro e Inicio de Sesión | Permite a los usuarios registrarse e iniciar sesión para acceder a su perfil y guardar favoritos. |
| [**HU002**](#hu002---exploración-de-destinos-ecoturísticos) | Exploración de Destinos | Listado de sitios ecoturísticos de Risaralda con fotos, descripciones y categorías. |
| [**HU003**](#hu003---filtros-por-categoría) | Filtros por Categoría | Búsqueda eficiente mediante filtros dinámicos basados en categorías reales. |
| [**HU004**](#hu004---mapa-interactivo-y-geolocalización) | Mapa Interactivo | Visualización geográfica de los destinos mediante un mapa interactivo con marcadores. |
| [**HU005**](#hu005---calificación-y-comentarios) | Calificación y Comentarios | Sistema de valoración y reseñas para fomentar la confianza en la comunidad. |
| [**HU006**](#hu006---asistente-virtual-chatbot-ia) | Asistente Virtual (IA) | Chatbot inteligente (Gemini API) para resolver dudas sobre destinos en tiempo real. |
| [**HU007**](#hu007---panel-de-moderación-y-gestión) | Panel de Moderación | Herramientas administrativas para gestionar usuarios, comentarios y solicitudes de socios. |
| [**HU008**](#hu008---notificaciones) | Notificaciones | Sistema de avisos personalizados sobre el estado de solicitudes de socio. |
| [**HU009**](#hu009---multiplataforma-web-y-móvil) | Multiplataforma | Acceso sincronizado y adaptativo desde dispositivos web y móviles. |
| [**HU010**](#hu010---accesibilidad-e-inclusión) | Accesibilidad e Inclusión | Garantía de acceso para usuarios con discapacidad mediante estándares WCAG. |
| [**HU011**](#hu011---panel-de-moderación-y-gestión) | Panel de moderación y gestion | Gestión de usuarios y comentarios para administradores. |
| [**HU012**](#hu012---estadísticas-de-visitas) | Estadísticas de Visitas | Visualización de métricas y popularidad de destinos para administradores. |

---

##  Rol: Turista / Usuario Final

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

### HU002 - Exploración de Destinos Ecoturísticos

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

### HU003 - Filtros por Categoría

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Filtros de Búsqueda                  | Como usuario, quiero filtrar sitios por categorías para encontrar rápidamente lo que busco.        |
| *Criterios de aceptación*          | - Filtros dinámicos basados en categorías reales (Glamping, Senderismo, etc.).<br>- Actualización instantánea del listado al seleccionar categorías.<br>- Funcionamiento óptimo en dispositivos móviles. |
| *Prototipo de la información detallada* | <img width="1888" height="441" alt="Captura de pantalla 2026-02-10 092501" src="https://github.com/user-attachments/assets/0cd8f9f0-92bb-4131-a6d1-96cf0a300c23"/><img width="1887" height="818" alt="image" src="https://github.com/user-attachments/assets/f619a3f6-caea-4227-89ca-cc636393076b" />
 />|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Depende del listado de sitios pero se desarrolla como un módulo lógico aparte.           |
| Negociable    | La forma de selección (checkboxes, botones, etc.) puede variar.                          |
| Valiosa       | Mejora drásticamente la experiencia de búsqueda del usuario.                             |
| Estimable     | Se mide por la cantidad de categorías y la lógica de filtrado en el frontend.            |
| Pequeña       | Funcionalidad específica acotada a la búsqueda.                                          |
| Testeable     | Verificable filtrando por categorías y comprobando los resultados.                       |

---

### HU004 - Mapa Interactivo y Geolocalización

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

### HU005 - Calificación y Comentarios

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

### HU006 - Asistente Virtual (Chatbot IA)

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

### HU008 - Notificaciones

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

### HU009 - Multiplataforma (Web y Móvil)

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

### HU010 - Accesibilidad e Inclusión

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

##  Rol: Administrador del Sistema

### HU011 - Panel de Moderación y Gestión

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

### HU012 - Estadísticas de Visitas

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Estadísticas de visitas          | Como administrador, quiero visualizar estadísticas sobre los sitios más visitados y comentarios. |
| *Criterios de aceptación*          | - Panel con gráficos/estadísticas de visitas.<br>- Filtros por categoría y popularidad.<br>- Sección de comentarios. |
| *Prototipo de la información detallada* | <img width="1899" height="657" alt="Captura de pantalla 2026-02-25 113743" src="https://github.com/user-attachments/assets/1eca6eea-014f-4da5-abca-c6b08a369a92" /> |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Desarrollable como módulo aparte.                                                       |
| Negociable    | Métricas y formatos de visualización pueden adaptarse.                                   |
| Valiosa       | Proporciona datos para la toma de decisiones estratégicas.                               |
| Estimable     | Definición clara de métricas y flujos.                                                   |
| Pequeña       | Funcionalidad acotada y modular.                                                        |
| Testeable     | Pruebas con datos reales o simulados.                                                   |

---
*Historias de Usuario validadas para el Proyecto EcoAventura - 2026*
