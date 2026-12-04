# Sprint 02 — Web y distribución

**Estado:** cerrado  
**Periodo:** semana 1-2 (estimado)  
**Responsables:** equipo  
**Horas reales:** no registradas

---

## Objetivo

Crear la web de presentación estática y distribuir un instalador inicial (v0.1.1) mediante paquete descargable.

---

## Historias y resultados

### Historia 1: Presentar el proyecto y su descarga

**Como visitante, quiero entender qué ofrece Win4Win y cómo obtener el instalador.**

- **Estado:** completado
- **Resultado:** página estática con presentación, catálogo, equipo, FAQ y enlace de descarga
- **Evidencia:** `index.html`, `styles.css`, `app.js` en raíz; ZIP enlazado en [scripts/download/Win4Win.zip](../../scripts/download/Win4Win.zip)

### Historia 2: Añadir navegación e interacción adaptables

**Como visitante, quiero navegar y usar la web en distintos tamaños de pantalla.**

- **Estado:** completado
- **Resultado:** menú móvil, acordeón de FAQ, diálogos de perfil, skip link, ARIA, gestión del foco
- **Evidencia:** código en `index.html` y `app.js`; estilos responsive en `styles.css`

### Historia 3: Distribuir el instalador mediante paquete estable

**Como visitante, quiero descargar instrucciones y archivos necesarios para instalar.**

- **Estado:** completado
- **Resultado:** ZIP con `README.md`, `exec-main-v0.1.1.bat` y `exec-main-v0.1.1.ps1`
- **Evidencia:** [scripts/download/Win4Win.zip](../../scripts/download/Win4Win.zip)

### Historia 4: Adaptar el instalador a la primera entrega

**Como integrante del equipo, quiero un instalador versionado que automatice la instalación inicial.**

- **Estado:** completado (validación en VM confirmada en sprint 03)
- **Resultado:** instalador `v0.1.1` con `winget`, modo silencioso, logs y configuración de navegadores
- **Evidencia:** [historial del instalador](../SCRIPT-CHANGELOG.md#v011--2026-11-17); validación confirmada en [sprint 03](sprint-03.md)

---

## Validación y cierre

- **Entregables completados:** web estática, interacciones de UI, paquete ZIP descargable con instalador
- **Obstáculos:** validación en Windows 11 completada en sprint 03; no se adjuntaron logs ni resultados
- **Próximos pasos:** automatizar fases posteriores y permitir personalización desde la web

---

## Notas y referencias

- La ruta del sprint corresponde al ZIP original. La [guía del instalador](../SCRIPT.md) enlaza al paquete disponible en el repositorio.

- **Histórico:** [docs/archivo/HISTORICO.md](../../archivo/HISTORICO.md)
- **Validación en VM:** confirmada en [sprint 03](sprint-03.md)