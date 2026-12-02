# Versionado y hoja de ruta

Se usa **Versionado Semántico** (`MAYOR.MENOR.PARCHE`) con `0.x` mientras el producto no esté listo para producción real.

- `0.MENOR.0`: nueva funcionalidad.
- `0.x.PARCHE`: correcciones sin funcionalidad nueva, salvo las entregas incrementales v0.3.1 y v0.3.2 de la fase 2.
- `1.0.0`: primera versión estable y desplegada (fases 1 y 2 completas y probadas).
- Etiquetas Git: `v0.1.0`, `v0.2.0`… (una release por versión).

La versión de desarrollo es la **v0.3.0**, disponible en [`scripts-dev`](../scripts-dev). El ZIP de descarga corresponde a la **v0.2.1**. Consulta la [guía del instalador](SCRIPT.md) y el [historial de cambios](SCRIPT-CHANGELOG.md).

## Hoja de ruta propuesta

| Versión | Contenido | Fase |
|---------|-----------|------|
| **v0.1.0** | Web estática (HTML/CSS/JS) con un único descargable `.ps1` + `.bat` que instala los programas del catálogo sobre un Windows 11 ya instalado. | 1 |
| **v0.2.0** | Instalador con interfaz gráfica y motor separado, registros por ejecución y modo de verificación de descargas. Incluye configuración de navegadores y personalización opcional del entorno. | 1 |
| **v0.3.0** | Actualización con WinGet de los programas del catálogo ya instalados. Implementada en desarrollo, pendiente de prueba en VM. | 2 |
| v0.3.1 | Gestión de programas que se inician con Windows, con excepciones para el antivirus y los programas necesarios. | 2 |
| v0.3.2 | Limpieza mediante las categorías del Liberador de espacio en disco de Windows y optimización del disco. | 2 |
| v0.4.0 | Instalación de Windows 11 desatendida (USB/ISO). | 2 |
| v0.5.0 | La web permite elegir programas/ajustes (catálogo en JSON). | 3 |
| v1.0.0 | Estable y desplegada. | — |

Orden y contenido sujetos a cambios en la planificación de cada sprint.
