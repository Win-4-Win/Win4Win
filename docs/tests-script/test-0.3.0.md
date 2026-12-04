# Pruebas del script 0.3.0

## Entorno

- Ejecución del script desde PowerShell.
- Interfaz gráfica (GUI) con una barra de progreso y el porcentaje de instalación.

## Prueba de instalación

Se probaron los mismos programas que en la versión 0.2.0:

- Firefox, con la extensión Video DownloadHelper instalada por defecto.
- Google Chrome, con la extensión uBlock instalada por defecto.
- Brave
- K-Lite Codec Pack
- VLC
- WinRAR
- Adobe Acrobat
- PDFgear
- DNI electrónico (DNIe)
- AutoFirma
- aTube Catcher

La barra de progreso se completa a medida que se instalan los programas. Además, la interfaz indica el nombre del programa que se está instalando y el porcentaje alcanzado; por ejemplo: «Instalando Google Chrome: 20 %».

## Incidencias

- La instalación del DNIe requiere intervención del usuario: hay que confirmar con «Sí» para forzar su instalación o elegir «No» para omitirla. No se instala automáticamente.
- K-Lite Codec Pack, WinRAR y DNIe siguen sin añadir automáticamente un acceso directo al escritorio.

## Resultado

La prueba se completó correctamente. Los programas se instalaron bien, teniendo en cuenta que la instalación del DNIe requiere elegir manualmente si se instala o se omite.
