# Pruebas del script 0.1.0

## Entorno

- Máquina virtual en VirtualBox.
- Ejecución de PowerShell como administrador.

## Prueba de instalación

Se ejecutó el script en un entorno en el que había que instalar los programas. Todas las instalaciones finalizaron correctamente:

- Firefox
- Google Chrome
- Brave
- K-Lite Codec Pack
- VLC
- WinRAR
- Adobe Acrobat
- PDFgear
- DNI electrónico (DNIe)
- AutoFirma
- aTube Catcher

### Incidencias

K-Lite Codec Pack, WinRAR y DNIe no añadieron automáticamente un acceso directo al escritorio. El resto de la prueba se completó correctamente.

## Prueba con los programas ya instalados

Se volvió a ejecutar el script teniendo ya instalados todos los programas de la lista. No se observaron comportamientos inesperados: el script indicó que el proceso se había completado.

## Resultado

Las dos pruebas se completaron correctamente. Queda anotada como mejora la creación automática de accesos directos al escritorio para K-Lite Codec Pack, WinRAR y DNIe.
