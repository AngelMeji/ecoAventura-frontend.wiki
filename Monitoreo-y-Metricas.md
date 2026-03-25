# Guía de Monitoreo y Pruebas - Plataforma EcoAventura

Este documento describe la estrategia integral para asegurar la calidad y el correcto funcionamiento de la plataforma EcoAventura, integrando tanto los procesos técnicos de **Pruebas Automatizadas** como los mecanismos de **Monitoreo Administrativo**.

---

## 1. Monitoreo de la Plataforma

El monitoreo en EcoAventura se divide en dos capas: la gestión administrativa del contenido y el seguimiento técnico de errores.

### 1.1 Panel de Control Administrativo (Dashboard)
El sistema permite a los administradores monitorear la actividad de la plataforma en tiempo real a través de módulos especializados:
*   **Monitoreo de Socios (`AdminPartnerRequests`):** Seguimiento del ciclo de vida de los nuevos socios, permitiendo aprobar o rechazar solicitudes basadas en la calidad del lugar propuesto.
*   **Moderación de Contenido (`AdminReviewsTable`):** Visualización y control de las reseñas de usuarios. Permite ocultar comentarios inapropiados para mantener la integridad de la comunidad.
*   **Estado de Lugares:** Supervisión de los destinos turísticos, distinguiendo entre borradores, pendientes y publicados.

### 1.2 Registro de Errores y Retroalimentación
*   **Logs del Frontend:** Se utiliza un sistema de alertas localizadas (en español) y registros en consola (`console.error`) para capturar y diagnosticar fallos en la comunicación con la API.
*   **Validación en Tiempo Real:** Los formularios (Login, Registro, PlaceForm) monitorean la entrada del usuario y proporcionan retroalimentación inmediata sobre errores de validación, evitando la persistencia de datos corruptos.

---

## 2. Ecosistema de Pruebas Automatizadas

Las pruebas garantizan que cada cambio en el código no introduzca errores en las funcionalidades existentes.

### 2.1 Backend (Integración)
Se utiliza **Laravel Testing** con **PHPUnit** para validar la lógica de negocio y la seguridad.
*   **Comando de Ejecución:** `composer test-db` (Realiza migración fresca y ejecuta pruebas).
*   **Áreas Clave:** Autenticación, control de roles (RBAC), flujo de aprobación de socios y persistencia de imágenes (.webp).

### 2.2 Frontend (Unitarias y de Componentes)
Se emplea **Vitest** y **React Testing Library** para asegurar que la interfaz reaccione correctamente.
*   **Comandos:**
    *   `npm run test`: Ejecución en consola.
    *   `npm run test:ui`: Interfaz gráfica interactiva para depuración.
*   **Cobertura:** 111 casos de prueba que incluyen validación de formularios, ruteo protegido y persistencia de estados de usuario.

---

## 3. Estándares de Estabilidad

Para que una actualización se considere estable, debe cumplir con:
1.  **Cero Fallos en Pruebas:** Tanto la suite de Backend como la de Frontend deben pasar al 100%.
2.  **Validación de Estados HTTP:** Las interacciones deben seguir el estándar (200 OK, 403 Forbidden para errores de permisos, 422 para errores de datos).
3.  **Localización:** Todos los mensajes de monitoreo y alertas deben estar en español.
