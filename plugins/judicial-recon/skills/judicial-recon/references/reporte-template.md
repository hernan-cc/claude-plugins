# Reporte de Viabilidad — [Nombre del Portal]

**Fecha**: [YYYY-MM-DD]
**Jurisdicción**: [jurisdicción]
**URL**: [url del portal]
**Explorado por**: [nombre del usuario] con [nombre del agente/modelo]

---

## Resumen Ejecutivo

[2-3 oraciones: qué se encontró, qué tan viable es automatizar consultas, y la recomendación principal.]

## Acceso al Portal

| Aspecto | Detalle |
|---------|---------|
| **Tipo** | Público / Requiere credenciales |
| **URL de login** | [url o N/A] |
| **CAPTCHA** | Sí (tipo) / No |
| **Tecnología** | [Angular, React, JSP, PHP, etc.] |

## API Descubierta

<!-- Si se encontraron endpoints: -->

| # | Endpoint | Método | Descripción | Público |
|---|----------|--------|-------------|---------|
| 1 | ... | GET/POST | ... | Sí/No |

<!-- Si NO se encontró API: -->

> No se detectaron endpoints REST. El portal sirve HTML renderizado server-side. La integración requiere scraping con browser automatizado.

## Datos Disponibles

| Dato | Disponible | Método | Notas |
|------|:----------:|--------|-------|
| Búsqueda por nombre | ✅ / ❌ | API / Scraping | |
| Carátula / encabezado | ✅ / ❌ | API / Scraping | |
| Partes (actores, demandados) | ✅ / ❌ | API / Scraping | |
| Actuaciones / movimientos | ✅ / ❌ | API / Scraping | |
| Adjuntos / PDFs | ✅ / ❌ | API / Scraping | |
| Notificaciones / cédulas | ✅ / ❌ | API / Scraping | |
| Sentencias | ✅ / ❌ | API / Scraping | |
| Causas relacionadas | ✅ / ❌ | API / Scraping | |

## Complejidad Estimada

**[BAJA / MEDIA / ALTA]**

| Nivel | Significado |
|-------|-------------|
| **BAJA** | API pública sin autenticación. Se puede construir un servidor MCP en un día. Ejemplo: [JusCABA](https://github.com/hernan-cc/juscaba-mcp). |
| **MEDIA** | API con autenticación. Datos estructurados (JSON) pero requiere manejo de sesión/tokens. |
| **ALTA** | Sin API, solo HTML. Requiere scraping con browser automatizado. Selectores CSS pueden cambiar con actualizaciones del portal. |

## Endpoints / Selectores Detallados

<!-- Si complejidad BAJA o MEDIA — detallar cada endpoint: -->

### [Nombre del endpoint]
- **URL**: `GET /api/...`
- **Params**: `id` (integer)
- **Response**: JSON con campos: ...
- **Público**: Sí/No
- **Notas**: ...

<!-- Si complejidad ALTA — detallar selectores CSS: -->

### [Nombre de la sección]
- **URL pattern**: `/expediente.php?id={ID}`
- **Selector del título**: `.titulo-causa`
- **Selector de la tabla**: `#tabla-actuaciones tr`
- **Paginación**: `?page={N}` en query string
- **Notas**: ...

## Próximos Pasos Recomendados

### Si complejidad BAJA (API pública):
1. Crear un servidor MCP siguiendo el patrón de [juscaba-mcp](https://github.com/hernan-cc/juscaba-mcp)
2. Mapear cada endpoint a una herramienta MCP (1 tool = 1 endpoint)
3. Publicar en GitHub y PyPI para que otros abogados de la jurisdicción lo usen

### Si complejidad MEDIA (API con auth):
1. Implementar login programático o session forwarding
2. Crear servidor MCP con manejo de autenticación
3. Testear renovación automática de sesión

### Si complejidad ALTA (scraping):
1. Configurar Playwright con perfil persistente de browser
2. Implementar navegación automatizada para cada tipo de consulta
3. Considerar daemon/servicio que mantenga la sesión abierta
4. Planificar mantenimiento: los selectores CSS cambian cuando actualizan el portal

---

*Generado con [judicial-recon](https://github.com/hernan-cc/judicial-recon)*
