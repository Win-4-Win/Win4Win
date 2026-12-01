# Sprint 02 — Web de presentación y distribución del instalador

**Estado:** cerrado según la indicación del equipo; esta retrospectiva se redacta el 2026-12-01 a partir de los archivos disponibles.
**Periodo, responsables y horas reales:** no constan en el repositorio. La planificación del sprint 01 proponía dos semanas y una capacidad orientativa, pero no hay registro de la ejecución efectiva.

## Objetivo

Crear la base de la web y adaptar el instalador al alcance inicial, según la hoja de ruta de [sprint-01.md](sprint-01.md).

## Historias y resultados

### 1. Presentar el proyecto y su descarga

**Como visitante**, quiero entender qué ofrece Win4Win y cómo obtener el instalador.

- **Resultado:** implementado en `index.html`, `styles.css` y `app.js`, situados en la raíz del repositorio.
- **Evidencia:** página de una sola vista con presentación, información de la versión, instrucciones, catálogo mostrado, equipo, preguntas frecuentes y enlace de descarga a `scripts/download/Win4Win.zip`.
- **Criterio verificable en los archivos:** están presentes la estructura HTML, los estilos y el código de interacción. No se encontró un informe de pruebas funcionales en navegador.

### 2. Añadir navegación e interacción adaptables y accesibles

**Como visitante**, quiero navegar por la web en distintos tamaños de pantalla y con teclado.

- **Resultado:** implementado en el código: menú móvil, acordeón de preguntas frecuentes y diálogos de perfil; hay skip link, estados ARIA, apertura de perfiles con teclado, gestión del foco y cierre con Escape.
- **Criterio verificable en los archivos:** se encuentran los controles y su lógica en `index.html` y `app.js`, y reglas responsive en `styles.css`. La presencia del código no acredita una prueba manual en navegador ni una revisión completa de accesibilidad.

### 3. Distribuir el instalador mediante un paquete estable

**Como visitante**, quiero descargar los archivos necesarios junto con instrucciones de uso.

- **Resultado:** implementado. El ZIP enlazado desde la web contiene `README.md`, `exec-main-v0.1.1.bat` y `exec-main-v0.1.1.ps1`.
- **Criterio verificable en los archivos:** el manifiesto del ZIP coincide con los tres archivos previstos por `docs/SCRIPTS.md`; el README del paquete explica el lanzamiento y las limitaciones conocidas.

### 4. Adaptar el instalador a la primera entrega

**Como integrante del equipo**, quiero disponer de un instalador versionado que automatice la instalación y configuración inicial.

- **Resultado:** hay un instalador distribuible `v0.1.1`: usa `winget`, ofrece modo silencioso, registra logs y CSV, y contempla configuración de navegadores y del escritorio.
- **Estado al cierre del sprint 02:** el README del paquete indicaba que no se había ejecutado en Windows, así que la validación en VM seguía pendiente en ese momento. El equipo confirmó posteriormente que la completó durante el sprint 03 (ver [informe del sprint 03](sprint-03.md)).

## Cierre y retrospectiva

- **Entregables observados:** web estática en la raíz, interacciones de interfaz y paquete ZIP descargable con su lanzador, instalador y README.
- **No acreditado en el repositorio:** despliegue público, pruebas de navegador, ejecución de instalación en Windows, responsables, estimaciones, PRs y resultados del tablero.
- **Mejora para el siguiente sprint:** mantener los informes de pruebas junto a la versión probada y alinear la documentación con el contenido actual. En particular, `README.md` aún apunta a una carpeta `src/` que no está en este checkout; `docs/SCRIPTS.md` y `docs/VERSIONADO-SCRIPTS.md` también describen archivos o versiones anteriores.
- **Conclusión:** el entregable de web y distribución existe. La validación no se había realizado al cerrar este sprint y se completó posteriormente según la confirmación del equipo registrada en el sprint 03.