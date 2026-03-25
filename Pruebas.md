# Documentación Técnica de Pruebas: Plataforma EcoAventura

Este apartado detalla el ecosistema de pruebas automatizadas de la plataforma EcoAventura, cubriendo tanto la lógica de negocio en el Backend como la integridad de la interfaz en el Frontend. El objetivo es garantizar la estabilidad del sistema, la seguridad de los datos y una experiencia de usuario sin regresiones.

## 1. Pruebas de Integración y Funcionalidad (Backend)

Las pruebas del backend están diseñadas para validar los endpoints de la API REST, el control de acceso basado en roles (RBAC) y la persistencia de datos.

### 1.1 Stack Tecnológico
* **Framework:** Laravel Testing (basado en PHPUnit).
* **Base de Datos de Pruebas:** Se utiliza el trait `DatabaseTransactions` para asegurar que cada prueba sea atómica y no ensucie la base de datos tras su ejecución.

### 1.2 Cobertura de Módulos (Feature Tests)
Se han implementado pruebas críticas para los siguientes componentes:
* **Seguridad y Autenticación:** `PasswordUpdateTest`: Validación de cambios de contraseña, rechazo de credenciales antiguas y longitudes inválidas.
* **AdminTest:** Gestión de administradores y protección del sistema (ej. impedir que un súper-admin se elimine a sí mismo).
* **Gestión de Recursos:**
    * `PlaceTest`: Flujo CRUD de lugares, validación de subida de imágenes (.webp) y asociación de categorías.
    * `CategoryTest`: Control de catálogo turístico restringido a roles administrativos.
* **Interacción del Usuario:**
    * `UserTest`: Gestión de perfiles, bloqueo de cuentas y carga de avatares.
    * `FavoriteTest` y `ReviewTest`: Validación de interacciones sociales (favoritos y reseñas) solo para usuarios autenticados.
* **Flujos de Negocio:**
    * `PartnerRequestTest`: Ciclo de vida de solicitudes de socios, desde la creación hasta la aprobación/rechazo administrativo.

### 1.3 Ejecución de Pruebas Backend
Para facilitar el despliegue y las pruebas locales, se ha configurado un comando unificado en Composer:
```bash
composer test-db
```
Este comando realiza automáticamente la migración fresca de la base de datos (`migrate:fresh --seed`) y ejecuta la suite completa de PHPUnit.

---

## 2. Pruebas Unitarias y de Componentes (Frontend)

El frontend utiliza un enfoque de pruebas unitarias para asegurar que los componentes de la interfaz de usuario reaccionen correctamente a los estados y las interacciones.

### 2.1 Stack Tecnológico
* **Framework:** Vitest (v4.1.0).
* **Librería de Testing:** React Testing Library.
* **Entorno de DOM:** `jsdom`.
* **Mocks:** Uso exhaustivo de `vitest.mock` para el aislamiento de servicios de API.

### 2.2 Estructura y Configuración
* **Setup Global:** Localizado en `src/setupTests.ts`. Incluye mocks para APIs del navegador no nativas en `jsdom` como `IntersectionObserver` y `matchMedia`.
* **Estrategia de Mocking:** Se interceptan las llamadas a `authService`, `placesService` y `partnerService`, además de simular el contexto de navegación de `react-router-dom` y las traducciones de `LanguageContext`.

### 2.3 Cobertura de Pruebas (111 Casos / 25 Archivos)
1. **Autenticación:** Validación de formularios de login y registro, y redirecciones basadas en roles.
2. **Vistas Administrativas y de Usuario:** Renderizado condicional de dashboards, carga asíncrona en el Home y gestión de reseñas en `PlaceDetail`.
3. **Componentes Compartidos (Common):** Lógica de modales de confirmación, alertas del sistema y accesibilidad.
4. **Layout:** Persistencia de estados en el Header, Footer y contenedores de ruta.

### 2.4 Comandos de Ejecución Frontend
* **Modo Consola:** `npm run test`
* **Modo UI (Interactivo):** `npm run test:ui` (Recomendado para depuración visual).

---

## 3. Estándares de Respuesta y Calidad

Para asegurar la consistencia entre ambos entornos, todas las pruebas deben validar los siguientes códigos de estado HTTP y criterios:

| Código Estado | Escenario de Prueba |
| :--- | :--- |
| **200/201** | **OK / Created**: Operaciones exitosas de lectura y creación. |
| **403** | **Forbidden**: Intento de acceso a recursos sin permisos suficientes (RBAC). |
| **422** | **Unprocessable Entity**: Fallos en la validación de formularios o tipos de datos incorrectos. |
