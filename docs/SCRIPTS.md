# Scripts y distribución

El paquete disponible es [`scripts/download/Win4Win.zip`](../scripts/download/Win4Win.zip). Contiene `README.md`, [`exec-main-v0.1.1.bat`](../scripts/exec-main-v0.1.1.bat) y [`exec-main-v0.1.1.ps1`](../scripts/exec-main-v0.1.1.ps1); las instrucciones del paquete están en [`scripts/README.md`](../scripts/README.md). El resumen de versión y la hoja de ruta están en [VERSIONES.md](VERSIONES.md).

## Estado actual

- El PowerShell instala Firefox, Chrome, Brave, K-Lite Codec Pack, VLC, WinRAR, Adobe Acrobat Reader, PDFgear y AutoFirma mediante `winget`; además descarga DNIe y aTube Catcher desde URL configuradas.
- Configura inicio y extensiones de navegadores y ofrece restauración opcional del escritorio desde `copia_config`. Comprueba programas ya instalados, puede reintentar algunos errores de red y registra logs y CSV en `%ProgramData%\InstalarTodo`.
- Para instaladores externos comprueba la firma Authenticode. El lanzador inicia el PowerShell y propaga argumentos y código de salida.
- El equipo confirma que completó el paso 3 del sprint 03 en una VM Oracle VirtualBox con Windows 11, 4 núcleos y 4 GB de RAM. No se han adjuntado logs ni resultados detallados, así que no pueden auditarse aquí.

## Limitaciones y seguimiento

- El README incluido en el ZIP aún dice que no se ha ejecutado en Windows; esa afirmación es anterior a la confirmación del equipo. Los parámetros silenciosos de DNIe (`/silent`) y aTube Catcher (`/S`) siguen sin estar verificados.
- El instalador incluye DNIe, aunque la decisión vigente lo excluye del catálogo de la v1; consulta [CATALOGO.md](CATALOGO.md). Su presencia en el código no modifica el alcance aprobado.
- La URL de aTube Catcher y su licencia/fuente requieren revisión. Una firma válida no demuestra por sí sola que el proveedor sea confiable.
- Antes de distribuir, revisar el contenido del ZIP: sin datos personales, `copia_config` real ni binarios auxiliares. El ZIP de distribución es la excepción acordada a la regla general de no subir binarios.

La presencia de una función en el código no acredita por sí sola que se haya probado en Windows. El archivo [versionado detallado archivado](archivo/versionado-scripts.md) es histórico, no una descripción del paquete actual.
