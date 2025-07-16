# Tutorial escencial de GIT

Una guía rápida para comenzar a usar el control de versiones distribuido con Git.  
*(Válido para Windows, macOS y Linux; todos los comandos se ejecutan en la terminal).*

---

## 1. ¿Qué es Git y por qué usarlo?

- Facilita el control de versiones y registra cada cambio en el código, permite volver a cualquier versión anterior, permite el trabajo paralelo con uso de ramas (branches) para aislar funcionalidades o correcciones. Permite la colaboración, sincroniza el trabajo del equipo de desarrollo en repositorios remotos (GitHub, GitLab, etc.).

---

## 2. Instalación

| Sistema  | Comando / Enlace |
|----------|------------------|
| **Windows** | Descarga *Git for Windows* → <https://git-scm.com> |
| **macOS** | `brew install git` **o** `xcode-select --install` |
| **Linux (Debian/Ubuntu)** | `sudo apt-get install git` |
| **Linux (Fedora)** | `sudo dnf install git` |

Comprueba la versión:

```bash
git --version
```

---

## 3. Configuración inicial (una sola vez) Local

```bash
git config --global user.name  "Tu Nombre"
git config --global user.email "tu@email.com"
git config --global core.editor "code --wait"   # Opcional: VS Code
git config --global init.defaultBranch main     # Rama principal “main”
```

> Estos ajustes se guardan en `~/.gitconfig`.

---

## 4. Crear o clonar un repositorio

| Acción | Comando |
|--------|---------|
| Inicializar repositorio nuevo | `git init` |
| Clonar repositorio existente | `git clone <url>` |

```bash
mkdir mi-proyecto && cd mi-proyecto
git init
git clone https://github.com/TalentoFuturo/FundamentosTestingAutomatizado.git
```

---
## 5. Preparar la rama `main` local

Asegura que tu rama principal local esté completamente sincronizada con la versión remota:

```bash
git checkout main
git fetch origin
git reset --hard origin/main
```

## 6. Crear una rama de $feature" (crtacteristica)

Crea y cambia a una nueva rama **descriptiva** para la tarea o incidencia:

```bash
git checkout -b <nombre-rama>
```

Ejemplos:
- `feature/pago-con-tarjeta`
- `bugfix/issue-1061`

## 7. Desarrollar en la rama

Trabaja de forma iterativa. Tras cada avance lógico:

```bash
git status               # Ver archivos modificados
git add <archivo>        # Preparar cambios
git commit -m "Mensaje"  # Registrar la versión
```

## 8. Publicar la rama en remoto

Envía la rama al repositorio central y configúrala como rama de seguimiento:

```bash
git push -u origin <nombre-rama>
```

A partir de aquí basta con `git push` para subir nuevos commits de esa rama.

## 9. Mantener la rama al día con `main`

Sincroniza periódicamente tu rama con la rama principal para mantener un historial lineal:

```bash
git pull 

```

En caso de conflictos, algunos comandos útiles:

```bash
git status                 # Archivos en conflicto
git add <archivo-resuelto> # Marca como resuelto
git rebase --continue      # Continúa el rebase
# O abortar:
git rebase --abort
```

## 10. Crear una Pull Request / Solicitud de Incorporación de Cambios

Una vez terminada la funcionalidad, abre una Pull Request desde tu rama hacia `main` en la plataforma (Bitbucket, GitHub, GitLab).  
Involucra a tu equipo para revisión de código y pruebas.

## 11. Fusionar la rama en `main`

Cuando la revisión esté aprobada y la rama esté libre de conflictos:

```bash
git checkout main
git pull                   # Asegura que main esté actualizado
git pull origin <nombre-rama>   # Fusiona la rama (merge commit por defecto)
git push                   # Publica la nueva versión de main
```


## 12. Limpieza

Una vez fusionada la funcionalidad, elimina la rama local y remota:

```bash
git branch -d <nombre-rama>             # Borra la rama local
git push origin --delete <nombre-rama>  # Borra la rama remota
```

---

## 13. Resolver conflictos

Cuando dos cambios chocan, Git marca el archivo así:

```text
<<<<<<< HEAD
tu versión
=======
versión remota
>>>>>>> rama-remota
```

1. Edita y deja la versión correcta.  
2. `git add <archivo>`  
3. `git commit` (commit de fusión).

---

## 14. Ignorar archivos temporales

Archivo `.gitignore` en la raíz:

```
# Entorno virtual de Python
venv/
# Archivos temporales
*.log
# Binarios/combinados
*.class
```

---

## 15. Etiquetas (tags)

```bash
git tag v1.0.0                 # ligera
git tag -a v1.1.0 -m "Versión estable"  # anotada
git push origin v1.1.0
```

---

## 16. Buenas prácticas

- **Commits pequeños** y Atómicos.  
- Mensajes claros en **imperativo presente** (“Añade validación…”).  
- Ramas con nombres descriptivos (`feature/login`, `bugfix/null-pointer`).  
- Revisar *pull requests* antes de fusionar.  
- Evita `git push --force` en ramas compartidas.

---

## 13. Recursos recomendados

- Documentación oficial: <https://git-scm.com/doc>  
- Documentación Atlassian, en mi opinión la forma más fácil de verlo: https://www.atlassian.com/es/git/tutorials/comparing-workflows/feature-branch-workflow
- Documentacion oficial GitHub: https://docs.github.com/en

---

### Comandos esenciales de un vistazo

### Resumen de comandos clave

| Propósito                                    | Comando                                  |
|----------------------------------------------|------------------------------------------|
| Sincronizar `main`                           | `git fetch origin && git reset --hard origin/main` |
| Crear rama                                   | `git checkout -b <nombre-rama>`          |
| Añadir y confirmar cambios                   | `git add <archivo> && git commit -m ""`  |
| Publicar rama                                | `git push -u origin <nombre-rama>`       |
| Rebase con `main`                            | `git pull --rebase origin main`          |
| Resolver conflicto durante *rebase*          | `git rebase --continue` / `git rebase --abort` |
| Fusionar en `main`                           | `git checkout main && git pull origin <nombre-rama>` |
| Eliminar rama                                | `git branch -d <nombre-rama>` / `git push origin --delete <nombre-rama>` |

---
---

