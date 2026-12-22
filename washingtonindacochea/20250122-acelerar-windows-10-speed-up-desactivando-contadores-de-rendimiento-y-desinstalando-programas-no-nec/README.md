# Acelerar Windows 10 ( Speed Up ) desactivando contadores de rendimiento, y desinstalando Programas no necesarios y ajustando el rendimiento

**Fuente:** https://washingtonindacochea.blogspot.com/2025/07/acelerando-windows-10-desabilitando-contadores-de-desempeno-y-apps.html

---

Hace muchos años atrás cuando yo usaba Windows XP, para acelerarlo hacerlo más liviano yo usaba el programa **Exctrlst.exe** así como se explica en:

**Two-Minute Drill: Disabled performance counters and Exctrlst.exe**  
<https://techcommunity.microsoft.com/blog/askperf/two-minute-drill-disabled-performance-counters-and-exctrlst-exe/374538>

de la cual hice una traducción al español:

**Contadores de rendimiento deshabilitados y Exctrlst.exe**  
<https://mensajes-de-programas.blogspot.com/2025/07/contadores-de-rendimiento.html>

## Cree un punto de restauración

En Windows 10 en el buscador escriba

Crear un punto de restauración

![](images/image_001.png)

y cree un punto de restauración:

![](images/image_002.png)

### ⚠️ Advertencia

Es **absolutamente necesario crear un punto de restauración** antes de seguir este tutorial. Este contenido está dirigido exclusivamente a **usuarios avanzados**, con conocimientos sólidos en informática.

**Si usted es una persona impaciente, que desea resultados rápidos sin leer ni comprender lo que hace, le ruego que no continúe.** Este tipo de procedimientos, si se realizan de forma incorrecta, pueden deshabilitar funciones o servicios que más adelante podrían ser necesarios para que ciertos programas funcionen correctamente.

Siga este tutorial **solo si usted es alguien paciente, detallista, que verifica cada paso y que anota los cambios que realiza**, de modo que, si algo sale mal, pueda revertirlo con responsabilidad.

**Este tutorial está estrictamente prohibido para personas impulsivas o descuidadas.** No me hago responsable por daños causados por un uso indebido de la información aquí compartida.

### 📖 Versículos bíblicos para refleccionar

Dado que el problema de **la impaciencia y la falta de sabiduría al actuar** es común, estos versículos bíblicos son muy importantes:

  1. **Proverbios 19:2**

> “El alma sin ciencia no es buena, y aquel que se apresura con los pies, peca.”

  2. **Proverbios 14:15**

> “El simple todo lo cree; Mas el avisado mira bien sus pasos.”

  3. **Proverbios 21:5**

> “Los pensamientos del diligente ciertamente tienden a la abundancia; Mas todo el que se apresura alocadamente, de cierto va a la pobreza.”

  4. **Lucas 14:28**

> “Porque ¿quién de vosotros, queriendo edificar una torre, no se sienta primero y calcula los gastos, a ver si tiene lo que necesita para acabarla?”

- Versículos de la Reina Valera 1960 

**Para restaurar el sistema**

Para restaurarlo aquí les pongo un ejemplo, hay que elegir una fecha de un punto de restauración

![](images/image_003.png)

## Descarga

Hice un respaldo de este programa en mi cuenta de github:

<https://github.com/wachin/Windows-WachiManuales/tree/master/Windows_XP_velocidad_(lo_que_hizo_Wachin)>

allí lo mejor es que descargue el .zip del cual la contraseña es 123, y luego subalo a virustotal.como como siempre esto lo debemos hacer con cada ejecutable

**Nota**: Este programa ya no está disponible en la página de Microsoft

## Performance Counters List

Los siguientes son todos los contadores que están presentes en Windows 10 Una vez instalado ejecutarlo como Administrador con clic derecho: 

C:\Program Files\Resource Kit\exctrlst.exe

![](images/image_004.png)

y en la siguiente imagen abierto, y se ve seleccionado a PerfDisk y se ve en "Extensible Performance Counter" que está marcado:

![](images/image_005.png)

#### Performance counters habilitados

Los siguientes contadores de desempeño están activados en la instalación fresca de Windows 10 [descargado desde la página oficial de Microsoft](https://washingtonindacochea.blogspot.com/2025/06/windows-10-gratis-y-legal.html):

.NET CLR Data %systemroot%\system32\netfxperf.dll  
.NET CLR Networking 4.0.0.0 Data %systemroot%\system32\netfxperf.dll  
.NET CLR Networking Data %systemroot%\system32\netfxperf.dll  
.NET Data Provider for Oracle Data %systemroot%\system32\netfxperf.dll  
.NET Data Provider for SqlServer Data %systemroot%\system32\netfxperf.dll  
.NET Memory Cache 4.0 Data %systemroot%\system32\netfxperf.dll  
.NETFramework %systemroot%\system32\mscoree.dll  
BITS C:\Windows\System32\bitsperf.dll  
Dnscache Not Found  
ESENT %systemroot%\system32\esentprf.dll  
Lsa C:\Windows\System32\Secur32.dll  
LSM C:\Windows\System32\perfts.dll  
MSDTC Bridge 4.0.0.0 %systemroot%\system32\NETFXPerf.dll  
MSDTC %systemroot%\system32\msdtcuiu.dll  
MSSCNTRS %systemroot%\system32\msscntrs.dll  
NetBT Not Found  
Perf Disk %SystemRoot%\System32\perfdisk.dll  
PerfNet %SystemRoot%\System32\perfnet.dll  
PerfOS %SystemRoot%\System32\perfos.dll  
PerfProc %SystemRoot%\System32\perfproc.dll  
rdyboost %systemroot%\system32\sysmain.dll  
Remote Access C:\Windows\System32\rasctrs.dll  
SMSvcHost 4.0.0.0 %systemroot%\system32\NETFXPerf.dll  
Spooler C:\Windows\System32\winspool.dll  
TapiSrv %SystemRoot%\System32\tapiperf.dll  
Tcpip %SystemRoot%\System32\Perfctrs.dll  
TermService C:\Windows\System32\perfts.dll  
UGatherer %systemroot%\system32\msscntrs.dll  
UGTHRSVC %systemroot%\system32\msscntrs.dll  
usbhub %SystemRoot% \system32\usbperf.dll  
Windows Workflow Foundation 4.0.0.0 %systemroot%\system32\NETFXPerf.dll  
WmiApRpl %systemroot%\system32\wbem\wmiaprpl.dll  
WSearchldxPi %systemroot%\system32\tquery.dl

## Ve el rendimiento de tu ordenador en la memoria RAM antes de desactivar algunos de los contadores de desempeño

Has una captura de pantalla del Rendimiento de la memoria RAM en tu ordenador para que veas el antes y el después

Da clic derecho en la barra de tareas y clic en "Administrador de tareas"

**Antes**

![](images/image_006.png)

se ve un consumo del 59% y este ordenador tiene una memoria de 8GB pero como ven allí dice disponible 7,9GB de memoria RAM. La memoria ocupa 4,7 GB

También se pueden usar herramientas como [Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) o [LatencyMon](https://www.resplendence.com/downloads).

## **Puedes desactivar con seguridad los siguientes contadores si no usas sus funciones**

Desactivar contadores de rendimiento en Windows 10 puede liberar algo de recursos, especialmente en sistemas con poca RAM o en SSDs pequeños. **Sin embargo, no todos los contadores son seguros de deshabilitar**, ya que algunos están ligados a funcionalidades clave del sistema.

### **des desactivar con seguridad los siguientes contadores si no usas sus funciones:**

* * *

#### 🧹 **.NET y servicios relacionados con desarrollo y bases de datos**

Si no usas software empresarial, Visual Studio, IIS, SQL Server, o servidores .NET:

  * `.NET CLR Data`  
 _(Usado por apps .NET que acceden a bases de datos)  
![](images/image_007.png)

  * `.NET CLR Networking`  
 _(Apps .NET con acceso a red, como servicios empresariales o de intranet)_

  * `.NET CLR Networking 4.0.0.0`  
 _(Idem anterior, versión más moderna)_

  * `.NET Data Provider for Oracle`  
 _(Software que accede a bases Oracle desde .NET, como ERPs empresariales)_

  * `.NET Data Provider for SqlServer`  
 _(Software con backend SQL Server, como aplicaciones de gestión y contabilidad)_

  * `.NET Memory Cache 4.0 Data`  
 _(Apps empresariales que usan caché en memoria, como servidores web)_

  * `.NETFramework`  
 _(Cualquier app compilada en .NET puede requerirlo, como AutoCAD, Revit, etc.)_

  * `MSDTC Bridge 4.0.0.0`  
 _(Usado por servicios distribuidos de transacción: SQL Server, BizTalk Server)_

  * `SMSvcHost 4.0.0.0`  
 _(Windows Communication Foundation, usado por servicios empresariales)_

  * `Windows Workflow Foundation 4.0.0.0`  
 _(Solo útil si ejecutas flujos de trabajo .NET, como SharePoint Server)_

* * *

#### 📡 **Servicios de red innecesarios para la mayoría de usuarios domésticos**

  * `Remote Access`  
 _(Sólo útil si usas Conexión de acceso telefónico o VPN por rasdial.exe)_

  * `TapiSrv`  
 _(Servicios de telefonía por módem o VoIP muy antiguos, casi en desuso)_

  * `NetBT`  _(Not Found)_  
_(Compatibilidad con nombres NetBIOS sobre TCP/IP; hoy casi en desuso)_

  * `Dnscache`  _(Not Found)_  
_(Algunas apps pueden usarlo, pero si no existe, ya está deshabilitado)_

* * *

#### 🧠 **Indexación, búsqueda y caché**

  * `UGatherer`  
 _(Relacionado con el servicio de búsqueda de Windows y Office)_

  * `UGTHRSVC`  
 _(Ídem anterior)_

  * `WSearchldxPi`  
 _(Índice de búsqueda y consultas en Windows Explorer y Outlook)_

  * `rdyboost`  
 _(Solo útil si usas ReadyBoost con una memoria USB, obsoleto en PCs modernas)_

* * *

#### 🖨️ **Servicios de impresión**

  * `Spooler`  
 _(Si no tienes impresoras ni PDF printers como Foxit, PDFCreator, etc.)_

* * *

#### 🧱 **Servicios internos avanzados o empresariales**

  * `ESENT`  
 _(Motor de base de datos interno de Windows, usado por Outlook, Windows Search, Windows Mail)_

  * `MSDTC`  
 _(Coordinador de transacciones distribuidas: usado por SQL Server, SharePoint)_

  * `Lsa`  
 _(Servicios de autenticación; evitar desactivar si usas cuentas Microsoft o redes corporativas)_

  * `LSM`  
 _(Gestión de sesiones locales, usado por Escritorio Remoto o Fast User Switching)_

  * `TermService`  
 _(Servicios de Escritorio remoto; si no usas RDP, puedes desactivarlo)_

  * `WmiApRpl`  
 _(Solo si no usas apps que monitorean el sistema vía WMI, como HWMonitor, AIDA64, Open Hardware Monitor)_

  * `usbhub`  
 _(Recolección de datos sobre dispositivos USB; innecesario si no diagnosticas problemas USB)_

* * *

### ❗️ **No desactivar estos contadores**:

Estos son necesarios para el correcto funcionamiento del sistema o de programas comunes:

  * `PerfDisk`  
 _(Monitorea discos físicos y lógicos, usado por el Monitor de recursos,[CrystalDiskInfo](https://sourceforge.net/projects/crystaldiskinfo/), etc.)_

  * `PerfNet`  
 _(Monitor de red, usado por el Administrador de tareas, netstat visual, etc.)_

  * `PerfOS`  
 _(Usado por herramientas como[AMP WinOFF](https://ampsoft.net/utilities/WinOFF.php), y por el Monitor de rendimiento de Windows — **NO desactivar**)_

  * `PerfProc`  
 _(Usado por Administrador de tareas y herramientas como Process Explorer, etc.)_

  * `Tcpip`  
 _(Muestra estadísticas del protocolo TCP/IP; usado por firewalls, antivirus, apps de red como Wireshark)_

  * _BITS  
_ _(Usado por Windows Update, OneDrive, instaladores como Chrome y antivirus Background Intelligent Transfer Service) → Este es utilizado por[MediaCreationTool](https://washingtonindacochea.blogspot.com/2025/06/windows-10-gratis-y-legal.html) para descargar los archivos de instalación de Windows desde los servidores de Microsoft._

### Reinicia para ver los cambios:

  * Reinicia después de aplicar los cambios para validar mejoras.

#### Después de deshabilitar varios contadores de desempeño

En la siguiente imagen podemos ver que la memoria ahora sólo ocupa 3,1 GB de memoria RAM:

![](images/image_008.png)  

antes ocupaba 4,7GB entonces:

4,7 - 3,1 = 1,6 GB libres

esto es importante en un ordenador que tuviera por ejemplo 4GB de RAM

Además notarán una mejoría en la rapidez de abrir programas y cargar archivos por ejemplo en Inkscape, Gimp, LibreOffice y otros

#### **Cuales deshabilité yo**

Bajo mi propia responsabilidad desativé todos menos estos:

BITS  
PerfDisk  
PerfNet  
PerfOS  
PerfProc  
Tcpip  
usbhub

O sea también sabilité WSearchldxPi el cual es para buscar archivos, este si usted es una persona que busca muchos archivos lo mejor es que no lo deba desactivar

## Desinstala programas no necesarios con O&O AppBuster

O&O AppBuster es una herramienta gratuita que te permite eliminar eficazmente aplicaciones no deseadas de tu sistema Windows. Te da control total sobre las aplicaciones instaladas, lo que te permite liberar espacio en tu PC desinstalando las que ya no necesitas. Además, si eliminas una aplicación accidentalmente, O&O AppBuster te permite recuperarla fácilmente. Puedes usarla en cualquier momento, no solo después de configurar Windows 10 u 11, lo que la convierte en una herramienta versátil para la gestión de aplicaciones.

<https://www.oo-software.com/en/ooappbuster>

descargalo y ejecútalo y da clic en RECOMMENDATION:

![](images/image_009.png)

vea en **remove** y desinstale aplicaciones que no va a usar

Crea un punto de restauración antes de desinstalar algun porgrama:

![](images/image_010.png)

## Ajustar el rendimiento del ordenador

Si usted tiene un ordenador con bajos recursos y todo vaya muy lento también puede hacer lo siguiente. Escriba la palabra:

rendimiento

en el buscador:

![](images/image_011.png)

da clic en Ajustar para a obtener el mejor rendimiento:

![](images/image_012.png)

luego marca:

  * Mostrar sombras bajo las ventanas
  * Mostrar vistas en miniatura en lugar de iconos
  * Suavizar bordes para las fuentes de pantalla

![](images/image_013.png)  

y da clic en Aplicar y Aceptar. Con esto no afectamos las fuentes tipográficas para que se vean bien y tampoco perdemos la vista previa de las imagenes. Con esto quedará más rápida

### En Windows 10 ya no tengo vista previa de las imagenes del explorador de archivos, no se qué habrá pasado

En caso de que **no se muestren las vistas previas de imágenes (thumbnails)** en el Explorador de archivos de Windows 10 es común sobre todo después de aplicar ciertas optimizaciones o configuraciones del sistema, para dejarlo como estaba hacer esto:

Pasos para solucionarlo

  1. Abre cualquier carpeta.
  2. Aplasta la tecla **"Alt"** y haz clic en **"Herramientas > Opciones de carpeta > Ver"**.
  3. En la ventana de **Configuración avanzada**:
     * **Desmarca** la casilla: 🔲 **"Mostrar siempre iconos, nunca miniaturas"**
  4. Clic en **Aplicar** y luego en **Aceptar**.

![](images/image_014.png)

Y con esto estará restaurado la vista previa de imagenes en el administrador de archivos

Dios les bendiga

### CONSULTAS

**Performance Counters**  
<https://learn.microsoft.com/en-us/windows/win32/perfctrs/performance-counters-portal>

**O &O AppBuster: Free uninstaller for unwanted apps**  
<https://www.oo-software.com/en/ooappbuster>

**List and Search Windows Performance Counters in Powershell**  
<https://learn.microsoft.com/en-us/sysinternals/downloads/pslist>
