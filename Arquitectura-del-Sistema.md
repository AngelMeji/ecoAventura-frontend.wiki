# Diagrama generales (Diagramas de componentes ,Diagrama de despliegue, Diagrama de Clase, Diagrama de flujo)
## Diagrama de componentes:
![Diagrama de componentes drawio](https://github.com/user-attachments/assets/a48eb662-32dc-45eb-8237-99f0fad68585)
## Diagrama de despliegue
![Diagrama despliegue drawio](https://github.com/user-attachments/assets/617eb05f-7ef6-413c-b6db-5ffbd25c5388)
##diagrama flujo
![Diagrama Navegacion EcoAventura drawio](https://github.com/user-attachments/assets/09e12bae-bbe8-444f-b115-26755dc179a3)
##diagrama de clases
![EcoAventura_2 drawio](https://github.com/user-attachments/assets/92ad9f8b-0c08-49e7-9492-16d4f75a4eaa)

# Estilo arquitectónico (Monolito, Microservicio)

El proyecto **EcoAventura** actualmente utiliza una **arquitectura monolítica con separación cliente-servidor**, donde el frontend y el backend se desarrollan en repositorios independientes, pero funcionan como una sola aplicación integrada.  
El backend, construido en **Laravel**, centraliza la lógica de negocio y la gestión de datos mediante una **API REST**, mientras que el frontend, desarrollado en **React**, consume dicha API para la presentación e interacción con el usuario.  
Esta decisión permite una implementación más organizada y mantenible durante la fase actual del proyecto. En futuras versiones se evaluará migrar a una arquitectura de **microservicios** para mejorar la escalabilidad y el mantenimiento modular.

# Componentes principales y su responsabilidad

**Responsabilidad:**  
Interfaz de usuario para los turistas y visitantes.

**Tecnologías:**  
HTML, CSS, JavaScript (React).

**Funcionalidades:**  
- Visualización de rutas ecoturísticas  
- Páginas de municipios con información turística  
- Mapa interactivo con puntos de interés  
- Registro e inicio de sesión de usuarios  
- Formulario de comentarios  

# Herramientas utilizadas

HTML5 / CSS3 / JavaScript / React / Laravel
