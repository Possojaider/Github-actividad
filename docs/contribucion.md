# Guía de Contribución

## Cómo Crear una Rama de Trabajo

Antes de realizar cualquier cambio, cada colaborador debe crear una rama independiente a partir de la rama principal.

```bash
git checkout main
git pull origin main
git checkout -b feature/nombre-funcionalidad
```

Ejemplo:

```bash
git checkout -b feature/modulos
```

## Cómo Nombrar Ramas

Se recomienda utilizar nombres descriptivos siguiendo una estructura estándar.

### Formato

```text
feature/nombre-funcionalidad
```

### Ejemplos

```text
feature/readme
feature/modulos
feature/evaluaciones
feature/instalacion
feature/contribucion
```

Para correcciones:

```text
fix/error-login
fix/correccion-documentacion
```

## Cómo Escribir Mensajes de Commit

Los commits deben ser claros y seguir la convención de Conventional Commits.

### Estructura

```text
tipo: descripción breve
```

### Ejemplos

```text
docs: crear documentación general del proyecto
docs: documentar módulos del LMS
docs: agregar guía de instalación
fix: corregir error en autenticación
feat: agregar módulo de reportes
```

### Realizar Commit

```bash
git add .
git commit -m "docs: documentar módulos del LMS"
```

## Cómo Crear un Pull Request

Después de subir los cambios al repositorio remoto:

```bash
git push origin feature/nombre-rama
```

Pasos:

1. Ingresar al repositorio en GitHub.
2. Seleccionar la opción **Compare & Pull Request**.
3. Verificar que la rama destino sea `main`.
4. Agregar un título descriptivo.
5. Escribir una breve descripción de los cambios realizados.
6. Crear el Pull Request.

## Cómo Solicitar Revisión

Una vez creado el Pull Request:

1. Seleccionar la sección **Reviewers**.
2. Elegir uno o más compañeros o responsables del proyecto.
3. Esperar la revisión y comentarios.
4. Realizar ajustes si son solicitados.
5. Actualizar el Pull Request con nuevos commits.

## Cómo Actuar Ante Conflictos

Los conflictos pueden ocurrir cuando varios colaboradores modifican las mismas líneas de un archivo.

### Actualizar la rama

```bash
git checkout main
git pull origin main
git checkout nombre-rama
git merge main
```

### Resolver conflictos

1. Abrir los archivos marcados con conflicto.
2. Revisar las secciones señaladas por Git.
3. Elegir o combinar los cambios necesarios.
4. Guardar los archivos corregidos.

### Confirmar la resolución

```bash
git add .
git commit -m "fix: resolver conflictos de fusión"
git push origin nombre-rama
```

Seguir estas prácticas garantiza una colaboración ordenada, trazable y eficiente dentro del proyecto.
