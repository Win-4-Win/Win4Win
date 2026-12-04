---
sessionId: session-261201-123959-2rjf
---

# Requisitos

### Objetivo
Reducir de forma notable la documentación de consulta habitual y hacer evidente cuál es la fuente vigente para cada tema, sin perder decisiones ni contexto útil.

### Alcance
- Revisar `README.md`, `AGENTS.md`, `docs/` y las referencias de documentación en `.github/skills/`.
- Mantener `docs/HISTORICO.md` íntegro y append-only; registrar allí el cambio de organización.
- Resumir los informes de sprint 02 y 03 y trasladar el detalle histórico que aporte contexto a `docs/archivo/`. Archivar también la propuesta del sprint 01, que figura como borrador no iniciado.
- Corregir inconsistencias y referencias obsoletas, incluida la ruta `src/` del `README.md`, sin cambiar decisiones de producto ni el comportamiento de la web o del instalador.

### Resultado esperado
Un punto de entrada breve, documentos operativos concisos, un archivo histórico explícito y enlaces coherentes entre instrucciones, skills e informes.

# Diseño técnico

### Estado actual y problemas observados
- `README.md` presenta el proyecto como aún en planificación y enlaza a `src/`, aunque la web está en la raíz (`index.html`, `styles.css`, `app.js`) y el equipo ha confirmado la validación del paso 3 del sprint 03 en una VM Windows 11. El README del ZIP todavía contiene una afirmación antigua sobre no haberlo ejecutado; los informes deben distinguir esa afirmación de la confirmación posterior del equipo y de la falta de logs adjuntos.
- `docs/GIT.md` tiene 205 líneas e incluye procedimientos, checklist y chuleta con instrucciones repetidas. `docs/sprints/sprint-01.md` es una propuesta marcada como no iniciada.
- `docs/VERSIONADO-SCRIPTS.md` describe `v0.1.0` y rutas que no coinciden con la entrega `v0.1.1`; `docs/VERSIONES.md` vuelve a listar la hoja de ruta.
- `docs/SCRIPTS.md` y `docs/CATALOGO.md` reflejan un estado anterior en varios puntos. `docs/DECISIONES.md` contiene decisiones y propuestas cuya justificación también aparece en el histórico; `docs/NOMBRES.md` conserva largas listas de nombres descartados.
- `AGENTS.md` y las skills `.github/skills/` contienen enlaces directos a documentos, así que cualquier reorganización debe actualizar esas referencias.

### Decisiones y organización propuesta
- Mantener una fuente vigente por tema: `README.md` como entrada; `AGENTS.md` como reglas esenciales para colaboradores/agentes, incluido el flujo Git; `DECISIONES.md` para el estado de decisiones; `CATALOGO.md` para el catálogo; `SCRIPTS.md` para el estado y las limitaciones actuales; `VERSIONES.md` para hoja de ruta y resúmenes de releases. El nombre elegido se indica en `README.md` y `AGENTS.md`; las propuestas se conservan en el archivo.
- Integrar en `VERSIONES.md` los resúmenes de releases que sigan siendo útiles y trasladar la versión detallada y desactualizada de `VERSIONADO-SCRIPTS.md` a `docs/archivo/`.
- Conservar las propuestas de nombres descartadas en `docs/archivo/`. Mantener `sprint-02.md` y `sprint-03.md` como resúmenes de objetivo, resultado, validación y pendientes; archivar el detalle histórico que se recorte. Trasladar `sprint-01.md` al archivo, identificándolo como planificación propuesta no iniciada.
- Dejar `HISTORICO.md` sin reescritura ni eliminación de entradas antiguas; añadir una entrada nueva que explique la reorganización.
- Actualizar los enlaces en `README.md`, `AGENTS.md` y `.github/skills/` para que apunten a las fuentes vigentes o a su archivo.

### Estructura de archivos prevista
- Conservar y simplificar: `README.md`, `AGENTS.md`, `docs/DECISIONES.md`, `docs/HISTORICO.md`, `docs/CATALOGO.md`, `docs/SCRIPTS.md`, `docs/VERSIONES.md` y los resúmenes `docs/sprints/sprint-02.md` y `docs/sprints/sprint-03.md`. Retirar el contenido de consulta habitual de `docs/GIT.md` y `docs/NOMBRES.md`, dejando solo punteros breves para conservar los enlaces de `HISTORICO.md`; trasladar las reglas esenciales de Git a `AGENTS.md` y mantener las propuestas de nombres en `docs/archivo/`.
- Crear `docs/archivo/` para el borrador del sprint 01, las propuestas de nombres descartadas, el detalle retirado de los informes y la documentación de versionado sustituida; incluir un índice corto que explique qué se archiva y dónde.
- No modificar `index.html`, `styles.css`, `app.js` ni los scripts de instalación.

# Validación

### Comprobaciones
- Revisar que todos los enlaces relativos de Markdown sigan resolviendo después de los movimientos y que `README.md`, `AGENTS.md` y las skills apunten a documentos vigentes.
- Comprobar que cada tema tenga una fuente principal clara y que la hoja de ruta y los resúmenes de releases no estén duplicados en documentos activos.
- Confirmar que no se hayan eliminado entradas de `docs/HISTORICO.md` y que las fechas, el estado del sprint 03 y la falta de evidencia técnica adjunta estén descritos sin contradicción.
- Ejecutar `git diff --check` y revisar el estado final de los archivos afectados; no hay una suite automatizada aplicable a esta tarea documental.

# Delivery Steps

### ✓ Step 1: Archivar borradores y detalle histórico redundante
Los documentos retirados de la consulta habitual quedan preservados y localizables bajo `docs/archivo/`.
- Crear un índice de archivo que explique el propósito de los documentos conservados allí.
- Trasladar `docs/sprints/sprint-01.md` como propuesta no iniciada y conservar allí las propuestas de nombres descartadas.
- Preservar el detalle de `docs/VERSIONADO-SCRIPTS.md` y el material de sprint que se resuma, con enlaces desde los documentos vigentes.

### ✓ Step 2: Consolidar las fuentes vigentes del proyecto
Cada tema de consulta habitual tiene una fuente breve, actual y coherente con los archivos del proyecto.
- Simplificar `README.md` como punto de entrada y actualizar las rutas y el estado del proyecto.
- Reducir `AGENTS.md` a reglas vigentes y enlaces, manteniendo las obligaciones de seguridad, documentación y colaboración.
- Actualizar `docs/SCRIPTS.md`, `docs/CATALOGO.md` y `docs/DECISIONES.md` sin alterar decisiones ni alcance funcional.
- Integrar en `docs/VERSIONES.md` la hoja de ruta y los resúmenes de releases útiles; retirar el contenido de `docs/GIT.md` y `docs/NOMBRES.md` y sustituirlo por punteros mínimos, incorporando en `AGENTS.md` las reglas esenciales de Git y el nombre elegido.
- Alinear las afirmaciones sobre la VM con la confirmación del equipo e indicar que no se han adjuntado logs/resultados detallados.

### ✓ Step 3: Resumir sprints y alinear navegación documental
Los sprints 02 y 03 quedan como informes breves, y todas las referencias conducen a la documentación vigente o archivada.
- Condensar `docs/sprints/sprint-02.md` y `docs/sprints/sprint-03.md` a objetivo, entregables, estado de validación, pendientes y enlaces al detalle archivado.
- Corregir referencias en `README.md`, `AGENTS.md` y las skills afectadas de `.github/skills/`.
- Añadir una nueva entrada en `docs/HISTORICO.md` para registrar la reorganización, sin modificar entradas anteriores.
- Verificar enlaces relativos, ausencia de afirmaciones contradictorias, `git diff --check` y el conjunto final de archivos.