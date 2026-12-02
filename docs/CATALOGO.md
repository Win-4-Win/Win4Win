# Catálogo de programas (fase inicial)

IDs de `winget` usados en el prototipo (`script/instalar_todo.ps1`). AutoFirma se instala por nombre y aTube Catcher por instalador `.exe` descargado. La guía del instalador distingue el ZIP v0.2.1 de la v0.3.0 en desarrollo. En ambas el DNIe se ejecuta al final. Ver [SCRIPT.md](SCRIPT.md).

| Categoría | Programa | ID winget (a verificar) | Configuración / extras |
|-----------|----------|-------------------------|------------------------|
| SO | Windows 11 | — | Instalación desatendida (fase posterior). |
| Navegador | Firefox | `Mozilla.Firefox` | Extensión Video DownloadHelper. |
| Navegador | Chrome | `Google.Chrome` | Extensión uBlock Origin Lite. |
| Navegador | Brave | `Brave.Brave` | — |
| Multimedia | K-Lite Codec Pack | `CodecGuide.K-LiteCodecPack.Standard` | — |
| Multimedia | VLC | `VideoLAN.VLC` | — |
| Multimedia | ATube Catcher | Sin verificar (posible descarga directa) | Revisar fuente oficial y licencia. |
| Utilidades | WinRAR | `RARLab.WinRAR` | Licencia propia (shareware). |
| PDF | Adobe Acrobat Reader | `Adobe.Acrobat.Reader.64-bit` | — |
| PDF | PDFgear | `PDFgear.PDFgear` | Gratuito. |
| Ofimática | LibreOffice | `TheDocumentFoundation.LibreOffice` (a verificar) | Sustituye a Office (decisión 12). |
| Administración ES | AutoFirma | Sin verificar (descarga oficial) | Requiere Java/certificados. |

## Alcance previsto inicialmente para la v1
- **Controladores DNIe:** se planteó excluirlos de la primera versión porque requerían un `.exe` descargado previamente. El instalador actual los descarga de la fuente oficial y verifica la firma Authenticode antes de ejecutarlos.

## Futuro
- Valorar alternativas gratuitas de código abierto (p. ej. LibreOffice en lugar de Office, 7-Zip en lugar de WinRAR). Pendiente de decidir.
- ArtCraft ([getartcraft.com](https://getartcraft.com), código en `github.com/storytold/artcraft`): según su web, es open source y gratuito, con dos productos: **ArtCraft Studio** (IA generativa de imagen/vídeo, de escritorio o web) y **Crafting Apps** (13 apps nativas de edición de imagen, ilustración vectorial, vídeo, maquetación, audio…) instaladas mediante **ArtCraft Launcher**. Pendiente de verificar: licencia exacta en el repositorio, si está en `winget`, instalación silenciosa, estabilidad y que los modelos de IA no requieran pago (el uso de modelos externos podría tener coste).
