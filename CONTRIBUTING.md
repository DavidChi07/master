# 🤝 Flujo de trabajo recomendado

Guía para trabajar en este repositorio desde distintos dispositivos o lugares.

## Reglas generales

1. **Siempre haz `git pull` antes de empezar** a trabajar para tener la última versión.
2. **Haz commits pequeños y descriptivos** – un commit por cambio lógico.
3. **Nunca subas secretos** – usa `.env` (ya está en `.gitignore`) para credenciales.
4. **Una carpeta, un proyecto** – mantén cada proyecto aislado en `projects/<nombre>/`.

## Flujo diario

```bash
# 1. Obtener cambios remotos
git pull origin main

# 2. Trabajar...

# 3. Revisar qué cambió
git status
git diff

# 4. Preparar el commit
git add .

# 5. Hacer commit con mensaje descriptivo
git commit -m "feat(proyecto-x): descripción breve del cambio"

# 6. Subir al repositorio remoto
git push origin main
```

## Convención de mensajes de commit

Usa el prefijo que corresponda:

| Prefijo | Cuándo usarlo |
|---------|---------------|
| `feat`  | Nueva funcionalidad |
| `fix`   | Corrección de bug |
| `docs`  | Cambios en documentación |
| `chore` | Tareas de mantenimiento (dependencias, configs) |
| `refactor` | Refactorización sin cambio de comportamiento |

Ejemplo: `feat(api-rest): agregar endpoint de login`

## Ramas (opcional)

Si un proyecto crece y necesitas ramas:

```bash
# Crear y cambiar a una rama nueva
git checkout -b feature/nueva-funcionalidad

# Subir la rama
git push origin feature/nueva-funcionalidad

# Al terminar, fusionar con main
git checkout main
git merge feature/nueva-funcionalidad
git push origin main
```
