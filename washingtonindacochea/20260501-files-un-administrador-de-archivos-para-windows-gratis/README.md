# Files, un administrador de archivos para Windows, gratis

**Fuente:** https://washingtonindacochea.blogspot.com/2026/05/files-un-exelente-administrador-de-archivos-para-windows-gratis.html

---

Dice en su página Web:

<https://files.community/>

![](images/image_001.png)

“Un explorador de archivos elegante y de código abierto, creado para Windows y diseñado para ayudarte a organizar archivos y carpetas con facilidad”

![](images/image_002.png)

Realiza varias tareas a la vez con pestañas. Gestiona fácilmente varias carpetas en una sola ventana usando pestañas. Cambia entre pestañas con un clic o un atajo de teclado para aumentar tu productividad.

### Instalacion

El programa se lo puede comprar en la Windows Store pero también se lo puede usar gratis si se lo descarga desde un usuario que lo ha compilado:

<https://github.com/HuanJin0309/Files/releases>

![](images/image_003.png)

pero primero hay que subirlo a virustotal.com

![](images/image_004.png)

está limpio

### Compilarlo uno mismo

Se lo puede compilar directamente desde la página del desarrollador:

<https://github.com/files-community/Files/releases>

pero ahi se dificulta

## Cómo instalar Files Sideload en Windows 10 y Windows 11

Las versiones **Sideload** de Files no están firmadas con un certificado reconocido por Microsoft. Por ello, antes de instalar el paquete **MSIX** es necesario instalar el certificado que proporciona el desarrollador.

### 1. Descargar los archivos

Desde la página de Releases descarga los siguientes tres archivos:

  * `Files.Package-xxxxxxxx.appinstaller`
  * `Files.Package-xxxxxxxx.msixbundle`
  * `Files_SelfSigned-xxxxxxxx.cer`

Colócalos todos en una misma carpeta.

* * *

## 2. Abrir Windows PowerShell como administrador

  1. Haz clic en el botón **Inicio**.
  2. Escribe:

    PowerShell

  3. Haz clic derecho sobre **Windows PowerShell**.
  4. Selecciona **Ejecutar como administrador**.

> **Importante:** Debe ser **Windows PowerShell** (el que viene con Windows), no **PowerShell 7**, ya que este último puede producir errores al instalar paquetes MSIX.

* * *

## 3. Ir a la carpeta donde descargaste los archivos

En el Explorador de archivos abre la carpeta donde están los tres archivos.

Haz clic en la barra de direcciones y copia la ruta.

Por ejemplo:

    C:\Users\TuUsuario\Downloads\Files

En PowerShell escribe:

Copy

    cd "C:\Users\TuUsuario\Downloads\Files"

o simplemente escribe:

Copy

    cd

deja un espacio y pega la ruta copiada desde el Explorador de archivos.

* * *

## 4. Instalar el certificado

Ejecuta los siguientes comandos:

Copy

    $Cert = Get-ChildItem *.cer

    Import-Certificate `
        -FilePath $Cert.FullName `
        -CertStoreLocation Cert:\LocalMachine\TrustedPeople

Si todo salió correctamente aparecerá un mensaje parecido a este:

    Thumbprint                                Subject
    ----------                                -------
    xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx  CN=Files.Sideload

* * *

## 5. Instalar el paquete MSIX

Ahora ejecuta:

Copy

    $Package = Get-ChildItem *.msixbundle

    Add-AppxPackage $Package.FullName

Si no aparece ningún mensaje de error, la instalación se habrá realizado correctamente.

* * *

## 6. Abrir Files

Haz clic en **Inicio**.

Busca:

    Files

y ejecútalo como cualquier otro programa instalado.

* * *

# Errores frecuentes

## Error 0x800B0109

    The root certificate of the signature in the app package or bundle must be trusted.

Este error aparece cuando no se ha instalado previamente el certificado (`.cer`).

La solución es instalar primero el certificado y luego volver a ejecutar:

Copy

    Add-AppxPackage $Package.FullName

* * *

## Error 0x80070005 (Acceso denegado)

    Access is denied.

Este error indica que PowerShell no se ejecutó como administrador.

Cierra PowerShell y vuelve a abrirlo usando la opción:

**Ejecutar como administrador**

* * *

## Error en PowerShell 7

Si utilizas **PowerShell 7** puedes obtener un mensaje parecido a:

    Operation is not supported on this platform.

La solución consiste en utilizar **Windows PowerShell** (la versión clásica incluida con Windows), ya que es la que proporciona compatibilidad completa con el módulo **Appx** encargado de instalar paquetes MSIX.
