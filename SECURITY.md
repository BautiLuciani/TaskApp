# Política de Seguridad

## Reportar Vulnerabilidades

Si descubres una vulnerabilidad de seguridad en TaskApp, **por favor no la reportes públicamente en GitHub Issues**.

En su lugar, envía un email a [bautiluciani@hotmail.com] con:
- Descripción de la vulnerabilidad
- Pasos para reproducirla
- Posible impacto
- Sugerencias de remediación (si las tienes)

Por favor, da al equipo de desarrollo tiempo para:
1. Responder a tu reporte
2. Trabajar en una solución
3. Preparar una versión parcheada
4. Lanzar la actualización de seguridad

## Versiones Soportadas

| Versión | Soporte |
|---------|---------|
| 0.x     | Limitado |

## Seguridad en Dependencias

Este proyecto utiliza `npm audit` para verificar vulnerabilidades en dependencias. Las actualizaciones de seguridad se aplican periódicamente.

## Mejores Prácticas de Seguridad

Al contribuir a TaskApp, por favor:
- No commits de secretos (API keys, tokens, etc.)
- Valida siempre las entradas del usuario
- Mantén las dependencias actualizadas
- Reporta vulnerabilidades responsablemente
