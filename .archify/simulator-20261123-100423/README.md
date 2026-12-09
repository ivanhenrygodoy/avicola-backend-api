# Documentación del Simulador Visual Interactivo de Arquitectura

Este simulador visual reproduce la arquitectura completa y los recorridos de flujo de información documentados en `ai-assistant-architecture-design.md` para el Asistente de IA Empresarial (Harness de Control).

## Ubicación del Simulador
- **Archivo Autónomo:** [asistente-ia-simulator.html](file:///c:/Users/Usuario/Documents/Herramientas/Proyects-IA/.archify/simulator-20261123-100423/asistente-ia-simulator.html)

## Características Implementadas
1. **Estilo Visual Moderno Cloud/Enterprise:**
   - Fondo oscuro azul marino (`#070b14`).
   - Cuadrícula técnica sutil y contenedores delimitados por dominios funcionales (bordes discontinuos).
   - Bloques modulares con codificación cromática semántica:
     - 🔴 **Rojo:** Seguridad e identidad (Sanctum, Inyector Anti-IDOR).
     - 🔵 **Cian:** Frontend e interacción (Usuario, Widget, Drawer, Mensajes).
     - 🟢 **Verde:** Backend y orquestador (Controlador HTTP, AsistenteOrquestadorService, PromptComposer, ToolRegistry).
     - 🟠 **Naranja:** Pipeline de Guardrails (Entrada, Tool, Loop, Salida).
     - 🟡 **Amarillo:** Modelos de IA externos (Gemini/OpenAI, text-embedding-004).
     - 🟨 **Ámbar:** Herramientas de dominio (`consultar_inventario_aves`, `consultar_manuales_tecnicos`).
     - 🟣 **Morado:** Persistencia (PostgreSQL, mnt_conversaciones, mnt_mensajes, pgvector HNSW).
     - 🔮 **Índigo:** Observabilidad & Benchmark (Extractor Fail-Safe, Bitácora privada, Dashboard).

2. **Simulación de Recorridos Dinámicos con Partículas:**
   - Animación de partículas sobre las rutas Bézier entre componentes.
   - Enfoque visual concentrado en el componente activo (pulsación suave).
   - Atenuación de componentes no participantes en la etapa activa.

3. **Los 7 Escenarios Requeridos:**
   - **Escenario 1:** Consulta Normal al Asistente (Zero-Hallucination, Fast-Path y Flujo Directo).
   - **Escenario 2:** Consulta con Function Calling (Control Harness, Validación de Argumentos y Payloads Compactos).
   - **Escenario 3:** Consulta RAG Híbrida (Vectorización 768d en `pgvector`, Búsqueda Léxica `tsvector` + `GIN`, Fusión `RrfFusionService` y Atribución de Citas/Benchmark).
   - **Escenario 4:** Bloqueo por Guardrails (Prompt Injection, mitigación inmediata en Fase 1 consumiendo 0 tokens).
   - **Escenario 5:** Gestión de Conversaciones (UUID del servidor, verificación de propiedad Anti-IDOR y titulación asíncrona).
   - **Escenario 6:** Observabilidad & Benchmark (Extractor Fail-Safe, Seudonimización HMAC-SHA256 y Métricas P90).
   - **Escenario 7:** Arquitectura de Frontend (Vue 3, Store reactivo, HistorialDrawer y prevención XSS).

4. **Controles de Reproducción y Navegación:**
   - Controles: **Play / Pause**, **Paso Siguiente (⏭)**, **Paso Anterior (⏮)**, **Reiniciar (🔄)**.
   - Selector de velocidad dinámica: **1x**, **1.5x**, **2x**.
   - Barra de progreso interactiva (Seekable timeline).
   - Zoom interactivo (+, -, 100%, Auto-Fit) y desplazamiento arrastrable (*Pan & Zoom*).

5. **Panel Contextual de Inspección:**
   - Muestra para cada paso: Identificación, Responsabilidad arquitectónica, Acción actual, Entrada recibida, Salida producida y Siguiente componente.
   - Al hacer clic sobre cualquier componente, muestra su ficha técnica completa de arquitectura.

## Cómo Modificar o Extender
Para añadir un nuevo escenario o componente, edita directamente [asistente-ia-simulator.html](file:///c:/Users/Usuario/Documents/Herramientas/Proyects-IA/.archify/simulator-20261123-100423/asistente-ia-simulator.html):
- **Añadir componentes:** Modifica el objeto `NODES` con su posición `(x, y)` y propiedades técnicas.
- **Añadir conexiones:** Modifica el array `LINKS` con los identificadores `{ from, to, label }`.
- **Añadir nuevos pasos o historias:** Modifica el diccionario `SCENARIOS` añadiendo una nueva clave con su secuencia de `steps`.
