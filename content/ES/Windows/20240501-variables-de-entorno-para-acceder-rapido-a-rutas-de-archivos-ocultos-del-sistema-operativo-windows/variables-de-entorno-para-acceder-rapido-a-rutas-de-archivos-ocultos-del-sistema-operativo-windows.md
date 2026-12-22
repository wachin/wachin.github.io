# Variables de entorno para acceder rápido a rutas de archivos ocultos del Sistema Operativo Windows

**Fuente:** https://washingtonindacochea.blogspot.com/2024/05/variables-de-entorno-de-windows-para-rapido-a-rutas-del-sistema.html

---

Las variables de entorno son valores dinámicos almacenados por el sistema operativo que pueden ser utilizados por aplicaciones y procesos en ejecución. Estas variables proporcionan información sobre el entorno de trabajo de un sistema informático, como la configuración del sistema, la ubicación de archivos, las preferencias del usuario, etc. 

Las aplicaciones y los programas pueden acceder a estas variables de entorno para adaptar su comportamiento según el entorno en el que se estén ejecutando. Por ejemplo, una variable de entorno puede indicar la ubicación de las bibliotecas compartidas necesarias para ejecutar un programa, o puede especificar la ubicación de los archivos de configuración de una aplicación.

En sistemas operativos como Windows, Linux y macOS, las variables de entorno pueden configurarse tanto a nivel de sistema como a nivel de usuario, lo que permite una personalización flexible del entorno de trabajo.Las siguientes son las de Windows (creo que muchas podrán servir para 7 u 8)

## Windows 11 (and 10) variables de entorno predeterminadas

VARIABLE| WINDOWS 10 AND WINDOWS 11  
---|---  
%ALLUSERSPROFILE%| C:\ProgramData  
%APPDATA%| C:\Users\\{username}\AppData\Roaming  
%COMMONPROGRAMFILES%| C:\Program Files\Common Files  
%COMMONPROGRAMFILES(x86)%| C:\Program Files (x86)\Common Files  
%CommonProgramW6432%| C:\Program Files\Common Files  
%COMSPEC%| C:\Windows\System32\cmd.exe  
%HOMEDRIVE%| C:\  
%HOMEPATH%| C:\Users\\{username}  
%LOCALAPPDATA%| C:\Users\\{username}\AppData\Local  
%LOGONSERVER%| \\\\{domain_logon_server}  
%PATH%| C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem  
%PathExt%| .com;.exe;.bat;.cmd;.vbs;.vbe;.js;.jse;.wsf;.wsh;.msc  
%PROGRAMDATA%| C:\ProgramData  
%PROGRAMFILES%| C:\Program Files  
%ProgramW6432%| C:\Program Files  
%PROGRAMFILES(X86)%| C:\Program Files (x86)  
%PROMPT%| $P$G  
%SystemDrive%| C:  
%SystemRoot%| C:\Windows  
%TEMP%| C:\Users\\{username}\AppData\Local\Temp  
%TMP%| C:\Users\\{username}\AppData\Local\Temp  
%USERDOMAIN%| Userdomain associated with current user.  
%USERDOMAIN_ROAMINGPROFILE%| Userdomain associated with roaming profile.  
%USERNAME%| {username}  
%USERPROFILE%| C:\Users\\{username}  
%WINDIR%| C:\Windows  
%PUBLIC%| C:\Users\Public  
%PSModulePath%| %SystemRoot%\system32\WindowsPowerShell\v1.0\Modules\  
%OneDrive%| C:\Users\\{username}\OneDrive  
%DriverData%| C:\Windows\System32\Drivers\DriverData  
%CD%| Outputs current directory path. (Command Prompt.)  
%CMDCMDLINE%| Outputs command line used to launch current Command Prompt session. (Command Prompt.)  
%CMDEXTVERSION%| Outputs the number of current command processor extensions. (Command Prompt.)  
%COMPUTERNAME%| Outputs the system name.  
%DATE%| Outputs current date. (Command Prompt.)  
%TIME%| Outputs time. (Command Prompt.)  
%ERRORLEVEL%| Outputs the number of defining exit status of previous command. (Command Prompt.)  
%PROCESSOR_IDENTIFIER%| Outputs processor identifier.  
%PROCESSOR_LEVEL%| Outputs processor level.  
%PROCESSOR_REVISION%| Outputs processor revision.  
%NUMBER_OF_PROCESSORS%| Outputs the number of physical and virtual cores.  
%RANDOM%| Outputs random number from 0 through 32767.  
%OS%| Windows_NT  

Voy a usar %LOCALAPPDATA% para acceder más rapido al lugar donde están unos archivos de configuración de WPS Office

![](images/image_001.png)

Esta entrada la hice porque la necesitaba para:

**Cómo instalar WPS Office 2020 para ordenadores de bajos recuros, versión 11.2.0.9684 en Windows 7, 8, 10 (32 y 64 bit)**  
<https://washingtonindacochea.blogspot.com/2024/03/instalar-wps-office-2020-version-11.2.0.9684.html>

**CONSULTAS**

**Complete list of environment variables on Windows 10, 11**  
<https://pureinfotech.com/list-environment-variables-windows-10/>
