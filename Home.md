# API Reference

Bienvenido a la documentación de la API REST de DevToolsHub. Esta API permite gestionar herramientas de desarrollo y sus categorías.

## Base URL

```
http://localhost:4001/api
```

## Formato de Respuesta

Todas las respuestas se devuelven en formato JSON.

## Códigos de Estado HTTP

| Código | Descripción |
|--------|--------------|
| 200 | OK - Solicitud exitosa |
| 201 | Created - Recurso creado exitosamente |
| 400 | Bad Request - Datos inválidos o faltantes |
| 404 | Not Found - Recurso no encontrado |
| 500 | Internal Server Error - Error del servidor |

## Estructura de Respuesta

### Éxito
```json
{
  "data": { ... }
}
```

### Error
```json
{
  "error": "Mensaje de error"
}
```

## Recursos

- **[Tools API](Tools-API)** - Endpoints para gestionar herramientas
- **[Categories API](Categories-API)** - Endpoints para gestionar categorías
