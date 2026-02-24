# Contribuyendo a TaskApp

¡Gracias por tu interés en contribuir a TaskApp! Este documento proporciona directrices y flujos de trabajo para la contribución.

## Cómo Contribuir

### Reportar Bugs

1. Antes de crear un reporte de error, verifica la lista de issues
2. Si no encuentras un issue, crea uno nuevo con el siguiente contenido:
   - Título claro y descriptivo
   - Descripción exacta del problema
   - Pasos para reproducir
   - Comportamiento observado
   - Comportamiento esperado
   - Screenshots si es aplicable
   - Tu entorno (Node version, OS, etc.)

### Sugerir Mejoras

1. Usa un título claro y descriptivo
2. Proporciona una descripción clara de la mejora
3. Enumera ejemplos de cómo trabajaría
4. Menciona alternativas que has considerado

### Pull Requests

1. Fork el repositorio
2. Crea una rama desde `main` (`git checkout -b feature/feature-name`)
3. Haz tus cambios
4. Ejecuta tests y linter (`npm run lint`)
5. Haz commit de tus cambios (`git commit -m 'Add some feature'`)
6. Push a tu rama (`git push origin feature/feature-name`)
7. Abre un Pull Request

## Estándares de Código

- Usa TypeScript para tipos estáticos
- Sigue las reglas de ESLint del proyecto
- Crea componentes funcionales con hooks
- Usa nombres descriptivos para variables y funciones
- Añade comentarios para código complejo

## Configuración del Entorno de Desarrollo

```bash
# Instala dependencias
npm install

# Inicia el servidor de desarrollo
npm run dev

# Ejecuta el linter
npm run lint

# Construye para producción
npm run build
```

## Código de Conducta

Por favor sé respetuoso con los demás contribuyentes. No se tolerarán comportamientos abusivos.

---

¡Gracias por contribuir! 🎉
