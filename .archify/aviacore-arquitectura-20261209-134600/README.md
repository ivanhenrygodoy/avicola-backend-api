# Arquitectura AviaCore & Búsqueda Híbrida RAG (Paquete Archify)

- **Entregable publicado en `docs/`:** [`docs/architecture-archify.html`](../../docs/architecture-archify.html)
- **Diagrama nativo en paquete:** [`architecture-archify.html`](./architecture-archify.html)
- **Fuente editable IR:** [`candidate.json`](./candidate.json)
- **Revisión anclada (`HEAD`):** `da4112577ed645fabfbe3b6bcbb4c542bfb9129d`

## Regenerar en otra máquina

Si un desarrollador instala la skill `archify` localmente (requiere Node.js y Chrome/Chromium), puede editar `candidate.json` y recompilar desde la raíz de `avicola-backend-api`:

```bash
node <ruta-a-archify>/bin/archify.mjs finalize architecture .archify/aviacore-arquitectura-20261209-134600/candidate.json .archify/aviacore-arquitectura-20261209-134600/architecture-archify.html --repo-root . --quality showcase --json
```
