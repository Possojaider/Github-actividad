# Buenas Prácticas

## Buenas Prácticas de Commits

Los commits deben representar cambios pequeños, claros y relacionados con una única tarea.

### Recomendaciones

- Realizar commits frecuentes.
- Mantener cada commit enfocado en un solo objetivo.
- Escribir mensajes descriptivos.
- Utilizar Conventional Commits.
- Evitar commits con múltiples cambios no relacionados.

### Ejemplos

```text
docs: agregar documentación de instalación
feat: implementar módulo de usuarios
fix: corregir validación de contraseña
```

### Evitar

```text
cambios
actualización
arreglos varios
```

## Buenas Prácticas de Ramas

Las ramas permiten desarrollar funcionalidades sin afectar la rama principal.

### Recomendaciones

- Crear una rama por funcionalidad o tarea.
- Mantener la rama actualizada con la rama principal.
- Utilizar nombres descriptivos.
- Eliminar ramas que ya fueron integradas.

### Ejemplos

```text
feature/readme
feature/modulos
feature/evaluaciones
feature/instalacion
feature/contribucion
```

## Buenas Prácticas de Revisión de Código

La revisión de código ayuda a detectar errores y mantener la calidad del proyecto.

### Recomendaciones

- Revisar la funcionalidad antes de aprobar.
- Verificar la claridad del código y la documentación.
- Confirmar que no existan conflictos.
- Proporcionar comentarios constructivos.
- Aprobar únicamente cambios que cumplan los estándares definidos.

### Aspectos a Revisar

- Legibilidad.
- Organización.
- Consistencia.
- Seguridad.
- Correcto funcionamiento.

## Buenas Prácticas de Sincronización

Mantener el repositorio actualizado evita conflictos innecesarios.

### Recomendaciones

Actualizar la rama principal regularmente:

```bash
git checkout main
git pull origin main
```

Actualizar la rama de trabajo:

```bash
git checkout feature/nombre-rama
git merge main
```

### Beneficios

- Reduce conflictos de integración.
- Mantiene el código actualizado.
- Facilita las revisiones.

## Buenas Prácticas Antes de Integrar Cambios

Antes de crear un Pull Request es importante validar el trabajo realizado.

### Lista de Verificación

- Verificar que los cambios funcionen correctamente.
- Confirmar que no existan errores.
- Revisar la ortografía y documentación.
- Actualizar la rama con los últimos cambios de `main`.
- Resolver conflictos pendientes.
- Ejecutar pruebas disponibles.
- Confirmar que los commits sean descriptivos.
- Revisar los archivos modificados.

### Comandos Útiles

Verificar estado del repositorio:

```bash
git status
```

Ver historial reciente:

```bash
git log --oneline
```

Enviar cambios al repositorio remoto:

```bash
git push origin feature/nombre-rama
```

Aplicar estas buenas prácticas mejora la calidad del proyecto, facilita el trabajo colaborativo y reduce errores durante el desarrollo.
