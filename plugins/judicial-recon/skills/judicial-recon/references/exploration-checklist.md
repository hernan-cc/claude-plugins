# Checklist de Exploración (Fase 3)

## 3.1 — Reconocimiento del dashboard

Tomar snapshot del dashboard/home. Registrar:

- **Menú principal**: secciones disponibles (Expedientes, Consultas, Notificaciones, Mis Causas, etc.)
- **Buscador**: campos de búsqueda, parámetros aceptados (nombre, número de causa, CUIJ, fecha)
- **Navegación**: sidebar, tabs, breadcrumbs

## 3.2 — Búsqueda de prueba

Pedir al usuario un nombre o número de expediente conocido. Ejecutar búsqueda. Registrar:

- Cantidad de resultados
- Datos de cada resultado (nombre, número, fuero, estado, fecha)
- Paginación (sí/no, tipo)
- Filtros disponibles (tipo, fecha, fuero)

## 3.3 — Exploración de expediente

Navegar a un resultado concreto. Recorrer todas las secciones/tabs.

Para cada sección encontrada, completar:

| Sección | URL | Datos visibles | ¿Paginado? | ¿Tiene adjuntos? |
|---------|-----|---------------|------------|-----------------|
| Carátula/Encabezado | | CUIJ, título, estado, fecha | | |
| Partes | | Nombres, roles, abogados, domicilios | | |
| Actuaciones/Movimientos | | Fecha, tipo, firmante, descripción | | |
| Adjuntos/PDFs | | Nombre archivo, fecha, tamaño | | |
| Notificaciones/Cédulas | | Fecha, destinatario, estado | | |
| Causas relacionadas | | Número, vínculo | | |
| Sentencia | | Existe o no | | |

No todas las secciones van a existir en todos los portales. Registrar solo lo encontrado.

## 3.4 — Descarga de PDF

Si se encontraron adjuntos:
1. Intentar descargar uno
2. Registrar: ¿descarga directa? ¿abre en nueva pestaña? ¿falla? ¿requiere sesión?
