# AGENTS.md

Reglas esenciales para agentes y colaboradores. Proyecto final de DAW: **Win4Win**, organización de GitHub **Win-4-Win**.

## Proyecto y alcance

- La web estática sirve instaladores y configuraciones predefinidos y versionados; no genera scripts al vuelo. La fuente web está en la raíz (`index.html`, `styles.css`, `app.js`) y la distribución, en `scripts/`.
- Visión por fases: instalar programas y configuración básica; automatizar la puesta a punto; permitir elegir programas y ajustes desde la web. Windows Update y los drivers quedan fuera del alcance de los scripts.
- El estado de las entregas y la ruta prevista están en los [informes de sprint](docs/sprints/sprint-02.md) y [VERSIONES.md](docs/VERSIONES.md). El equipo confirma la validación del paso 3 del sprint 03 en una VM Windows 11; no hay logs ni resultados detallados adjuntos.

## Trabajo y Git

- Trabajar en ramas y mediante Pull Requests; nunca hacer commit ni push directamente a `main` o `dev`.
- Crear ramas descriptivas (`feat/`, `fix/`, `doc/`, `chore/`, `refactor/`, `test/`, `perf/`). Integrar trabajo en `dev` mediante PR; integrar `dev` en `main` mediante PR al preparar una entrega.
- Usar commits atómicos con Conventional Commits en inglés. Aplicar pruebas pertinentes y pedir revisión antes de integrar.
- Antes de cualquier operación de Git que cambie el repositorio, el índice, el historial o el remoto, pedir permiso explícito. Las consultas de solo lectura están permitidas.

## Documentación

- `docs/archivo/HISTORICO.md` es append-only (histórico completo): añadir arriba una entrada fechada `AAAA-MM-DD` al cerrar un hito, decisión o cambio relevante; no reescribir ni borrar entradas anteriores.
- `docs/archivo/HISTORICO-RESUMEN.md` es el resumen visual rápido; actualizar desde el histórico completo.
- `docs/archivo/DECISIONES.md` contiene el estado vigente de todas las decisiones (cerradas, abiertas, propuestas).
- `docs/archivo/SCRIPT-HOJA-RUTA.md` contiene la hoja de ruta propuesta, versión actual, histórico de versiones y normas de versionado SemVer.
- `docs/archivo/` contiene material histórico y referencia.
- Mantener el catálogo en `docs/CATALOGO.md` y el estado del instalador en `docs/SCRIPT.md` (guía actual) y `docs/SCRIPT-CHANGELOG.md` (historial de cambios).
- Cada sprint tiene un informe breve en `docs/sprints/sprint-[N].md` que sigue la estructura: cabecera (estado, periodo, responsables, horas), objetivo, historias (estado + resultado + evidencia), validación/cierre y referencias. Usar `docs/sprints/PLANTILLA_SPRINT.md` para nuevos sprints.
- Documentación y comunicación del proyecto en español. No introducir dependencias sin documentar la decisión.

## Colaboración, seguridad y licencias

- Preguntar antes de asumir requisitos ambiguos o decisiones de diseño. Explicar propuestas con claridad y nivel adecuado para un equipo de FP; no interrumpir cuando la petición sea clara.
- Usar las skills del proyecto en `.github/skills/` cuando apliquen. Para cambios no triviales de HTML, CSS o JavaScript del navegador, seguir [Modern Web Guidance](.agents/skills/modern-web-guidance/SKILL.md) y las [instrucciones front-end](.github/instructions/frontend.instructions.md).
- Los scripts pueden requerir privilegios de administrador: deben ser revisables, idempotentes, registrar logs, no contener secretos y descargar software de fuentes oficiales (preferir `winget`), verificando integridad cuando sea posible. No ejecutarlos en equipos que no se controlan.
- No subir datos personales ni binarios de programas. Excepción acordada: los ZIP versionados `scripts/download/Win4Win-vX.Y.Z.zip`, con los scripts distribuibles y su README, sin datos personales ni binarios auxiliares.
- No incluir activadores ni cracks. Respetar licencias legítimas, gratuitas u open source.
