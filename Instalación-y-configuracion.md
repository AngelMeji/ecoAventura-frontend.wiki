#  Guía de Instalación - Frontend EcoAventura

Siga estos pasos para configurar y ejecutar el entorno de desarrollo del frontend de **EcoAventura**.

---

##  Requisitos Previos

Antes de comenzar, asegúrese de tener instalado:
- **Node.js** (Versión 18 o superior recomendada)
- **npm** (Viene incluido con Node.js) o **yarn**
- **Git**

---

##  Pasos para la Instalación

### 1. Clonar el Repositorio
Abra su terminal y ejecute el siguiente comando:
```bash
git clone https://github.com/TU_USUARIO/ecoAventura-frontend.git
cd ecoAventura-frontend
```

### 2. Instalar Dependencias
Instale todos los paquetes necesarios del proyecto:
```bash
npm install
```

### 3. Configuración de Variables de Entorno
Cree un archivo llamado `.env` en la raíz del proyecto (o edite el existente) y configure la URL de la API:

```env
VITE_API_URL=http://localhost:8000/api
```
*Nota: Asegúrese de que el puerto coincida con la dirección donde corre su backend Laravel.*

### 4. Ejecutar el Proyecto
Inicie el servidor de desarrollo de Vite:
```bash
npm run dev
```
Una vez ejecutado, podrá acceder a la aplicación en `http://localhost:5173` (o el puerto que indique la terminal).

---

##  Comandos Útiles

- `npm run build`: Genera el paquete de producción en la carpeta `dist/`.
- `npm run lint`: Ejecuta el linter para revisar la calidad del código.
- `npm run preview`: Permite previsualizar localmente el build de producción.

---

##  Configuración del Backend

**IMPORTANTE:** Para que el frontend funcione correctamente, debe tener el servidor del backend en funcionamiento. 

>  Las instrucciones detalladas para la instalación y configuración del servidor **Backend (Laravel)** las puedes encontrar en la **Wiki del repositorio de Backend** o en su correspondiente archivo `README.md`.

---
*¡Gracias por contribuir al desarrollo de EcoAventura!* 
