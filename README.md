# claude-plugins

Plugin marketplace for Claude Code with legal AI tools for Argentine lawyers.

## Instalación

```
/plugin marketplace add hernan-cc/claude-plugins
```

## Plugins disponibles

| Plugin | Tipo | Descripción |
|--------|------|-------------|
| `saij` | MCP Server | Buscar fallos, legislación, sumarios y doctrina en [SAIJ](https://github.com/hernan-cc/saij-mcp) |
| `juscaba` | MCP Server | Consultar expedientes, actuaciones, partes y PDFs de [JusCABA](https://github.com/hernan-cc/juscaba-mcp) (CABA) |
| `judicial-recon` | Skill | Explorar y mapear cualquier portal judicial con browser. [Reporte de viabilidad automático](https://github.com/hernan-cc/judicial-recon) |

### Instalar un plugin

```
/plugin install saij@hernan-cc
/plugin install juscaba@hernan-cc
/plugin install judicial-recon@hernan-cc
```

## Requisitos

- [uv](https://docs.astral.sh/uv/getting-started/installation/) (para MCP servers: `saij`, `juscaba`)
- Browser automation (para `judicial-recon`: Playwright MCP o similar)

## Licencia

MIT
