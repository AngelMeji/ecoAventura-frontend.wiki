## HU001 - Registro de turistas

| **Elemento**                       | **Descripción**                                                                                                                    |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Registro de turistas               | Como turista, quiero poder registrarme en la página web para acceder a información personalizada y guardar mis sitios favoritos.  |
| **Criterios de aceptación**        | - El usuario puede registrarse en la página web y en la app ingresando correo, nombre de usuario y contraseña.<br>- La página muestra un mensaje si el correo ingresado ya está registrado.<br>- Se envía un correo de confirmación después del registro.<br>- El usuario puede iniciar sesión con su correo y contraseña registrados.<br>- No se permite iniciar sesión si no ha confirmado el correo electrónico.<br>- El usuario puede acceder a su perfil, modificar información personal y cerrar sesión en cualquier momento.<br>- El usuario puede ver un listado con sus sitios favoritos en cualquier momento. |
| **Prototipo de la información detallada** | [Enlace o imagen del prototipo aquí]                                                                                               |

### Criterio/Revisión
| Criterio      | Revisión                                                                                                                                                                                   |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Independiente | La funcionalidad de registro se puede desarrollar y probar de manera autónoma, sin depender de otras historias o funcionalidades.                                                          |
| Negociable    | Los detalles de la implementación son flexibles y pueden ajustarse, manteniendo siempre el objetivo principal de permitir el registro de turistas.                                       |
| Valiosa       | Aporta valor al usuario final al permitir que el turista se registre y, así, acceda a información personalizada y guarde sitios turísticos favoritos, lo que mejora la experiencia y satisfacción del cliente. |
| Estimable     | Cuenta con criterios claros (ingreso de nombre, correo, contraseña, correo de confirmación, etc.), lo que permite estimar el esfuerzo y velocidad de desarrollo con precisión.           |
| Pequeña       | Está definida en un alcance limitado y concreto, lo que facilita su implementación en un solo sprint sin que represente una gran porción del proyecto.                                      |
| Testeable     | Cada uno de los criterios de aceptación es verificable mediante pruebas, asegurando que se pueda confirmar la correcta implementación de la funcionalidad.                                 |

---





## HU002 - Visualización de sitios ecoturísticos

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Visualización de sitios ecoturísticos          | Como usuario, quiero poder ver un listado de los sitios ecoturísticos disponibles en Risaralda con sus fotos y descripciones para elegir los que más me interesan.|
| *Criterios de aceptación*          | - Cada sitio en el listado debe incluir un nombre, una imagen representativa y una breve descripción.<br>- La página del sitio debe incluir al menos 3 imágenes del lugar.<br>- Las imágenes deben cargarse correctamente sin afectar el rendimiento del sitio.<br>- El usuario puede marcar sitios como favoritos. |
| *Prototipo de la información detallada* | [![listado-lugares.png](https://i.postimg.cc/MGx5jyp6/listado-lugares.png)](https://postimg.cc/3kSms0GV)                                                                 |

#### Criterios INVEST
| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Los datos sobre ubicación y actividades pueden actualizarse sin afectar otras partes.                                                   |
| Negociable    | Se pueden modificar detalles como el formato de presentación de la información o los filtros sin alterar la funcionalidad principal.                                                       |
| Valiosa       | Brinda información clara y completa para que los usuarios puedan tomar decisiones informadas.                                          |
| Estimable     | Cada sección tiene un alcance bien definido, lo que facilita su estimación en términos de esfuerzo y desarrollo.                                          |
| Pequeña       | No hay sobrecarga de información en un solo bloque, lo que facilita su gestión.                                                              |
| Testeable     | Los enlaces, imágenes y botones pueden probarse para asegurar su funcionamiento.                 |


## HU003 - Filtro por categoría

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Filtro por categoría         | Como usuario, quiero poder filtrar los sitios ecoturísticos por categorías (ríos, montañas, senderismo, reservas naturales) para encontrar más rápido lo que busco.|
| *Criterios de aceptación*          | - Al aplicar un filtro, el listado solo muestra los sitios que pertenecen a la(s) categoría(s) seleccionada(s).<br>- En dispositivos móviles, los filtros deben ser accesibles y funcionales sin afectar la experiencia de navegación.<br>- El usuario puede seleccionar múltiples categorías simultáneamente para una búsqueda más específica.<br>- Si el usuario aplica un filtro y luego revisa un sitio en detalle, al regresar al listado los filtros deben seguir activos. |
| *Prototipo de la información detallada* | [![busqueda.png](https://i.postimg.cc/mDSggW6Z/busqueda.png)](https://postimg.cc/wy7pwZpn)                                                                |

#### Criterios INVEST
| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Cada criterio puede implementarse y probarse sin depender de otro.                                                   |
| Negociable    | Se pueden discutir mejoras en la interfaz, como el diseño de los filtros o la forma en que se aplican.                                                      |
| Valiosa       | Reduce el tiempo de exploración y ayuda a encontrar opciones relevantes rápidamente.                                         |
| Estimable     | Se puede medir en términos de cantidad de filtros aplicados y velocidad de respuesta del sistema.                                         |
| Pequeña       | La funcionalidad de filtrado es específica y bien delimitada.                                                              |
| Testeable     | Se pueden realizar pruebas para verificar que los resultados sean precisos y que el tiempo de carga sea óptimo.                 |



## HU004 - Búsqueda de sitios

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Búsqueda de sitios        | Como usuario, quiero poder buscar un sitio ecoturístico por nombre o ubicación para encontrarlo fácilmente.|
| *Criterios de aceptación*          | - El usuario puede ingresar el nombre de un sitio ecoturístico en un campo de búsqueda.<br>- La búsqueda debe mostrar solo los sitios que coincidan con el término ingresado.<br>- El campo de búsqueda debe estar visible y accesible en la interfaz.<br>- Si el usuario accede al detalle de un sitio y regresa al listado, la búsqueda debe mantenerse. |
| *Prototipo de la información detallada* |                                                               |

#### Criterios INVEST
| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | La búsqueda por nombre o ubicación puede implementarse sin depender de otras funciones como filtros o categorías.                                                   |
| Negociable    | Puede modificarse la interfaz para mejorar la usabilidad sin afectar la funcionalidad central.                                                     |
| Valiosa       | Ahorra tiempo al usuario al evitar la navegación manual por largas listas.                                         |
| Estimable     | Se puede medir en términos de tiempo de respuesta de la búsqueda y precisión de los resultados.                                        |
| Pequeña       | La funcionalidad de búsqueda es clara y bien delimitada.                                                              |
| Testeable     | Se pueden hacer pruebas de rendimiento para garantizar que la búsqueda sea rápida.                |


## HU005 - Geolocalización de sitios

| **Elemento**                         | **Descripción**                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Geolocalización de sitios            | Como usuario, quiero visualizar los sitios ecoturísticos en un mapa interactivo para ubicar su localización exacta y planear mi visita. |
| **Criterios de aceptación**          | - El usuario puede visualizar un mapa interactivo en la página web y la app móvil.<br>- El mapa muestra la ubicación exacta de cada sitio ecoturístico.<br>- Cada sitio en el mapa incluye al menos: nombre, descripción, imagen y ubicación.<br>- El usuario puede interactuar con el mapa realizando acciones como zoom, desplazamiento y selección de sitios. |
| **Prototipo de la información detallada** | [Enlace o imagen del prototipo aquí]                                                                 |

### Criterio/Revisión
| Criterio      | Revisión                                                                                                                              |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------|
| Independiente | La geolocalización de sitios puede desarrollarse y probarse de manera autónoma, sin depender de otras historias o funcionalidades.      |
| Negociable    | Los detalles de la implementación del mapa interactivo son flexibles y pueden ajustarse, manteniendo siempre el objetivo principal de mostrar la ubicación precisa de los sitios. |
| Valiosa       | Aporta valor al usuario al permitirle planear visitas con información geográfica precisa, mejorando la experiencia y satisfacción del cliente. |
| Estimable     | Cuenta con criterios claros (funciones de zoom, desplazamiento, marcadores), lo que permite estimar el esfuerzo de desarrollo con precisión. |
| Pequeña       | Está definida en un alcance limitado y concreto (solo mapa interactivo), facilitando su implementación en un solo sprint sin sobredimensionar el proyecto. |
| Testeable     | Cada uno de los criterios de aceptación es verificable mediante pruebas de carga, interacción y precisión de ubicación en el mapa.    |

---












## HU006 - Detalle del sitio ecoturístico

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Detalle del sitio ecoturístico       | Como usuario, quiero poder ver la información detallada de un sitio ecoturístico (horarios, tarifas, recomendaciones) para planificar mejor mi experiencia.|
| *Criterios de aceptación*          | - El usuario puede acceder a la información detallada de un sitio ecoturístico desde el listado o la búsqueda.<br>- Las imágenes y mapas deben mostrarse sin afectar el tiempo de carga.<br>- Se debe asegurar que los textos tengan un contraste adecuado y sean legibles.<br>- La información debe poder actualizarse fácilmente en caso de cambios en tarifas u horarios. |
| *Prototipo de la información detallada* |                                                               |

#### Criterios INVEST
| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | La funcionalidad de ver detalles (horarios, tarifas, recomendaciones, etc.) se puede desarrollar y probar sin depender de otros módulos (como búsqueda o filtrado).                                                  |
| Negociable    | Permitir que se discuta la inclusión de nuevas secciones o la modificación de la estructura sin comprometer la funcionalidad base.                                                   |
| Valiosa       | Verificar que los datos ofrecidos (horarios, tarifas, recomendaciones) sean útiles y pertinentes para la toma de decisiones del usuario.                                         |
| Estimable     | Garantizar que los elementos a desarrollar tengan un alcance bien definido para facilitar su estimación en la planificación del proyecto.                                       |
| Pequeña       | Dividir la información detallada en secciones claras (horarios, tarifas, recomendaciones, ubicación) para facilitar su implementación y posibles actualizaciones en iteraciones sucesivas.                                                             |
| Testeable     | Se pueden crear casos de prueba para verificar que la información se muestre correctamente en diferentes dispositivos y navegadores.               |


## HU007 - Calificación y comentarios

| **Elemento**                         | **Descripción**                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Calificación y comentarios           | Como turista, quiero poder calificar y dejar comentarios sobre los sitios ecoturísticos que visité.    |
| **Criterios de aceptación**          | - El usuario puede dejar una calificación en forma de estrellas (1 a 5).<br>- El usuario puede escribir un comentario.<br>- Los comentarios se muestran públicamente.<br>- Solo usuarios registrados pueden comentar. |
| **Prototipo de la información detallada** | [Enlace o imagen del prototipo aquí]                                                                 |

#### Criterios INVEST
| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Puede desarrollarse de forma autónoma.                                                   |
| Negociable    | Formato y campos pueden ajustarse.                                                       |
| Valiosa       | Fomenta la confianza y guía a otros usuarios.                                           |
| Estimable     | Claros requisitos permiten estimación precisa.                                           |
| Pequeña       | Alcance limitado y claro.                                                               |
| Testeable     | Se verifica la creación y visualización de calificaciones y comentarios.                 |

---











## HU008 - Guardar sitios favoritos

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Guardar sitios favoritos             | Como turista registrado, quiero guardar mis sitios ecoturísticos favoritos para acceder fácilmente.   |
| *Criterios de aceptación*          | - El usuario puede marcar sitios como favoritos.<br>- La lista de favoritos aparece en el perfil.<br>- Se puede eliminar un favorito.<br>- Funciona solo para usuarios registrados. |
| *Prototipo de la información detallada* | ![Favoritos](https://github.com/user-attachments/assets/f417f0ab-bdd1-45d9-90e4-e88230e49e43)|                                              


| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Desarrollo autónomo respecto a otras funciones.                                          |
| Negociable    | Interfaz y estilo pueden adaptarse.                                                      |
| Valiosa       | Mejora la experiencia de usuario y planificación.                                        |
| Estimable     | Definición clara de estados y flujos.                                                    |
| Pequeña       | Alcance limitado a la gestión de favoritos.                                              |
| Testeable     | Pruebas de marcado, desmarcado y visualización de favoritos.                             |

---

## HU009 - Registro de operadores turísticos

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Registro de operadores turísticos    | Como operador turístico, quiero registrarme para promocionar mis sitios ecoturísticos.               |
| *Criterios de aceptación*          | - Formulario con datos de empresa y contacto.<br>- Validación de correo único.<br>- Confirmación por email.<br>- Panel de gestión accesible tras registro. |
| *Prototipo de la información detallada* | ![registroSocio](https://github.com/user-attachments/assets/52f00127-1ea2-424d-a9fe-1b0f99a7dc9a)|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | No depende de otras historias.                                                           |
| Negociable    | Campos y validaciones pueden ajustarse.                                                  |
| Valiosa       | Amplía la oferta de servicios en la plataforma.                                          |
| Estimable     | Claridad en requisitos facilita la estimación.                                           |
| Pequeña       | Se implementa en un solo sprint.                                                         |
| Testeable     | Pruebas de flujo de registro y acceso al panel.                                          |

---

## HU010 - Publicación de eventos ecoturísticos

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Publicación de eventos ecoturísticos | Como operador, quiero publicar eventos y actividades especiales para atraer más visitantes.            |
| *Criterios de aceptación*          | - Crear evento con título, fecha, descripción e imagen.<br>- Eventos visibles en sección dedicada.<br>- El operador puede editar y eliminar eventos.<br>- Compatible web y móvil. |
| *Prototipo de la información detallada* |![info_socios](https://github.com/user-attachments/assets/a8a3d052-26f3-401c-903e-542c729b8cbf)![info_socios2](https://github.com/user-attachments/assets/15f8e57a-4600-4cab-9a5a-3e24180943e3)|

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Desarrollo autónomo tras sistema de operadores.                                           |
| Negociable    | Flujo de aprobación y diseño pueden ajustarse.                                           |
| Valiosa       | Aumenta la visibilidad de actividades.                                                   |
| Estimable     | Campos y flujos claros.                                                                  |
| Pequeña       | Funcionalidad delimitada.                                                                |
| Testeable     | Verificación de creación, edición, visualización y eliminación.                         |

---

## HU011 - Compartir sitio en redes sociales

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Compartir sitio en redes sociales    | Como usuario, quiero compartir información de los sitios en mis redes sociales.                       |
| *Criterios de aceptación*          | - Botones para Facebook, Twitter, WhatsApp, etc.<br>- Compartir nombre, imagen y enlace.<br>- Notificación de éxito o fallo.<br>- Funciona en web y app. |
| *Prototipo de la información detallada* | [Enlace o imagen del prototipo aquí]                                                                 |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | No depende de otras historias.                                                           |
| Negociable    | Redes integradas pueden modificarse.                                                    |
| Valiosa       | Fomenta la difusión y engagement.                                                      |
| Estimable     | Número de redes y diseño definen el alcance.                                            |
| Pequeña       | Alcance acotado a la funcionalidad social.                                              |
| Testeable     | Pruebas de compartir en cada red social.                                                |

---

## HU012 - Notificaciones personalizadas

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Notificaciones personalizadas        | Como usuario registrado, quiero recibir notificaciones sobre nuevos sitios, eventos o promociones.    |
| *Criterios de aceptación*          | - Activar/desactivar tipos de notificación.<br>- Envío por email o push.<br>- Registro de historial de notificaciones.<br>- Contenido relevante y claro. |
| *Prototipo de la información detallada* | [Enlace o imagen del prototipo aquí]                                                                 |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Funciona de forma modular.                                                               |
| Negociable    | Canales y formato pueden adaptarse.                                                      |
| Valiosa       | Mantiene a los usuarios informados.                                                      |
| Estimable     | Definición clara de triggers y formatos.                                                 |
| Pequeña       | Implementación por tipos de notificación.                                                |
| Testeable     | Pruebas de envío y recepción en cada canal.                                              |

---

## HU013 - Multiplataforma (Web y Móvil)

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Multiplataforma (Web y Móvil)        | Como usuario, quiero acceder desde la web y la app móvil para mayor comodidad.                       |
| *Criterios de aceptación*          | - Funcionalidades clave disponibles en ambas plataformas.<br>- Sincronización de datos y acciones.<br>- Diseño adaptativo a pantalla.<br>- Pruebas en diferentes dispositivos. |
| *Prototipo de la información detallada* | [Enlace o imagen del prototipo aquí]                                                                 |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Desarrollo paralelo de web y móvil.                                                      |
| Negociable    | Nivel de paridad de funciones puede variar.                                              |
| Valiosa       | Aumenta la comodidad y alcance.                                                          |
| Estimable     | Basado en módulos y funcionalidades definidas.                                           |
| Pequeña       | Divisible por entorno (web/app).                                                         |
| Testeable     | Pruebas en navegadores y sistemas operativos.                                            |

---

## HU014 - Accesibilidad e inclusión

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Accesibilidad e inclusión            | Como usuario con discapacidad, quiero que la plataforma sea accesible y fácil de navegar.             |
| *Criterios de aceptación*          | - Compatible con lectores de pantalla.<br>- Contraste de colores adecuado.<br>- Navegación por teclado.<br>- Textos alternativos en imágenes. |
| *Prototipo de la información detallada* | [Enlace o imagen del prototipo aquí]                                                                 |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Implementable en paralelo con otras funciones.                                           |
| Negociable    | Detalles técnicos pueden ajustarse manteniendo accesibilidad.                            |
| Valiosa       | Garantiza el acceso a todos los usuarios.                                                |
| Estimable     | Basado en estándares WCAG.                                                               |
| Pequeña       | Alcance limitado a pautas de accesibilidad.                                              |
| Testeable     | Verificable con herramientas automáticas y pruebas de usuario.                           |

---

## HU015 - Estadísticas de visitas

| *Elemento*                         | *Descripción*                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| Estadísticas de visitas              | Como administrador, quiero visualizar estadísticas sobre los sitios más visitados y comentarios.      |
| *Criterios de aceptación*          | - Panel con gráficos/tablas de visitas por sitio.<br>- Filtros por fecha, categoría y popularidad.<br>- Sección de comentarios destacados.<br>- Exportación de datos (CSV, PDF). |
| *Prototipo de la información detallada* | [Enlace o imagen del prototipo aquí]                                                                 |

| Criterio      | Revisión                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| Independiente | Desarrollable como módulo aparte.                                                        |
| Negociable    | Métricas y formatos de visualización pueden adaptarse.                                   |
| Valiosa       | Proporciona datos para la toma de decisiones estratégicas.                                |
| Estimable     | Definición clara de métricas y flujos.                                                   |
| Pequeña       | Funcionalidad acotada y modular.                                                         |
| Testeable     | Pruebas con datos reales o simulados.|