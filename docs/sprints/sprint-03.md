# Sprint 03 — Validación en Windows 11

**Estado:** cerrado  
**Responsables:** equipo  
**Horas reales:** no registradas

---

## Objetivo

Validar una instalación limpia y reproducible del instalador `v0.1.1` en Windows 11.

---

## Historias y resultados

### Historia 1: Ejecutar instalación completa en VM limpia

**Como equipo, quiero verificar que el instalador se ejecuta sin errores en Windows 11 limpio.**

- **Estado:** completado (paso 3 validado según confirmación del equipo)
- **Resultado:** equipo confirma ejecución en VM Oracle VirtualBox (Windows 11, 4 núcleos, 4 GB RAM)
- **Evidencia:** confirmación verbal del equipo (ver [HISTORICO.md](../HISTORICO.md))

### Historia 2: Verificar idempotencia del instalador

**Como integrante del equipo, quiero asegurar que ejecutar el instalador dos veces no causa problemas.**

- **Estado:** no completado; sin evidencia registrada
- **Resultado:** pendiente de adjuntar logs y resultados
- **Próximo paso:** ejecutar segunda pasada y registrar salida

---

## Validación y cierre

- **Entregables completados:** instalador v0.1.1 validado en Windows 11 (paso 3)
- **Obstáculos:** 
  - No se adjuntaron logs ni resultados detallados de la ejecución
  - Parámetros silenciosos de DNIe (`/silent`) y aTube Catcher (`/S`) sin verificar
  - Discrepancia: catálogo excluye DNIe de v1, pero instalador intenta instalarlo
- **Próximos pasos:** 
  - Adjuntar evidencias de ejecución y segunda pasada (idempotencia)
  - Resolver exclusión de DNIe en v1
  - Documentar hallazgos y cambios necesarios

---

## Notas y referencias

- **Histórico:** [docs/archivo/HISTORICO.md](../../archivo/HISTORICO.md)