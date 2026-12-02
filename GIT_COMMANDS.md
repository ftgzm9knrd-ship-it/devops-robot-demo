# Git Commands – Guía de comandos utilizados

Este documento recopila los principales comandos de Git utilizados durante la práctica de DevOps con GitHub Actions.

## 1. Configuración inicial de Git

Configurar el nombre y correo que aparecerán en los commits:

```bash
git config --global user.name "Tu nombre"
git config --global user.email "tu-correo"
```

Consultar la configuración:

```bash
git config --list
```

## 2. Clonar y consultar un repositorio

Clonar un repositorio de GitHub:

```bash
git clone URL_DEL_REPOSITORIO
```

Consultar el estado de los archivos:

```bash
git status
```

Consultar los repositorios remotos configurados:

```bash
git remote -v
```

Descargar los últimos cambios del repositorio remoto:

```bash
git pull
```

Actualizar la rama actual sin crear un commit de merge:

```bash
git pull --ff-only
```

## 3. Añadir y guardar cambios

Añadir un archivo específico al área de preparación:

```bash
git add README.md
```

Añadir varios archivos:

```bash
git add README.md requirements.txt robot.py test_robot.py
```

Añadir todos los archivos modificados y nuevos:

```bash
git add .
```

Guardar los cambios en un commit:

```bash
git commit -m "Descripción del cambio"
```

Consultar los cambios pendientes antes de hacer commit:

```bash
git diff
```

Consultar el historial de commits:

```bash
git log
```

## 4. Subir cambios a GitHub

Subir los cambios de la rama actual:

```bash
git push
```

Subir la rama `main` por primera vez y establecer su seguimiento remoto:

```bash
git push -u origin main
```

Subir una nueva rama por primera vez:

```bash
git push -u origin feature/obstacle-detection
```

## 5. Trabajar con ramas (Branches)

Consultar las ramas locales:

```bash
git branch
```

Crear una rama nueva y cambiarse a ella:

```bash
git switch -c feature/obstacle-detection
```

Cambiar a la rama principal:

```bash
git switch main
```

Crear una rama con otro nombre:

```bash
git switch -c nombre-de-la-rama
```

## 6. Etiquetas (Tags) y versiones

Crear una etiqueta para identificar una versión:

```bash
git tag v1.0.0
```

Consultar las etiquetas existentes:

```bash
git tag
```

Subir una etiqueta específica a GitHub:

```bash
git push origin v1.0.0
```

Las etiquetas pueden utilizarse para activar workflows de GitHub Actions configurados para ejecutarse cuando se publica una versión.

## 7. Flujo habitual de trabajo

Secuencia básica para guardar y subir cambios:

```bash
git status
git add .
git commit -m "Descripción del cambio"
git push
```

## 8. Flujo de trabajo con ramas y Pull Requests

Ejemplo del flujo utilizado para desarrollar una mejora:

```bash
# Crear una rama para la nueva funcionalidad
git switch -c feature/nombre-funcionalidad

# Revisar los cambios
git status

# Añadir los archivos modificados
git add .

# Crear un commit
git commit -m "Improve obstacle detection"

# Subir la rama a GitHub
git push -u origin feature/nombre-funcionalidad
```

Después de subir la rama, se crea un Pull Request desde GitHub para solicitar la integración de los cambios en `main`.

Una vez aprobado y fusionado el Pull Request, se puede actualizar la rama principal:

```bash
git switch main
git pull
```

## 9. Comandos adicionales útiles

Consultar el historial resumido:

```bash
git log --oneline
```

Consultar las diferencias entre los archivos modificados:

```bash
git diff
```

Consultar el estado de los archivos:

```bash
git status
```
