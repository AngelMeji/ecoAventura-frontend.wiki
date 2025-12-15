# Herramientas de monitoreo (Prometheus, Grafana, etc.)

Actualmente, el proyecto **EcoAventura** se ejecuta únicamente en un **entorno local (localhost)**, por lo que **no se han implementado herramientas de monitoreo avanzadas** como Prometheus o Grafana.

Durante la fase de desarrollo, el monitoreo del sistema se realiza de forma básica mediante:
- Logs generados por **Laravel**
- Consola del navegador para el frontend en **React**
- Herramientas de depuración locales

La implementación de herramientas de monitoreo avanzadas se contempla como una mejora futura para entornos de producción.

---

# Qué se monitorea y por qué

En el entorno local, se monitorean los siguientes aspectos:

- **Errores de aplicación**  
  Para detectar fallos en la lógica del backend o errores de ejecución en el frontend.

- **Peticiones a la API**  
  Para validar que los endpoints respondan correctamente y en los tiempos esperados.

- **Autenticación y sesiones**  
  Para verificar el correcto funcionamiento del inicio y cierre de sesión de usuarios.

- **Consola del navegador**  
  Para identificar errores de JavaScript y problemas de consumo de la API.

Este monitoreo permite detectar errores tempranamente durante el desarrollo y mejorar la estabilidad del sistema.

---

# Ejemplos de dashboards o métricas críticas

Debido a que el proyecto se ejecuta en entorno local, **no se cuenta con dashboards visuales ni métricas automatizadas**.

Sin embargo, de forma manual se revisan métricas básicas como:
- Respuesta correcta de los endpoints (HTTP 200, 400, 500)
- Errores registrados en los logs de Laravel
- Correcta carga de componentes en React
- Tiempos de respuesta percibidos en la interfaz

En futuras versiones del proyecto, se evaluará la implementación de dashboards con herramientas como **Prometheus y Grafana** para el monitoreo en tiempo real del sistema.
