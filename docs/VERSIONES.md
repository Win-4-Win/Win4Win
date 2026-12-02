# Versiones y hoja de ruta

Se usa **Versionado Semántico** (`MAYOR.MENOR.PARCHE`): `0.x` mientras el producto está en desarrollo y `1.0.0` para la primera versión estable. La ruta es orientativa y se revisa en cada sprint.

## Entrega disponible

| Versión | Estado en el repositorio |
|---------|--------------------------|
| `v0.1.1` | Paquete ZIP disponible con README, lanzador `.bat` e instalador PowerShell. El equipo confirma la validación del paso 3 del sprint 03 en una VM Oracle VirtualBox con Windows 11, 4 núcleos y 4 GB de RAM; no se han adjuntado logs ni resultados detallados. El README del ZIP aún conserva una afirmación previa de que no se había ejecutado en Windows. |

El documento histórico de `v0.1.0` y las rutas antiguas están en el [archivo de versionado](archivo/versionado-scripts.md); no describen el paquete actual. El estado técnico vigente está en [SCRIPTS.md](SCRIPTS.md).

## Hoja de ruta propuesta

| Versión | Objetivo | Fase |
|---------|----------|------|
| `v0.2.0` | Completar configuración de navegadores y entorno. | 1 |
| `v0.3.0` | Actualizar programas, gestionar el arranque, limpiar y optimizar discos. | 2 |
| `v0.4.0` | Investigar e implementar instalación desatendida de Windows 11 (USB/ISO). | 2 |
| `v0.5.0` | Permitir elegir programas y ajustes desde la web, con catálogo versionado. | 3 |
| `v1.0.0` | Versión estable y desplegada, con fases 1 y 2 completas y probadas. | — |

El orden, contenido y versiones pueden cambiar según la planificación y los resultados de cada sprint; consulta [los informes](sprints/sprint-02.md) y [el archivo histórico](HISTORICO.md).
