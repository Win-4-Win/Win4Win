# Decisiones

Estado vigente de las decisiones; la justificación y los cambios se registran en [HISTORICO.md](HISTORICO.md). Se conservan los números como identificadores.

## Cerradas

| #   | Tema                     | Decisión                                                                                                                                                           |
| --- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Formato del instalador   | Para la v1, `.ps1` con lanzador `.bat`; reevaluar `.exe` más adelante.                                                                                             |
| 2   | Gestor de paquetes       | `winget`.                                                                                                                                                          |
| 3   | Stack web                | HTML, CSS y JavaScript vanilla; sin backend ni BBDD en la v1.                                                                                                      |
| 6   | Nombre                   | **Win4Win**; disponibilidad de dominio y marca pendiente.                                                                                                          |
| 7   | Instalar Windows         | Alcance por fases: instalación básica primero; la elección entre Windows y programas se define en fases posteriores.                                               |
| 9   | Flujo Git                | Ramas y Pull Requests con revisión. Reglas esenciales en [AGENTS.md](../AGENTS.md); CI pendiente.                                                                  |
| 11  | Catálogo de la v1        | Ver [CATALOGO.md](CATALOGO.md).                                                                                                                                    |
| 12  | Licencias Windows/Office | Windows 11 sin activar o evaluación Enterprise para demos; LibreOffice en lugar de Office; sin activadores de terceros.                                            |
| 13  | Tablero                  | GitHub Projects, tipo kanban.                                                                                                                                      |
| 14  | Organización GitHub      | **Win-4-Win**, creada.                                                                                                                                             |
| 15  | Versionado y alcance     | SemVer en `0.x`; hoja de ruta y estado en [SCRIPT-HOJA-RUTA.md](SCRIPT-HOJA-RUTA.md).                                                                              |
| 16  | Archivos de scripts      | Versionar código `.ps1` y `.bat`; excluir datos personales y binarios auxiliares.                                                                                  |
| 17  | Entorno de pruebas       | Oracle VirtualBox.                                                                                                                                                 |
| 18  | Paquete de descarga      | Un ZIP por versión en `scripts/download/Win4Win-vX.Y.Z.zip`; solo scripts distribuibles y README, sin datos personales ni binarios auxiliares. Ver [SCRIPT.md](../SCRIPT.md). |
| 19  | Guía web para agentes    | Seguir Modern Web Guidance antes de cambios no triviales del navegador; ver las reglas de agentes.                                                                 |
| 20  | Entregas de la fase 2    | v0.3.0 para actualizaciones del catálogo                                                                                                                           |

## Abiertas o propuestas

| #   | Tema                      | Estado actual                                                                                                                    |
| --- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 4   | Almacén de scripts y BBDD | Para la v1, archivos estáticos versionados; MongoDB Atlas M0 solo es una propuesta posterior para metadatos.                     |
| 5   | Sprints y lanzamiento     | Sprints de dos semanas y capacidad orientativa de 3 h por persona y semana; fecha de lanzamiento sin confirmar.                  |
| 8   | Entregables del curso     | Memoria, documentación, defensa y producción real; confirmar requisitos concretos.                                               |
| 10  | Hosting y presupuesto     | Prototipo local. Alojamiento estático de bajo coste/gratuito y otros proveedores siguen siendo opciones, no decisiones cerradas. |
