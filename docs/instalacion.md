# Guía de Instalación

## Requisitos del Entorno

Antes de ejecutar el sistema LMS, asegúrese de tener instaladas las siguientes herramientas:

- Git
- Node.js (versión 18 o superior)
- npm o yarn
- Motor de base de datos MySQL
- Visual Studio Code
- Navegador web actualizado

### Verificar instalaciones

```bash
git --version
node --version
npm --version
mysql --version
```

## Base de Datos

El sistema utiliza una base de datos relacional para almacenar la información académica.

### Crear la base de datos

```sql
CREATE DATABASE lms_db;
```

### Configuración básica

- Nombre de la base de datos: `lms_db`
- Usuario: `root`
- Contraseña: configurada por el administrador
- Puerto: `3306`

## Variables de Entorno

Crear un archivo `.env` en la raíz del proyecto.

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=lms_db
DB_USER=root
DB_PASSWORD=password

APP_PORT=3000
NODE_ENV=development
```

## Ejecución Local

### Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd lms
```

### Instalar dependencias

```bash
npm install
```

### Iniciar la aplicación

```bash
npm start
```

O en modo desarrollo:

```bash
npm run dev
```

La aplicación estará disponible en:

```text
http://localhost:3000
```

## Verificación Inicial del Sistema

Después de iniciar la aplicación, verificar los siguientes puntos:

1. La aplicación carga correctamente en el navegador.
2. La conexión con la base de datos es exitosa.
3. Los módulos principales se muestran sin errores.
4. El inicio de sesión funciona correctamente.
5. Los registros se almacenan en la base de datos.

### Prueba rápida

- Abrir la URL local.
- Iniciar sesión con un usuario de prueba.
- Acceder al módulo de cursos.
- Verificar que los datos se cargan correctamente.

Si todas las verificaciones son exitosas, el sistema está listo para su uso.
