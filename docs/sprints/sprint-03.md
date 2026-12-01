# Sprint 03 — Instalación mínima y reproducible

**Estado:** cerrado según la indicación del equipo; esta retrospectiva se actualiza el 2026-12-01 a partir de los archivos disponibles y la confirmación del equipo.
**Periodo, responsables y horas reales:** no constan en el repositorio. La planificación del sprint 01 proponía dos semanas y una capacidad orientativa, pero no hay registro de la ejecución efectiva.

## Objetivo

Obtener una instalación mínima reproducible de programas en Windows 11 y disponer de resultados de prueba en una VM limpia, tal como se proponía en la hoja de ruta de [sprint-01.md](sprint-01.md).

## Historias y resultados

### 1. Automatizar la instalación de programas

**Como usuario**, quiero que el instalador prepare los programas seleccionados sin tener que ejecutar cada instalador manualmente.

- **Resultado en el código:** `scripts/exec-main-v0.1.1.ps1` instala programas mediante `winget` en modo silencioso, comprueba si ya están instalados y contempla reintentos para determinados errores de red. El lanzador `scripts/exec-main-v0.1.1.bat` inicia el PowerShell y propaga sus argumentos y código de salida.
- **Criterio de aceptación:** el equipo confirma que el flujo se ejecutó en Windows 11 dentro de la VM descrita en la historia 3. No se han incorporado logs ni resultados detallados al repositorio. El README del paquete aún afirma que no se ha ejecutado en Windows y debe actualizarse antes de volver a distribuirlo; los parámetros silenciosos de DNIe y aTube Catcher siguen sin estar verificados.

### 2. Registrar resultados y limitar fallos de instalación

**Como usuario**, quiero poder revisar qué terminó correctamente y qué requiere atención.

- **Resultado en el código:** el script comprueba elevación y contexto de usuario, registra la ejecución y los resultados, genera un resumen CSV y devuelve un código de salida de error si hay fallos. Para instaladores externos comprueba la firma Authenticode antes de ejecutarlos.
- **Pendiente de acreditar:** no hay logs, CSV ni resultados de ejecución incluidos que permitan confirmar estos comportamientos en una VM. El propio README señala que los parámetros silenciosos de DNIe y aTube Catcher no están verificados en Windows.

### 3. Validar una instalación limpia y repetible en VM

**Como equipo**, queremos comprobar la instalación y una segunda ejecución en un entorno restaurable.

- **Resultado:** completado según la confirmación del equipo. La validación se realizó en una VM de Oracle VirtualBox con Windows 11, 4 núcleos y 4 GB de RAM.
- **Criterio de aceptación:** cerrado según dicha confirmación. No se han añadido al repositorio logs ni el detalle de las ejecuciones, por lo que esos resultados no se pueden revisar aquí.

## Cierre y retrospectiva

- **Entregables observados:** script PowerShell, lanzador `.bat` y paquete ZIP con instrucciones. El script incluye instalación de varios programas, configuración de navegadores y opciones de personalización; el alcance implementado es más amplio que una prueba mínima aislada.
- **Riesgo de alcance:** el script instala DNIe, aunque `docs/CATALOGO.md` lo sitúa fuera de la v1; el catálogo visible en la web tampoco lo muestra. Revisar y armonizar el alcance antes de distribuir otra versión.
- **Deuda documental:** `docs/SCRIPTS.md`, `docs/VERSIONADO-SCRIPTS.md` y `docs/CATALOGO.md` no reflejan de forma consistente el contenido actual `v0.1.1` ni sus limitaciones.
- **Seguimiento recomendado:** conservar o incorporar los logs y resultados de las pruebas, incluida la segunda ejecución, para que el cierre pueda auditarse desde el repositorio.
- **Conclusión:** el artefacto de instalación está construido y empaquetado, y el equipo confirma que completó la validación del paso 3 en una VM Windows 11. Los detalles técnicos de las ejecuciones no están adjuntos al repositorio.