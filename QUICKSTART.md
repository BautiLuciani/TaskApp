# Guía de Inicio Rápido

¡Bienvenido a TaskApp! Esta guía te ayudará a configurar el proyecto en tu máquina local en minutos.

## Prerequisitos

- [Node.js](https://nodejs.org/) v18+ instalado
- Git instalado
- Tu editor favorito (VS Code recomendado)

## Instalación en 3 Pasos

### 1. Clonar el repositorio

```bash
git clone https://github.com/BautiLuciani/TaskApp.git
cd TaskApp
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Iniciar el servidor de desarrollo

```bash
npm run dev
```

¡Listo! La aplicación estará disponible en `http://localhost:5173` 🎉

## Primeros Pasos

### Agregar una nueva tarea

1. Escribe el nombre de la tarea en el campo de entrada
2. Presiona Enter o haz clic en el botón "+"

### Marcar como completada

1. Haz clic en el checkbox al lado de la tarea

### Eliminar una tarea

1. Haz clic en el icono de papelera (🗑️)

## Comandos Útiles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Inicia servidor de desarrollo con HMR |
| `npm run build` | Compila para producción |
| `npm run lint` | Revisa el código con ESLint |
| `npm run preview` | Vista previa del build de producción |

## Estructura del Proyecto

```
TaskApp/
├── src/
│   ├── components/        # Componentes React reutilizables
│   │   └── ui/           # Componentes base de UI
│   ├── reducer/          # Lógica de estado con useReducer
│   ├── lib/              # Funciones utilitarias
│   ├── TaskApp.tsx       # Componente principal
│   ├── main.tsx          # Punto de entrada
│   └── index.css         # Estilos globales
├── public/               # Archivos estáticos
├── README.md             # Documentación del proyecto
├── CONTRIBUTING.md       # Guía de contribuciones
└── package.json          # Dependencias del proyecto
```

## Recursos Útiles

- [Documentación de React](https://react.dev)
- [Documentación de TypeScript](https://www.typescriptlang.org/docs/)
- [Documentación de Vite](https://vitejs.dev)
- [Documentación de TailwindCSS](https://tailwindcss.com/docs)
- [Documentación de Radix UI](https://www.radix-ui.com/docs/primitives)

## ¿Necesitas Ayuda?

- Lee el [README.md](README.md) para más información
- Revisa [CONTRIBUTING.md](CONTRIBUTING.md) si quieres contribuir
- Abre un [issue](https://github.com/BautiLuciani/TaskApp/issues) si encuentras un problema

---

¡Happy coding! 🚀
