# Ramas y flujo de trabajo
1. main :
Rama principal y estable del proyecto.
Solo contiene código listo para producción o despliegue.
No se trabaja directamente aquí, solo se fusionan (merge) ramas previamente probadas.

2. develop :
Rama de integración.
Aquí se unen las funcionalidades antes de pasar a producción.
Se prueba y valida todo antes de hacer merge a main.

#  Guía de Contribución - EcoAventura

¡Gracias por tu interés en contribuir a **EcoAventura**! Queremos que este proyecto sea una herramienta increíble para el ecoturismo, y tu ayuda es fundamental.

---

##  ¿En qué puedes ayudar?

Aquí hay algunas ideas de contribuciones que el proyecto necesita:

### 1. Mejoras en el Chatbot (IA)
- Refinar los prompts de la IA en el backend para dar respuestas más naturales.
- Mejorar la interfaz de chat en el frontend para soportar markdown o imágenes.

### 2. UI/UX & Diseño
- Implementar **Modo Oscuro** en todas las vistas faltantes.
- Mejorar las animaciones de transición entre páginas.
- Optimizar la visualización de las galerías de fotos de los lugares.

### 3. Funcionalidades de Usuario
- Sistema de **Notificaciones en tiempo real** (usando WebSockets o polling).
- Filtros avanzados de búsqueda (rango de precio, dificultad de senderismo, etc.).
- Compartir lugares en redes sociales.

### 4. Backend & API
- Implementar validaciones más estrictas en los formularios.
- Crear nuevos reportes estadísticos para el panel de administración.
- Optimizar la carga de imágenes con lazy loading o compresión.

---


##  Flujo de Trabajo (Para GitHub)

Sigue estos pasos para colaborar de manera organizada:

### 1. Preparación
1. Haz un **Fork** del repositorio original en GitHub.
2. Clona tu fork localmente:
   ```bash
   git clone https://github.com/TU_USUARIO/ecoAventura-frontend.git
   ```
3. Crea una nueva rama para tu mejora:
   ```bash
   git checkout -b feature/nombre-de-tu-mejora
   ```

### 2. Desarrollo
1. Realiza tus cambios y asegúrate de que el proyecto compile (`npm run dev`).
2. Haz commits claros y descriptivos:
   ```bash
   git add .
   git commit -m "feat: agrega sistema de filtros por dificultad"
   ```

### 3. Entrega
1. Sube tus cambios a tu repositorio:
   ```bash
   git push origin feature/nombre-de-tu-mejora
   ```
2. Ve al repositorio original en GitHub y abre un **Pull Request (PR)**.
3. Describe claramente qué cambios hiciste y por qué.

---
### 1. El Método de "Issues" (Recomendado)
Antes de escribir cualquier código, es mejor usar la sección de **Issues** de GitHub para discutir lo que quieres hacer:

- **Reportar un Error (Bug):** Si algo no funciona, abre un Issue describiendo el error, cómo reproducirlo y qué debería pasar.
- **Sugerir una Mejora (Feature Request):** Si tienes una idea genial, abre un Issue para que el equipo pueda darte feedback antes de que empieces a trabajar.
- **Asignarte una tarea:** Busca issues abiertos con la etiqueta `help wanted` o `good first issue`. Comenta en el issue diciendo que te gustaría trabajar en él para que te lo asignemos.

### 2. Flujo de Trabajo (Fork & Pull Request)
Una vez discutido el Issue, sigue estos pasos:

1. Haz un **Fork** del repositorio original.
2. Clona tu fork localmente:
   ```bash
   git clone https://github.com/TU_USUARIO/ecoAventura-frontend.git
   ```
3. Crea una nueva rama referenciando el issue:
   ```bash
   git checkout -b issue-42-descripcion-corta
   ```
4. Realiza tus cambios y haz commits claros:
   ```bash
   git add .
   git commit -m "fix: soluciona el error de carga en el dashboard (close #42)"
   ```
5. Sube tus cambios y abre un **Pull Request**. Menciona el issue en la descripción para que se cierre automáticamente cuando se acepte tu código.

---

##  Reglas de Oro
- **Código Limpio:** Sigue las convenciones de nombres existentes (camelCase para variables en TS).
- **Respeto:** Mantén un tono cordial en los comentarios y discusiones.
- **Documentación:** Si añades una función nueva, actualiza el `README.md` o el `API_REFERENCE.md` si es necesario.

---
*¡Hagamos de EcoAventura la mejor plataforma de ecoturismo juntos!* 
 
