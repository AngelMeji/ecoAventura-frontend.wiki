# Diagrama generales (Diagramas de componentes ,Diagrama de despliegue, Diagrama de Clase, Diagrama de flujo)
## Diagrama de componentes:

<img width="2295" height="599" alt="Diagrama_de_Componentes" src="https://github.com/user-attachments/assets/1759dc56-5ac1-4285-9686-644a1132295b" />

## Diagrama de despliegue

<img width="752" height="685" alt="Diagrama_de_Despliegue" src="https://github.com/user-attachments/assets/09460f6d-ba81-4bc6-9111-6d55c066b661" />

## Diagrama flujo

<img width="398" height="453" alt="Diagrama_de_Flujo_login" src="https://github.com/user-attachments/assets/bb3621f6-141a-4a45-8163-ba8c4bfb5363" />
<img width="725" height="571" alt="Diagrama_de_Flujo_CrearLugar" src="https://github.com/user-attachments/assets/c44df7b5-4ad9-4994-95b4-4d8cff9704f4" />

## Diagrama de clases

<img width="752" height="685" alt="Diagrama_de_Clases" src="https://github.com/user-attachments/assets/02bdafe7-9287-402d-af60-e8183be510c6" />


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
