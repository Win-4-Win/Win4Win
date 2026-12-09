# Instalador de Win4Win

**Versión finalizada en el repositorio: v0.3.1.** Instala o actualiza las
aplicaciones del catálogo y aplica la configuración de navegadores y del
entorno. El [paquete v0.3.1](../scripts/download/Win4Win.zip) está disponible en el repositorio.
Consulta el [historial de cambios](SCRIPT-CHANGELOG.md).

## Gestión del arranque

El instalador aplica un paso automático
para el arranque del usuario actual. Busca en `Run` de `HKCU` ejecutables
de las aplicaciones que instala Win4Win, mediante rutas conocidas. El paso
conserva los controladores y las entradas que no puede identificar. Guarda un archivo
`.reg` por entrada desactivada en `respaldo_arranque`, dentro de los registros.
Para restaurarla, revisa el archivo y aplícalo desde la misma cuenta si la
aplicación aún no ha vuelto a crear la entrada. La selección y el respaldo se comprobaron con un Registro simulado. Falta validar en una VM.

Win4Win también busca las entradas de inicio de BraveUpdateCore y PDF Monitor en el Registro de todo el equipo. Solo las modifica si reconoce su ejecutable y guarda la clave original en el respaldo.

## Requisitos

- Windows 10 u 11 de 64 bits y Windows PowerShell 5.1.
- Conexión a Internet y App Installer con WinGet para instalar los paquetes del catálogo.
- Permisos de administrador en la sesión del usuario que va a recibir la configuración.

## Programas que instala

| Orden | Programa                                       | Método                                             |
| ----- | ---------------------------------------------- | -------------------------------------------------- |
| 1     | Mozilla Firefox                                | WinGet                                             |
| 2     | Google Chrome                                  | WinGet, con el MSI oficial de Google como respaldo |
| 3     | Brave                                          | WinGet                                             |
| 4     | K-Lite Codec Pack Standard                     | WinGet                                             |
| 5     | VLC                                            | WinGet                                             |
| 6     | WinRAR                                         | WinGet                                             |
| 7     | Adobe Acrobat Reader de 64 bits                | WinGet                                             |
| 8     | PDFgear                                        | WinGet                                             |
| 9     | AutoFirma                                      | WinGet                                             |
| 10    | aTube Catcher                                  | Descarga directa                                   |
| 11    | DNIe (componente para usar el DNI electrónico) | Descarga directa, después de los ajustes           |

## Flujo de instalación

1. **Preparación.** [Win4Win.bat](../scripts/Win4Win.bat) abre la [interfaz](../scripts/Win4Win-GUI-v0.3.1.ps1), que solicita permisos de administrador si hacen falta. Al pulsar **Iniciar instalación**, crea una carpeta de registros y ejecuta el [motor](../scripts/Win4Win-Motor-v0.3.1.ps1) en segundo plano con `-Silencioso`. El motor comprueba la disponibilidad de WinGet.
2. **Instalación y actualización.** Para los programas de WinGet de los puestos 1 a 10, el motor usa `winget upgrade` por ID exacto si detecta que ya están instalados, y los instala si faltan. Los instaladores directos se omiten cuando se detectan como instalados. El motor comprueba la firma Authenticode de los EXE y MSI descargados directamente.
3. **Configuración de navegadores.** Establece Google como página de inicio y de apertura en Chrome, Brave y Firefox. Configura la instalación de uBlock Origin Lite en Chrome y Video DownloadHelper en Firefox mediante políticas del navegador.
4. **Restauración opcional.** Si existe `copia_config` junto al motor, hace un respaldo del escritorio antes de copiar los elementos que faltan. También puede copiar accesos de la barra de tareas. Los anclajes dependen de Windows y los archivos de registro y de Inicio de la copia requieren revisión manual.
5. **Arranque.** Desactiva las entradas reconocidas del catálogo y guarda sus respaldos.
6. **DNIe.** Es el último paso, después de las demás aplicaciones y ajustes. Si Windows pide confirmar el editor del controlador, la instalación espera la respuesta antes de guardar el resultado final.
7. **Resultado.** Cada ejecución guarda `instalacion.log` con el registro general y `errores.txt` con los fallos, dentro de `%LOCALAPPDATA%\win4win\Registros`.

## Interfaz gráfica

La ventana muestra el estado general, la tarea activa y una barra con el porcentaje de pasos completados. El 100 % indica que el motor llegó al final, que puede incluir avisos o un reinicio pendiente. El mensaje final indica el resultado.

- **Iniciar instalación** ejecuta el catálogo completo. El botón y el cierre de la ventana quedan bloqueados durante la instalación.
- **Abrir registros** abre la carpeta de la última ejecución iniciada desde esa ventana. Antes de la primera ejecución abre la carpeta general de registros.

## Cómo usarlo

1. Para usar la v0.3.1, abre la carpeta [`scripts`](../scripts) del repositorio o extrae el paquete v0.3.1 completo.
2. Abre `Win4Win.bat` desde la carpeta correspondiente y acepta el aviso de administrador.
3. Pulsa **Iniciar instalación** y espera a que aparezca el resultado final.
4. Si hay avisos o errores, pulsa **Abrir registros** y consulta los archivos de registro. Reinicia Windows si la ventana lo solicita. Vuelve a abrir los navegadores para que carguen su configuración.
