# Activa Windows gratis después de formatear, Recupera la licencia OEM desde la BIOS

**Fuente:** https://washingtonindacochea.blogspot.com/2026/03/tu-laptop-tiene-una-licencia-de-windows-guardada-dentro.html

---

![](images/image_001.jpg)

Durante mucho tiempo, las laptops y computadoras de escritorio que venían con Windows preinstalado traían una etiqueta física pegada en la parte inferior del equipo. En esa etiqueta aparecía la clave de producto de Windows, también conocida como serial o licencia. Si alguna vez viste esa pegatina, sabes de qué hablo.

Sin embargo, desde aproximadamente 2012 en adelante, los fabricantes de computadoras (Dell, HP, Lenovo, ASUS, Acer, entre otros) dejaron de pegar esa etiqueta. ¿Por qué? Porque encontraron una solución más segura y elegante: **guardar la licencia directamente dentro del hardware del equipo**, específicamente en la BIOS o UEFI (el firmware que controla el arranque del equipo).

Esto significa que si tú compraste una laptop moderna con Windows preinstalado, es muy probable que la licencia original esté guardada dentro de tu equipo, aunque nunca hayas visto un serial escrito en ningún lado.

# **Guía completa:** cómo recuperar la licencia de Windows guardada en la BIOS (UEFI) y activar Windows después de reinstalar el sistema.

## Cómo funciona realmente la activación de Windows en laptops modernas

Para entender mejor este tutorial, es útil saber qué ocurre cuando instalas Windows en una laptop moderna.

La mayoría de equipos actuales guardan la licencia en la **BIOS / UEFI**.  
Cuando instalas Windows desde el instalador oficial, ocurre algo como esto:

    BIOS / UEFI del equipo
            ↓
    Contiene la clave OEM de Windows
            ↓
    El instalador de Windows detecta esa clave
            ↓
    Se instala automáticamente la edición correcta
            ↓
    El equipo se conecta a Internet
            ↓
    Microsoft verifica la clave
            ↓
    Windows queda ACTIVADO

> **Nota**: Si durante la instalación se elige una **edición diferente**, la activación puede fallar, pero se puede arreglar después.

* * *

# El problema: formatear sin saber esto

Muchas personas que formatean su computadora por su cuenta cometen un error común: descargan Windows desde la página oficial de Microsoft, lo instalan, y luego se encuentran con que Windows **no se activa automáticamente**.

Esto les genera dudas:

  * ¿Mi computadora no tenía licencia original?
  * ¿Tengo que comprar una licencia nueva?
  * ¿El técnico o persona que me la vendió me engañó?

La respuesta, en la mayoría de los casos, es que **sí tienen licencia original**, solo que no saben cómo recuperarla.

* * *

# Cómo abrir PowerShell como Administrador

Para ejecutar los comandos que vamos a usar en este tutorial, es necesario abrir **PowerShell con permisos de administrador**.

Haz lo siguiente:

  1. Haz clic en el botón **Inicio** de Windows.
  2. Escribe la palabra:

    PowerShell

  3. En el resultado que aparece (**Windows PowerShell**), haz **clic derecho** sobre él.
  4. Selecciona la opción:

    Ejecutar como administrador

  5. Windows mostrará un mensaje preguntando si deseas permitir que la aplicación haga cambios en el equipo. Haz clic en **Sí**.

Ahora PowerShell se abrirá con permisos de administrador y podrás ejecutar comandos del sistema.

* * *

# Cómo saber si tu licencia está guardada en la BIOS

Una vez que tienes PowerShell abierto como administrador, escribe el siguiente comando:

Copiar

    (Get-WmiObject -query 'select * from SoftwareLicensingService').OA3xOriginalProductKey

y presiona **Enter**.

* * *

## ¿Qué puede pasar?

### Caso 1 — Aparece una clave

Por ejemplo:

Copiar

    XXXXX-XXXXX-XXXXX-XXXXX-XXXXX

¡Felicidades! Tu licencia original está guardada dentro del hardware de tu equipo.

Puedes usar esa clave para activar Windows si coincide con la versión de Windows a que pertenece.

* * *

### Caso 2 — No aparece nada

Si el comando no muestra ninguna clave, pueden ocurrir dos cosas:

  * Tu equipo **no tiene licencia OEM en la BIOS**
  * Tu equipo usa **activación digital**

En ese caso debes contactar al fabricante o revisar la activación digital de Windows.

* * *

⚠ **Nota de seguridad**

Si aparece una clave, **no la publiques en internet ni en redes sociales**. Esa clave es única para tu equipo.

* * *

# Cómo activar Windows con esa licencia

En el mismo PowerShell abierto como administrador, ejecuta los siguientes comandos **uno por uno**.

## Instalar la clave

Copiar

    slmgr /ipk XXXXX-XXXXX-XXXXX-XXXXX-XXXXX

(Reemplaza las X por tu clave)

Aparecerá un mensaje indicando que la clave se instaló correctamente.

> **Nota 1**: También se puede hacer de la siguiente manera, de clic en “**Inicio** ” de Windows y escriba “**Configuración** ”, y allí de clic en “**Activación** ” y de clic en “**Cambiar la clave del producto** ” y pegue allí esa clave que le salió (deberá de copiarla)

> **Nota 2**: Pero en caso de que no se pueda y salga algún mensaje de error, más abajo están las indicaciones de lo que hay que hacer.

* * *

## Activar Windows

Copiar

    slmgr /ato

Windows intentará activarse con los servidores de Microsoft, saldrá en mensaje en caso de lograrlo

Luego puedes verificarlo dando clic en el botón Inicio de Windows y escribiendo:

    Configuración

dale clic y aparecerán varias opciones del sistema operativo, allí habrá un buscador, allí escribe la palabra:

    activación

da clic en una de las opciones y revisa y debe decir:

**Windows está activado …**

* * *

# El equipo donde probé este tutorial: Dell Inspiron 14 3481

Este tutorial lo realicé en una laptop:

    Dell Inspiron 14 3481

En esa laptop instalé **Windows 10 Home** descargándolo desde la página oficial de Microsoft:

<https://www.microsoft.com/es-es/software-download/windows10>

Siguiendo los pasos de este otro tutorial que escribí:

<https://washingtonindacochea.blogspot.com/2025/06/windows-10-gratis-y-legal.html>

Después de instalar Windows ejecuté el comando que te expliqué y apareció la clave almacenada en la BIOS.

Luego ejecuté los comandos de activación y **Windows se activó correctamente**.

* * *

# Un caso diferente que me ocurrió con otra laptop: Dell Latitude 13 3380

También probé este procedimiento en otra laptop, la:

    Dell Latitude 13 3380

En esta laptop instalé **Windows 10 Home** usando la herramienta **Media Creation Tool** de Microsoft.

Durante la instalación elegí manualmente la edición de Windows de esta lista:

    Windows 10 Home x64
    Windows 10 Home N x64
    Windows 10 Home Single Language x64
    Windows 10 Education x64
    Windows 10 Education N x64
    Windows 10 Pro x64
    Windows 10 Pro N x64

📷

![](images/image_002.png)

Yo elegí la edición **“Windows 10 Home”**

Después de instalar Windows ejecuté el comando para recuperar la clave desde la BIOS y apareció la clave (en vez de ella pongo X):

Copiar

    XXXXX-XXXXX-XXXXX-XXXXX-XXXXX

Luego intenté instalar la clave ejecutando:

Copiar

    slmgr /ipk XXXXX-XXXXX-XXXXX-XXXXX-XXXXX

Pero en una ventanita Windows mostró este error:

    Error: 0xC004F069
    En un equipo que ejecute una edición de Microsoft
    Windows distinta de Core Edition, ejecute 'slui.exe 0x2a 0xC004F069
    para mostrar el texto de error.

📷

![](images/image_003.png)

Esto significa que en la versión de Windows instalada no funciona la clave que está guardada en la BIOS

* * *

# Cómo ver qué tipo de licencia tiene tu Windows (Opcional)

Además de recuperar la clave almacenada en la BIOS, Windows también permite ver **información detallada sobre el tipo de licencia que está usando el sistema** (esto es opcional, si desea saltelo).

Para hacerlo, abre **PowerShell como administrador** y ejecuta el siguiente comando:

Copiar

    slmgr /dlv

Después de presionar **Enter**, aparecerá una ventana con información detallada sobre la licencia de Windows. En mi caso apareció:

Copiar

    Versión del Servicio de licencias de software: 10.0.19041.6456
    Nombre: Windows(R), Core edition
    Descripción: Windows (R) Operating System, RETAIL channel
    Id. de activación: 2b1f36bb-c1cd-4306-bf5c-a0367c2d97d8
    Id. de aplicación:
    55c92734-d682-4d71-983e-d6ec3f16059f
    PID extendido: 03612-03261-000-000000-00-12298-19045.0000-1782025
    Canal de clave de producto: Retail
    Id. de instalación:
    218645330122905572354436313151736633627191805811406265732026803
    URL de la licencia de uso:
    [https://activation-v2.sls.microsoft.com/SLActivate](https://activation-v2.sls.microsoft.com/SLActivate) Product/SLActivateProd
    uct.asmx?configextension=Retail
    URL de validación:
    [https://validation-v2.sls.microsoft.com/SLWGA/slwga.asmx](https://validationv2.sls.microsoft.com/SLWGA/slwga.asmx)
    Clave de producto parcial: 8HVX7
    Estado de licencia: notificación
    Razón de la notificación: 0xC004F034.
    Recuento de rearmado de Windows restante: 1001
    Recuento de rearmados de SKU restantes: 1001
    Hora de confianza: 04/03/2026 10:18:24

📷

![](images/image_004.png)

Algo importante de esta imagen es donde dice:

Clave de producto parcial: **8HVX7**

esos son los cinco ultimos dígitos de una clave que se instaló para que funcione Windows gratuitamente con las restricciones de la versión gratis (no se pueden cambiar los temas, etc, etc, etc), no es la clave que está en la BIOS (si es que está en la BIOS claro)

* * *

## Información que muestra esta ventana (Opcional)

Esta ventana puede mostrar datos como:

  * edición de Windows
  * Canal de clave del producto
  * estado de activación
  * Clave de producto parcial
  * tipo de licencia
* * *

### El canal de licencia (Opcional)

Otro dato importante es el **Canal de clave del producto**, que puede aparecer como:

    OEM_DM

Esto significa que la licencia está **guardada en la BIOS** del equipo.

    RETAIL

Significa que Windows fue activado con una **licencia comprada por separado** y puede estar en la BIOS guardada.

    VOLUME_KMSCLIENT

Esto indica que el equipo usa **licencia corporativa por volumen**.

En ese caso Windows solo se activará cuando esté conectado a la red de la empresa que posee el servidor de activación.

* * *

# ¿Cuál es la solución si aparece ese error?

## SOLUCIÓN 1.- **Usa el solucionador de activación** (Recomendado)

Ve a:

**Configuración**

y escribe la palabra:

**ativación**

y puedes dar clic en:

**Solucionar problemas de activación**

o en:

**Solucionar problemas**

![](images/image_005.png)

y aparecerá una ventana en la que se observará que se está buscando la solución al problema. La siguiente imagen de abajo la tomé cuando ya se había completado el análisis, y como verán yo no podia activar la clave que estaba en la BIOS de esa laptop porque yo había instalado Windows 10 HOME y esa clave es para Windows 10 Pro: :

![](images/image_006.png)

entonces le di clic allí en **Actualizar la edición de Windows** y aparece una imagen:

![](images/image_007.png)

la imagen dice

> **Actualizar la edición de Windows** La actualización de la edición agregará nuevas características a Windows. Antes de empezar, asegúrate de guardar tu trabajo y cierra todas las aplicaciones. La actualización puede tardar unos minutos y el dispositivo se reiniciará. No podrás usar este dispositivo hasta que finalice el proceso. Lee los Términos de licencia del software de Microsoft **Iniciar**

y le di clic en iniciar y se reinició el ordenador (Laptop) y apareció la pantalla en azúl y vi en medio que se estaba descargando unas actualizaciones, y esperé y luego de un rato ingresó a Windows y

y en:

**Configuración**

y escribí la palabra:

**ativación**

y di clic en:

**Ver si Windows está activado**

Y vi que ya decía “Windows 10 Pro” y que estaba activado

## SOLUCIÓN 2.- **Reinstala la versión correcta de Windows (si lo anterior no funciona)**

Este paso no lo he hecho porque con el anterior con la herramienta de solucionar problemas de activación funcionó, pero estos son los pasos

  * Crea el USB con Media Creation Tool

**Nota**: Esta parte está en construccion todavía

### ⚠️ Riesgos y consideraciones

  * No intentes forzar claves genéricas de internet: muchas son inválidas o bloqueadas.

👉 Mi recomendación: primero prueba el **solucionador de problemas de activación**.

* * *

## Caso Extra — El equipo tenía una licencia corporativa

En algunos equipos empresariales (como muchas **Dell Latitude**, **HP EliteBook** o **Lenovo ThinkPad**) Windows se activa mediante un sistema de licencias corporativas.

Esto se llama **activación por volumen (KMS)**.

En ese sistema:

  * la empresa tiene un **servidor de activación interno**
  * los equipos se activan automáticamente cuando están conectados a la red de la empresa

Cuando el equipo sale de la empresa o se reinstala Windows en otro lugar (por ejemplo en casa), ese servidor ya no está disponible.

Por lo tanto **Windows no puede activarse**.

* * *

## En ese caso, ¿qué se puede hacer?

Tienes estas opciones.

### Opción 1 — Usar Windows sin activar

Windows funciona casi completamente aunque no esté activado.

Las limitaciones principales son:

  * aparece la marca de agua **“Activar Windows”**
  * no puedes personalizar algunos aspectos del sistema

Pero el sistema sigue funcionando normalmente.

* * *

### Opción 2 — Comprar una licencia de Windows

Si quieres que Windows quede activado correctamente, puedes comprar una licencia nueva y activarla como anteriormente se hizo.

* * *

# Los 3 tipos de licencias que pueden venir en una laptop

Algo muy importante que muchas personas no saben es que **no todas las laptops usan el mismo tipo de licencia de Windows**.

Existen principalmente tres tipos.

* * *

## 1️⃣ Licencia OEM almacenada en BIOS (OA3)

Este es el tipo más común en laptops domésticas.

La clave se guarda dentro del firmware **UEFI/BIOS**.

Este tipo de licencia es común en equipos como:

  * Dell Inspiron
  * HP Pavilion
  * Lenovo IdeaPad
  * ASUS VivoBook
* * *

## 2️⃣ Licencia digital

En este caso **no hay clave almacenada en la BIOS**.

La activación queda guardada en los servidores de Microsoft y asociada al hardware del equipo.

Cuando reinstalas Windows:

  * instalas la misma edición
  * te conectas a internet
  * Windows se activa automáticamente.
* * *

## 3️⃣ Licencias corporativas (KMS o volumen)

Este tipo de licencia es común en laptops empresariales como:

  * Dell Latitude
  * HP EliteBook
  * Lenovo ThinkPad

Estas licencias funcionan a través de servidores de activación de la empresa.

Cuando el equipo está dentro de la red de la empresa, Windows se activa automáticamente.

Pero si reinstalas Windows fuera de esa red, la activación puede fallar.

* * *

# ¿Por qué es importante tener Windows activado?

Muchas personas usan Windows sin activar porque piensan que funciona igual.

Y sí, en lo básico funciona, pero hay varias cosas que **no puedes hacer** con Windows sin activar:

  * Personalizar el fondo de pantalla
  * Cambiar los colores del sistema
  * Cambiar el tema de Windows
  * Cambiar la imagen de la pantalla de bloqueo
  * Acceder a algunas opciones de personalización

Además aparece la marca de agua:

    Activar Windows

en la esquina inferior derecha de la pantalla.

* * *

# ¿Esto aplica solo a Windows 10?

No.

Este método también funciona en:

  * Windows 10
  * Windows 11

siempre que el equipo tenga una licencia OEM almacenada en la BIOS.

* * *

Dios te bendiga.

* * *

# Referencias

Activar Windows  
<https://support.microsoft.com/es-es/windows/activar-windows-c39005d4-95ee-b91e-b399-2820fda32227>

💻 Como recuperar tu clave / licencia original de Windows  
<https://youtu.be/IKo-vPZKbQM?si=UpRgKtNyUUPqhQMG>

Solucionar la desactivación de la liciencia de Windows 11 al cambiar una memoria RAM  
<https://youtube.com/shorts/tRrrD70i_yM?si=bzp71iKdbki4v3Ay>

💻 Windows 10 | Como recuperar tu clave / licencia original de fábrica (BIOS)😯 ✅  
<https://youtu.be/jmSDjHDiRNw?si=eog9_jLA3wTN4ZSM>

NO TIENES LICENCIA DE WINDOWS (SOLUCIÓN LICENCIA DIGITAL SIN PROGRAMAS 2021)  
<https://youtu.be/JPcWyZaMAVI?si=w5QzUOtob4J1Y8kq>
