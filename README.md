# 📁 Repositorio de Proyectos Personales

Repositorio centralizado para gestionar y trabajar en múltiples proyectos personales desde cualquier lugar.

## 📂 Estructura del repositorio

```
master/
├── projects/          # Proyectos individuales (uno por carpeta)
│   ├── proyecto-1/
│   ├── proyecto-2/
│   └── ...
├── docs/              # Documentación general y notas compartidas
├── scripts/           # Scripts de utilidad compartidos entre proyectos
└── README.md
```

## 🚀 Empezar a trabajar desde un nuevo lugar

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/DavidChi07/master.git
   cd master
   ```

2. **Asegúrate de tener la versión más reciente:**
   ```bash
   git pull origin main
   ```

3. **Trabaja en tu proyecto:**
   ```bash
   cd projects/<nombre-del-proyecto>
   ```

4. **Guarda y sube tus cambios:**
   ```bash
   git add .
   git commit -m "descripción de los cambios"
   git push origin main
   ```

## ➕ Añadir un nuevo proyecto

1. Crea una carpeta dentro de `projects/` con el nombre del proyecto:
   ```bash
   mkdir projects/mi-nuevo-proyecto
   ```
2. Añade un `README.md` dentro de la carpeta describiendo el proyecto.
3. Haz commit e incluye el proyecto en este README si lo deseas.

## 📋 Proyectos actuales

| Proyecto | Descripción | Estado |
|----------|-------------|--------|
| _(sin proyectos todavía)_ | — | — |

## 🛠️ Scripts de utilidad

Los scripts compartidos se encuentran en la carpeta `scripts/`. Consulta [`scripts/README.md`](scripts/README.md) para más detalles.

## 📝 Notas

- Consulta [`CONTRIBUTING.md`](CONTRIBUTING.md) para conocer el flujo de trabajo recomendado.
- Usa `.gitignore` para evitar subir archivos innecesarios (dependencias, builds, etc.).
