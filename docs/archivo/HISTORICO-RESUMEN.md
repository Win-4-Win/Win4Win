# Histórico Resumido del Proyecto

Vistazo rápido a hitos y cambios. **Detalles:** ver [HISTORICO.md](HISTORICO.md) en esta carpeta.

---

## Cambios recientes

| Fecha          | Hito                                        | Estado                                                              |
| -------------- | ------------------------------------------- | ------------------------------------------------------------------- |
| **2026-12-11** | Win4Win v0.3.1 finalizada en el repositorio | Paquete versionado y gestión del inicio de aplicaciones reconocidas |
| **2026-12-09** | Descarga v0.3.1 con nombre versionado       | Enlace a `Win4Win-v0.3.1.zip`; decisión 18 actualizada              |
| **2026-12-09** | Planificación del sprint 04                 | En curso: v0.3.1 y mejoras web                                      |
| **2026-12-04** | Win4Win v0.3.0 finalizada                   | Scripts v0.3.0                                                      |
| **2026-12-02** | Plantilla y reorganización de sprints       | ✅ Sprints en `docs/sprints/` sin duplicados                        |
| **2026-12-01** | Reorganización de documentación             | ✅ Histórico movido a `docs/archivo/`                               |
| **2026-12-01** | Validación sprint 03 en VM Win11            | ✅ Confirmado por equipo                                            |
| **2026-11-25** | Mejoras de accesibilidad en web             | ✅ Contraste y ARIA mejorados                                       |
| **2026-11-25** | Skill Modern Web Guidance instalada         | ✅ Consulta obligatoria antes de cambios HTML/CSS/JS                |
| **2026-11-25** | Decisión inicial de ZIP fijo                | Sustituida: ahora se distribuyen paquetes versionados               |
| **2026-11-17** | Web estática (retro terminal)               | ✅ `index.html`, `styles.css`, `app.js`                             |
| **2026-11-17** | Primera versión del script documentada      | ✅ `v0.1.0` con `winget`                                            |
| **2026-11-16** | Flujo Git y commits documentados            | ✅ Decisión 9: Conventional Commits                                 |

---

## Stack y decisiones clave

### Proyecto

- **Nombre:** Win4Win
- **Org GitHub:** Win-4-Win
- **Equipo:** 3 personas
- **Entregas:** sprints de 2 semanas

### Tecnología v1 (actual)

| Aspecto              | Decisión                                | Estado     |
| -------------------- | --------------------------------------- | ---------- |
| **Stack web**        | HTML, CSS, JS vanilla (decisión 3)      | ✅ Cerrada |
| **Instalador**       | PowerShell `.ps1` + `.bat` (decisión 1) | ✅ Cerrada |
| **Gestor programas** | `winget` (decisión 2)                   | ✅ Cerrada |
| **Hosting**          | Estático gratuito (decisión 10)         | ✅ Cerrada |
| **Versioning**       | SemVer (decisión 15)                    | ✅ Cerrada |

### Alcance

- ✅ Instalar programas con `winget`
- ✅ Configurar navegadores (Chrome, Brave, Firefox)
- ✅ Restaurar escritorio/barra tareas
- ❌ ~~Windows desatendido~~ → v0.4+
- ❌ ~~Drivers~~ → Windows
- ❌ ~~Windows Update~~ → Windows
- ❌ ~~DNIe en v0.1~~ → v0.2+

---

## Fases del proyecto

| Fase      | Contenido                             | Entregas                                                          | Estado                              |
| --------- | ------------------------------------- | ----------------------------------------------------------------- | ----------------------------------- |
| **v0.1**  | Web + instalador básico               | Web estática, ZIP `v0.1.1`                                        | ✅ Sprint 02-03                     |
| **v0.2**  | Interfaz gráfica                      | GUI, registros y DNIe al final                                    | ZIP web v0.2.1                      |
| **v0.3**  | Automatización                        | v0.3.0 actualizaciones, v0.3.1 arranque y v0.3.2 limpieza y disco | v0.3.1 finalizada en el repositorio |
| **v0.4+** | Windows desatendido + personalización | ISO, Rufus, selección web                                         | 📋 Futuro                           |

---

## Entregas

| Versión    | Contenido                            | Validación           | Logs           |
| ---------- | ------------------------------------ | -------------------- | -------------- |
| **v0.1.1** | Web + ZIP (`README`, `.bat`, `.ps1`) | ✅ VM Win11 (equipo) | ❌ No adjuntos |

---

## Contactos y recursos

- **Repo:** [Win-4-Win/Win4Win](https://github.com/Win-4-Win/Win4Win)
- **Org:** [Win-4-Win](https://github.com/Win-4-Win)
- **Tablero:** GitHub Projects (decisión 13)

---

**Última actualización:** 2026-12-09 (desde HISTORICO.md)
