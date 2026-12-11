# Histórico del proyecto

Bitácora de hitos y decisiones. Entradas nuevas arriba.

## 2026-12-11 — Cierre de Win4Win v0.3.1 en el repositorio

- Se marca la v0.3.1 como finalizada en el repositorio. Desactiva el inicio automático de entradas reconocidas de las aplicaciones del catálogo; no desinstala programas.
- Los scripts están disponibles en el [paquete v0.3.1](../../scripts/download/Win4Win-v0.3.1.zip). La selección y el respaldo se comprobaron con un Registro simulado; la validación en una VM sigue pendiente. [Guía](../SCRIPT.md) · [Changelog](../SCRIPT-CHANGELOG.md)

## 2026-12-09 — Detección del ejecutable versionado de Brave

- La v0.3.1 reconoce `BraveUpdateCore.exe` en la carpeta de actualización de Brave, incluidas sus subcarpetas de versión. Se comprueba el filtro con un Registro simulado y se actualiza el ZIP.

## 2026-12-09 — Ajuste de arranque de Brave y PDFgear

- La v0.3.1 reconoce BraveUpdateCore y PDF Monitor en las entradas de inicio del usuario y del equipo. Se verifica el respaldo de la clave original con un Registro simulado y se reconstruye el ZIP de distribución.

## 2026-12-09 — Win4Win v0.3.1 en distribución

- El enlace de `index.html` y la documentación actual apuntan a `scripts/download/Win4Win-v0.3.1.zip`. Se elimina el alias `Win4Win.zip` y no se mantiene un nombre estable sin versión.
- Se actualiza la decisión 18 para usar un ZIP por versión (`Win4Win-vX.Y.Z.zip`), conservando la excepción para distribuir los scripts y su README. [Decisiones](DECISIONES.md)

## 2026-12-09 — Planificación del sprint 04

- Comienza el sprint 04, previsto del 9 al 18 de diciembre, centrado en la entrega `v0.3.1` y mejoras prioritarias de contenido y experiencia de la web.
- Se registran las historias comprometidas, la revisión UI/UX por todo el equipo y las mejoras opcionales que se trasladarán al siguiente sprint si no hay capacidad. Los resultados y evidencias quedan pendientes de completar durante el sprint. [Informe del sprint 04](sprints/sprint-04.md)

## 2026-12-04 — Cierre de Win4Win v0.3.0

- Queda finalizada la v0.3.0 en [`scripts/`](../../scripts). Incluye actualización de aplicaciones con WinGet, dos archivos de registro y diagnóstico del DNIe. [Historial de cambios](../SCRIPT-CHANGELOG.md)
- El paquete v0.3.0 se prepara en `scripts/download/`. El botón de la web aún apunta al nombre anterior. La [hoja de ruta](SCRIPT-HOJA-RUTA.md) mantiene el arranque para v0.3.1 y la limpieza y optimización de disco para v0.3.2.

## 2026-12-02 — Diagnóstico del DNIe en desarrollo

- El motor de desarrollo guarda el diagnóstico de Windows Installer si el DNIe devuelve 1603. La opción `-SoloDNIe` abre el asistente del DNIe por separado. [Guía del instalador](SCRIPT.md)

## 2026-12-02 — Reparto de las entregas de la fase 2

- Se registra la decisión 20. La v0.3.0 incorpora actualizaciones del catálogo mediante WinGet, la v0.3.1 se centra en el arranque y la v0.3.2 en la limpieza y optimización del disco. [Hoja de ruta](VERSIONES.md)

## 2026-12-02 — Inicio de Win4Win v0.3.0

- Se crea una versión de desarrollo en [`scripts-dev`](../scripts-dev) basada en la v0.2.1. El primer cambio es actualizar con WinGet los programas del catálogo que ya estén instalados.
- La gestión del arranque, la limpieza y la optimización de disco quedan pendientes. [Guía del instalador](SCRIPT.md#v030-en-desarrollo)

## 2026-12-02 — Documentación de Win4Win v0.2.1

## 2026-12-02 — Plantilla y reorganización de sprints

- Se crea una plantilla genérica, breve y clara para sprints: `docs/sprints/PLANTILLA_SPRINT.md`.
- Se reorganiza la estructura de `docs/sprints/` con README y archivos individuales por sprint usando la plantilla.
- Se actualizan los informes de los sprints 01, 02 y 03 con la nueva estructura breve, manteniendo toda la información: objetivo, historias con estado/resultado/evidencia, validación, obstáculos y próximos pasos.
- Se eliminan los archivos detallados de `docs/archivo/` (sprint-01-propuesta.md, sprint-02-detalle.md, sprint-03-detalle.md); todos los sprints viven ahora solo en `docs/sprints/`.
- Se documenta el flujo de sprints en AGENTS.md. Esta organización simplifica el seguimiento actual sin duplicados.

## 2026-12-01 — Reorganización de la documentación

- Se simplifican README, AGENTS y las fuentes de decisiones, catálogo, scripts y versiones para separar el estado vigente del contexto histórico.
- Se archivan el borrador no iniciado del sprint 01, las propuestas de nombres descartadas, el detalle largo de los sprints 02 y 03 y la ficha histórica de `v0.1.0`. Los informes actuales enlazan a sus versiones completas.
- Se retira el contenido extenso de las guías de Git y nombres; sus rutas quedan como punteros para conservar referencias de esta bitácora.
- Se actualizan las skills para apuntar a la documentación y al script actuales. No cambian el alcance de producto ni el comportamiento de la web o del instalador.

## 2026-12-01 — Validación del paso 3 del sprint 03

- El equipo confirma que se completó la validación de instalación limpia y repetible del sprint 03 en una VM de Oracle VirtualBox con Windows 11, 4 núcleos y 4 GB de RAM.
- Se actualiza el [informe del sprint 03](sprints/sprint-03.md). Los logs y los detalles de las ejecuciones no se han añadido al repositorio.
- Esta confirmación actualiza el estado descrito en la retrospectiva inicial del sprint, que reflejaba la falta de evidencia disponible en ese momento.

## 2026-12-01 — Registro retrospectivo de los sprints 02 y 03

- Se crean los informes de cierre de [sprint 02](sprints/sprint-02.md) y [sprint 03](sprints/sprint-03.md) a partir de los archivos de la web y del instalador, no solo de la planificación.
- El repositorio acredita la web estática y el paquete `v0.1.1`; el README del paquete declara que el instalador no se ha ejecutado en Windows, por lo que la validación en VM queda pendiente de evidencia.
- Se registran discrepancias documentales y de alcance detectadas durante la revisión, sin cambiar decisiones del proyecto.

## 2026-11-25 — Mejoras de accesibilidad en la web

- Se retiran los enlaces ficticios de CV y redes de los perfiles hasta disponer de destinos reales.
- Se mejora el contraste de textos secundarios y acciones de las tarjetas; el fondo de la página queda inerte mientras se muestra el diálogo.
- El nombre accesible del menú móvil cambia entre «Abrir menú» y «Cerrar menú» para coincidir con `aria-expanded`.

## 2026-11-25 — Guía web compartida para agentes

- Se instala la skill oficial [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) para agentes compatibles con `.agents/skills/` y para Junie en `.junie/skills/`; `skills-lock.json` registra la revisión instalada.
- Se establece su consulta antes de cambios no triviales de HTML, CSS o JavaScript del navegador y se añade la referencia en [AGENTS.md](../AGENTS.md) y en las instrucciones front-end de GitHub Copilot.
- Se registra la decisión 19. La actualización se realiza con el CLI oficial y revisando los cambios.

## 2026-11-25 — Paquete ZIP fijo para la descarga web

- La sección Descargas de `index.html` enlaza a `scripts/download/Win4Win.zip`, con un nombre estable que no requiere cambiar el enlace al actualizar el paquete.
- Se registra la decisión 18: el ZIP es una excepción permitida a la exclusión de binarios del repositorio; no debe incluir datos personales ni binarios auxiliares.
- Se corrige en `scripts/README.md` el nombre del lanzador y se reconstruye el ZIP con los tres archivos previstos.
- Se documenta el contenido y el proceso de reemplazo del paquete en [SCRIPTS.md](SCRIPTS.md), y se aclara la excepción en [AGENTS.md](../AGENTS.md).

## 2026-11-17 — Web estática con estética retro terminal

- Se crea la carpeta `src/` con la primera versión de la web estática: `index.html`, `styles.css` y `app.js`.
- Diseño retro de terminal: fondo oscuro, texto verde, fuente monoespaciada, efecto scanline CRT y cursor parpadeante.
- Secciones: hero, última versión del script con instrucciones y descargas, quiénes somos con tarjetas del equipo, y preguntas frecuentes (10 preguntas).
- Navegación single-page con modales para los perfiles de Edu, Raúl y José (descripción, CV, GitHub y LinkedIn como placeholders).
- Responsive con prioridad a escritorio; menú hamburguesa en móvil.
- Accesibilidad: skip link, ARIA en modales y acordeón, trap focus, `prefers-reduced-motion`, alto contraste y navegación por teclado.
- Los enlaces de descarga apuntan a los scripts reales en `scripts/`.

## 2026-11-17 — Registro de la primera versión del script

- Se crea [VERSIONADO-SCRIPTS.md](VERSIONADO-SCRIPTS.md) para registrar las
  características del instalador siguiendo SemVer.
- Se documenta `v0.1.0` a partir de los archivos actuales de
  [`scripts/`](../scripts): instalación con `winget`, descargas auxiliares,
  configuración de navegadores, personalización opcional y modo silencioso.
- Se enlaza el nuevo documento desde [SCRIPTS.md](SCRIPTS.md) y
  [README.md](../README.md).

## 2026-11-16 — Flujo de trabajo con Git documentado

- Se crea [GIT.md](GIT.md): ramas `main` (protegida, solo PR) y `dev` (integración sin push directo), flujo `feat/… → dev → main`, prefijos de rama, stage/commit/push, Pull Requests, borrado de ramas y buenas prácticas.
- Convención de commits: atómicos, en inglés, formato Conventional Commits (`tipo(alcance): descripción`).
- Decisión 9 actualizada con el detalle del flujo; referencias añadidas en [AGENTS.md](../AGENTS.md) y [README.md](../README.md).

## 2026-11-10 — Criterios de colaboración con IA

- Se especifica que las explicaciones y propuestas deben adaptarse al contexto de un proyecto de FP realizado por estudiantes: en español por defecto, breves y claras.
- Se indica preguntar antes de crear si hay dudas o una mejora sencilla que pueda afectar al resultado.

## 2026-11-10 — Permiso previo para operaciones de Git

- Se establece en [AGENTS.md](../AGENTS.md) que toda operación de Git que modifique el repositorio, índice, historial o remoto requiere permiso explícito previo del usuario.
- Las consultas de solo lectura, como `status`, `diff` y `log`, siguen permitidas.

## 2026-11-10 — Convenciones de programación front-end

- Se añaden instrucciones compartidas para HTML, CSS y JavaScript: accesibilidad como prioridad en HTML, identificadores en inglés y concisos, y comentarios aclaratorios en español.
- Referenciadas desde [AGENTS.md](../AGENTS.md); se aplican al editar archivos front-end mediante `.github/instructions/frontend.instructions.md`.

## 2026-11-10 — Organización de decisiones por estado

- Se separan en [DECISIONES.md](DECISIONES.md) las decisiones cerradas de las abiertas o propuestas para facilitar su consulta.
- Se conservan los números, estados y detalles de cada decisión.

## 2026-11-10 — Cambio de hypervisor: Hyper-V → VirtualBox

- Se confirma que el equipo tiene experiencia previa con Oracle VirtualBox y lo prefiere.
- Decisión 17: cambio a VirtualBox para pruebas (mejor compatibilidad si alguien usa Windows Home, sin conflictos con Docker/WSL2).
- Actualizado: [DECISIONES.md](DECISIONES.md) y [sprint-01.md](sprints/sprint-01.md).
- Se sustituyen en el punto 3 y la propuesta técnica del sprint las referencias residuales a Hyper-V por Oracle VirtualBox y sus snapshots.

## 2026-11-08 — Propuesta de planificación por sprints

- Se fija una duración de dos semanas por sprint y una capacidad orientativa de 3 h por persona y semana; la fecha de entrega sigue sin confirmar (decisión 5).
- Se confirma el uso de GitHub Projects con un tablero kanban (decisión 13).
- Se prepara un [borrador del primer sprint y hoja de ruta](sprints/sprint-01.md), pendiente de revisión; Hyper-V se propone para pruebas sin dar aún por cerrado el entorno ni el stack web.

## 2026-11-06 — Repositorio enlazado y criterio para versionar scripts

- Se inicializa Git en la carpeta del proyecto y se enlaza con `Win-4-Win/Win4Win` (rama `main`).
- Decisión 16: del directorio `script/` solo se versionan los `.ps1` y `.bat`; `copia_config/` (datos personales) y los binarios quedan excluidos con `.gitignore`. Los scripts siguen en el repositorio y la BBDD, si llega a haberla, solo guardaría metadatos (decisión 4).
- Se retira de [AGENTS.md](../AGENTS.md) la mención a un activador concreto; la regla de no incluir activadores no cambia.

## 2026-11-04 — Organización Win-4-Win creada

- Se confirma que la organización de GitHub **Win-4-Win** ya está creada; se elimina esa tarea pendiente de la decisión 14.
- Actualizados [DECISIONES.md](DECISIONES.md), [NOMBRES.md](NOMBRES.md) y [AGENTS.md](../AGENTS.md). La entrada anterior refleja el estado que había en ese momento.

## 2026-11-04 — Cambio de nombre y organización en GitHub

- Se cambia el nombre elegido del proyecto de PCReady a **Win4Win** (decisión 6).
- Se fija **Win-4-Win** como nombre de la organización prevista en GitHub (decisión 14); queda pendiente crearla y configurarla.
- Actualizados [DECISIONES.md](DECISIONES.md), [NOMBRES.md](NOMBRES.md) y [AGENTS.md](../AGENTS.md).

## 2026-11-04 — Elección provisional del nombre PCReady

- Se elige **PCReady** como nombre provisional del proyecto por ser directo y fácil de recordar.
- Actualizados [DECISIONES.md](DECISIONES.md), [NOMBRES.md](NOMBRES.md) y [AGENTS.md](../AGENTS.md). Queda pendiente comprobar disponibilidad de dominio y marca.

## 2026-11-03 — Cambio de alcance: fuera drivers y Windows Update

- Se retiran del alcance drivers y Windows Update (los gestiona Windows solo). Se sustituyen por: gestión de programas de arranque, limpieza de temporales y residuos de la instalación de Windows, optimización de disco y upgrade de los programas ya instalados.
- Actualizados AGENTS.md, VERSIONES.md (v0.3.0), SCRIPTS.md y la skill `script-powershell-instalador`.
- Nota técnica: la desfragmentación solo aplica a discos HDD; en SSD no se desfragmenta (reduce su vida útil) y Windows usa TRIM. `Optimize-Volume` elige la operación correcta según el tipo de disco.
- Precisado: "arranque" = que los programas no se inicien con Windows, salvo los necesarios (antivirus y poco más; lista de excepciones). "Limpieza" = las categorías del Liberador de espacio en disco de Windows 11 (`cleanmgr`, configurable con `/sageset` y `/sagerun`; también Configuración > Almacenamiento).

## 2026-11-03 — Alcance y versionado de la v0.1.0

- Adoptado SemVer en `0.x` y hoja de ruta inicial en [VERSIONES.md](VERSIONES.md). Decisión 15.
- v0.1.0: web estática con un descargable que instala el catálogo sobre un Windows 11 ya instalado. Se aplaza la integración con Rufus/ISO desatendida (v0.4.0).

## 2026-11-03 — Stack de la v1: solo front

- Decisión 3 cerrada para la v1: web solo con HTML, CSS y JS vanilla, sin backend. Encaja con lo visto en el curso y con el hosting estático gratuito (decisión 10).
- Consecuencia: el catálogo y los scripts se sirven como ficheros estáticos; la BBDD (decisión 4) se aplaza.

## 2026-11-03 — DNIe fuera de la v1

- El DNIe se excluye de la primera versión del catálogo: era el único programa que necesitaba un `.exe` descargado previamente. Se reevaluará con descarga automática y verificación de hash.
- Nota: `script/instalar_todo.ps1` aún lo instala; hay que retirarlo del script y de `dnie.exe` cuando se actualice.

## 2026-11-03 — Licencias cerradas

- Decisión 12 cerrada: Windows 11 sin activar y LibreOffice en lugar de Office, sin activadores.
- ArtCraft: se valorará incluir sus programas en el catálogo si evolucionan de forma interesante (pendiente de verificar licencia, `winget` e instalación silenciosa).

## 2026-11-03 — Decisiones del prototipo v1

- Cerradas: formato `.ps1` + `.bat` (decisión 1) y `winget` (decisión 2). Stack web aplazado (3). Sprint, nombre y resto, aplazados.
- Propuesta de almacén (decisión 4): scripts en Git y MongoDB Atlas M0 gratuito solo para metadatos del catálogo. Motivos: encaja con el stack JS/Node que domina el equipo; los programas tienen opciones de configuración muy variables (esquema flexible); el plan gratuito cubre el volumen previsto; los scripts siguen revisables y versionados fuera de la BBDD.
- Hosting (decisión 10): propuesta aceptada, prototipo local primero.
- Licencias (decisión 12): el equipo propuso activar Windows/Office con massgrave en la demo local. Se mantiene la regla del proyecto de no incluir ni documentar activadores; se proponen alternativas legítimas para la demo.

## 2026-10-30 — Gestor de proyectos pendiente

- Anotada como tarea pendiente la elección del gestor de proyectos (Trello o GitHub Projects). Decisión 13.
- Anotado como idea a valorar: crear una organización de GitHub para el proyecto. Decisión 14.

## 2026-10-30 — Skills del proyecto

- Creadas 4 skills de workspace en `.github/skills/`: `registrar-hito`, `script-powershell-instalador`, `anadir-programa-catalogo`, `planificar-sprint`.
- Añadida a AGENTS.md la regla: preguntar al usuario si hace falta.

## 2026-10-30 — Primer script (prototipo)

- Existe un primer prototipo en `script/` (PowerShell + `.bat`): instala los programas de la fase 1 con `winget`, configura Chrome/Brave/Firefox, y restaura Escritorio, barra de tareas e Inicio desde una copia de otro equipo. Detalle en [SCRIPTS.md](SCRIPTS.md).
- IDs de winget del catálogo usados y funcionando en el script; AutoFirma por nombre; DNIe y aTube Catcher por instalador `.exe`.
- Detectado: hay datos personales en `script/copia_config/Escritorio` que no deben subirse al repositorio.
- Pendiente del alcance: Windows desatendido, drivers, Windows Update, Office, limpieza, arranque, `.exe`.

## 2026-10-30 — Catálogo inicial

- Definida la lista de programas de la fase 1 (ver [CATALOGO.md](CATALOGO.md)).
- Activación de Windows/Office con scripts no oficiales (massgrave): **no se incluye** en el proyecto ni en la documentación; se plantean vías con licencia legítima o alternativas libres. Ver decisión 12.
- Se barajan alternativas gratuitas/open source a futuro.

## 2026-10-30 — Flujo de trabajo y presupuesto

- Se usará Git y GitHub con ramas, Pull Requests y tests.
- Presupuesto de producción limitado: priorizar opciones gratuitas o de bajo coste.
- Pendientes: fecha de entrega/requisitos del curso, reparto de roles y lista de programas de la suite básica (el mensaje llegó sin la lista).

## 2026-10-30 — Arranque del proyecto

- Definida la idea: web que sirve scripts/ejecutables preplanificados para automatizar instalaciones de Windows 11.
- Definidas las 3 fases: instalar → automatizar → selección personalizada en la web.
- Equipo de 3 personas, trabajo "tipo" Agile por sprints (duración y fecha de lanzamiento pendientes).
- Preferencia inicial de formato: **.exe** (a validar técnicamente).
- Stack web abierto: JS/Node probable, con framework (React, Astro, Angular…) si el curso lo permite. En el curso: JS vanilla, Java, Python.
- Objetivo: publicar en **producción real**, no solo demo. Habrá memoria, documentación y defensa.
- Alcance base: Windows + "suite básica" de programas elegida por el equipo; a futuro, el usuario elige solo programas, o Windows + programas.
- Creados `AGENTS.md`, `docs/HISTORICO.md`, `docs/DECISIONES.md` y `docs/NOMBRES.md`.
