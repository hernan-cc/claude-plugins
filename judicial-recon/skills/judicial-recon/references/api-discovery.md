# API Discovery (Fase 4)

## Capturar network requests

Obtener todos los network requests de las fases anteriores. Excluir recursos estáticos.

## Filtrado

**Incluir:**
- Responses con `content-type: application/json`
- URLs con patrones: `/api/`, `/rest/`, `/services/`, `/ws/`, `/v1/`, `/v2/`
- Requests POST (suelen indicar API)
- Requests XHR/fetch (no navegación directa)

**Excluir:**
- Archivos estáticos: `.js`, `.css`, `.png`, `.jpg`, `.woff`, `.svg`
- Google Analytics, reCAPTCHA, CDN resources
- Requests con status 304 (cached)

## Documentar endpoints

Para cada request relevante:

| # | URL | Método | Params/Body | Response | Content-Type |
|---|-----|--------|-------------|----------|-------------|
| 1 | | GET/POST | | JSON/HTML | |

**Nota**: Algunos backends devuelven `content-type: application/json` pero el body es binario (PDF). Verificar los primeros bytes de la respuesta si algo no parsea como JSON.

## Probar acceso sin sesión

Para cada endpoint, probar con curl sin cookies:

```bash
curl -s "URL_COMPLETA" | head -c 500
```

Clasificar:
- **Público**: responde datos sin autenticación
- **Requiere auth**: responde 401/403 sin cookies
- **Requiere sesión**: funciona con session cookie del browser pero no sin ella

## Si NO hay API

Si todos los requests devuelven HTML (no JSON), el portal no tiene API REST.

Documentar la estructura HTML para scraping futuro:

Para cada sección del expediente:
- **URL pattern**: cómo se forma la URL (ej: `/expediente.php?id={ID}`)
- **Selectores CSS** de los datos clave (ej: `.titulo-causa`, `#tabla-actuaciones tr`)
- **Formularios**: action URL, method, input names
- **Paginación**: cómo funciona (query params, JavaScript, botones)

## Clasificación final

| Resultado | Complejidad | Significado |
|-----------|:-----------:|-------------|
| API pública (sin auth) | BAJA | MCP server directo, como [juscaba-mcp](https://github.com/hernan-cc/juscaba-mcp) |
| API con autenticación | MEDIA | Datos estructurados pero requiere manejo de sesión/tokens |
| Sin API (solo HTML) | ALTA | Scraping con browser automatizado. Selectores pueden cambiar |
