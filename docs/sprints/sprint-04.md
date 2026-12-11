# Sprint 04 — Entrega v0.3.1 y mejoras web

**Estado:** en progreso  
**Periodo:** 9 de diciembre de 2026 — 18 de diciembre de 2026  
**Responsables:** equipo  
**Horas reales:** pendientes de registrar

---

## Objetivo

Preparar la entrega del instalador `v0.3.1` con sus pruebas y mejorar la información y experiencia de la web mediante los cambios prioritarios acordados para este sprint.

---

## Historias y resultados

### Historia 1: Implementar y probar el instalador v0.3.1

**Como equipo, queremos gestionar los programas de inicio con excepciones para el antivirus y los programas necesarios, para ofrecer una puesta a punto más completa sin desactivar elementos esenciales.**

- **Estado:** pendiente
- **Resultado:** pendiente de implementar y validar
- **Evidencia:** pendiente de registrar; incluir cambios de la versión y resultados de las pruebas del instalador

### Historia 2: Reparar la descarga del instalador

**Como visitante, quiero descargar un paquete funcional desde la web, para obtener los archivos distribuibles de Win4Win.**

- **Estado:** completado
- **Resultado:** el enlace web usa el paquete versionado `scripts/download/Win4Win-v0.3.1.zip`; no se mantiene un nombre estable sin versión
- **Evidencia:** el enlace y el paquete versionado se comprobaron en el repositorio

### Historia 3: Actualizar la sección Script

**Como visitante, quiero consultar información vigente sobre el instalador, para conocer su versión, funciones e instrucciones actuales.**

- **Estado:** pendiente
- **Resultado:** pendiente de actualizar la información de Script y retirar su encabezado visible, manteniendo la sección y su contenido
- **Evidencia:** pendiente de registrar; indicar los cambios realizados en la sección de la web

### Historia 4: Incorporar «Para quién» y reordenar secciones

**Como visitante, quiero saber a quién puede ayudar Win4Win y encontrar las secciones de la web en un orden claro, para valorar si el proyecto se ajusta a mis necesidades.**

- **Estado:** pendiente
- **Resultado:** pendiente de incorporar la sección «Para quién» y colocar «Preguntas frecuentes» antes de «Quiénes somos»
- **Evidencia:** pendiente de registrar; indicar la ubicación y el orden final de las secciones

### Historia 5: Revisar la experiencia de usuario de la web en equipo

**Como equipo, queremos probar la web desde la perspectiva de sus usuarios, para detectar problemas de uso y acordar mejoras.**

- **Estado:** pendiente
- **Resultado:** pendiente de realizar por todo el equipo
- **Evidencia:** pendiente de registrar; anotar participantes, fecha, dispositivos o tamaños de pantalla, hallazgos y acciones acordadas

### Alcance opcional (condicionado al tiempo disponible)

Abordar estas mejoras solo si queda capacidad después de los compromisos anteriores. Toda tarea no realizada durante este sprint pasa al siguiente sprint; su estado, resultado y evidencia se completarán si llega a trabajarse.

- **Quiénes somos:** sustituir descripciones por contenido real acordado con el equipo; añadir imágenes de perfil, CV y enlaces reales a redes sociales, y mejorar la interfaz de las tarjetas.
- **Preguntas frecuentes:** revisar qué preguntas son necesarias, mejorar las respuestas y la interfaz del desplegable.
- **Menú móvil:** mejorar el menú hamburguesa en dispositivos móviles.
- **Estética del instalador:** armonizar su apariencia con la de la web.
- **Pie de página:** mejorar la información y la interfaz.
- **Tarjetas del equipo:** añadir una animación de giro.

---

## Validación y cierre

- **Criterios de validación:**
  - Probar `v0.3.1` y registrar los casos ejecutados, resultados e incidencias, incluidas las excepciones previstas para el antivirus y los programas necesarios.
  - Comprobar que el enlace de descarga entrega el ZIP versionado correspondiente a la versión publicada y que el paquete contiene los archivos distribuibles esperados.
  - Revisar que la sección Script mantiene información coherente con la versión disponible, que se conserva su contenido sin encabezado y que la sección «Para quién» y el orden acordado de Equipo/FAQ aparecen en la web.
  - Realizar la revisión UI/UX con todo el equipo y registrar participantes, contexto de prueba, hallazgos y acciones acordadas.
- **Entregables completados:** pendiente de completar al cierre del sprint
- **Bloqueantes u obstáculos:** pendientes de registrar
- **Próximos pasos:** completar resultados y evidencias al finalizar; trasladar al siguiente sprint las mejoras opcionales no abordadas

---

## Notas y referencias

- **Plantilla del sprint:** [PLANTILLA_SPRINT.md](PLANTILLA_SPRINT.md)
- **Informes previos:** [Sprint 02](sprint-02.md) y [Sprint 03](sprint-03.md)
- **Hoja de ruta del instalador:** [SCRIPT-HOJA-RUTA.md](../archivo/SCRIPT-HOJA-RUTA.md)
- **Guía e historial del instalador:** [SCRIPT.md](../SCRIPT.md) y [SCRIPT-CHANGELOG.md](../SCRIPT-CHANGELOG.md)
- **Pruebas de referencia:** [pruebas de la v0.3.0](../tests-script/test-0.3.0.md)
- **Decisión sobre los paquetes ZIP versionados:** [DECISIONES.md](../archivo/DECISIONES.md)