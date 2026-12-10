# Práctica de Git y GitHub

Primer contacto con el flujo de trabajo de Git: repositorio, ramas, commits, merge y sincronización con GitHub.

## Qué se hizo

1. Crear el repositorio con una estructura inicial (`carpeta-1` a `carpeta-4`).
2. Crear la rama `feature/contacto` y añadir una página de contacto (`contacto/contacto.html`).
3. Subir la rama a GitHub con `git push`.
4. Traer los cambios de `main` a la rama con `git merge main` (fast-forward).

## Comandos practicados

| Comando | Para qué sirve |
|---|---|
| `git switch <rama>` | Cambiar de rama |
| `git commit` | Guardar una modificación con un mensaje |
| `git merge` | Fusionar una rama en otra |
| `git push` | Subir los cambios a GitHub |
| `git pull` | Descargar los cambios y aplicarlos |
| `git fetch` | Actualizar la información del remoto sin aplicar cambios |
| `git log --oneline` | Ver el historial resumido |

## Lo aprendido

- Las ramas permiten trabajar en paralelo sin tocar `main`.
- Los commits dejan constancia de cada modificación.
- `fetch` solo actualiza la información; `pull` además aplica los cambios.
- Un pull request se abre en GitHub, no con un comando de Git.

## Historial

```
77ffec2 imagen logo
f17a6be Añadir página de contacto
01f7687 Crear estructura inicial del proyecto
```
