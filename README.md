# Win4Win

**Automatiza la instalación y configuración de Windows 11** 🖥️

[![Estado](https://img.shields.io/badge/Estado-v0.2.1-blue)](docs/archivo/SCRIPT-HOJA-RUTA.md)
[![Licencia](https://img.shields.io/badge/Licencia-MIT-green)]()
[![Equipo](https://img.shields.io/badge/Equipo-3%20personas-orange)]()

## ¿Qué es Win4Win?

Una **web + scripts automatizados** que instalan y configuran un Windows 11 limpio en minutos, sin intervención manual. Perfecta para:

- 🏢 Empresas que desplieguen múltiples equipos
- 🎓 Centros educativos con laboratorios
- 👨‍💻 Desarrolladores que quieren un setup reproducible
- 🔧 Técnicos que reinstalan Windows frecuentemente

**No es** un instalador del SO; requiere Windows 11 ya instalado.

---

## ✨ Características

- **Web de presentación** — Interfaz retro terminal, accesible, responsive
- **Descargable versionado** — Paquete ZIP con todo lo necesario
- **Instalación automática** — `winget` + configuración de navegadores, DNIe, firma electrónica
- **Logs detallados** — Registro general y archivo de errores por ejecución
- **Sin activadores** — Software legítimo y gratuito/open source
- **Fases planificadas** — Mejoras futuras: limpieza, optimización de disco y Windows desatendido

## 🚀 Usar el instalador

Descarga el ZIP desde la web o desde [`scripts/download/Win4Win-v0.3.1.zip`](scripts/download/Win4Win-v0.3.1.zip) y sigue las instrucciones de `LEEME.txt`.

⚠️ **Requiere permisos de administrador en Windows 11.**

---

## 📦 Catálogo (v0.3.1)

| Categoría       | Programas                             |
| --------------- | ------------------------------------- |
| **Navegadores** | Firefox, Chrome, Brave                |
| **Multimedia**  | VLC, K-Lite Codec Pack, aTube Catcher |
| **PDF**         | Adobe Reader, PDFgear                 |
| **Compresión**  | WinRAR                                |
| **Admin. ES**   | DNIe, AutoFirma (firma digital)       |

Más detalles: [`docs/CATALOGO.md`](docs/CATALOGO.md)

---

## 🛣️ Hoja de ruta

| Versión    | Estado     | Contenido                                     |
| ---------- | ---------- | --------------------------------------------- |
| **v0.3.1** | Actual | Gestión automática del arranque del catálogo |
| **v0.3.2** | Próxima | Limpieza y optimización de disco |
| **v0.4.0** | 🔮 Futuro  | Windows 11 desatendido (USB/ISO)              |
| **v0.5.0** | 🔮 Futuro  | Elegir programas desde la web                 |
| **v1.0.0** | 🎯 Meta    | Estable y en producción                       |

Detalles: [`docs/archivo/SCRIPT-HOJA-RUTA.md`](docs/archivo/SCRIPT-HOJA-RUTA.md)

---

## 🛠️ Stack y tecnología

- **Frontend:** HTML5, CSS3, JavaScript vanilla (accesible, responsive, sin dependencias)
- **Backend:** PowerShell + `.bat` (instaladores nativos de Windows)
- **Gestor de paquetes:** `winget` (oficial de Microsoft)
- **Control de versiones:** Git + SemVer (v0.x mientras desarrollo)
- **Hosting:** Estático (sin servidor)

---

## 👥 Equipo

**Win4Win** es un proyecto final de DAW realizado por **3 estudiantes**:

- 🧑‍💻 Edu
- 🧑‍💻 Raúl
- 🧑‍💻 José

---

## 📄 Licencia

[MIT](LICENSE) — Libre para usar, modificar y distribuir.
