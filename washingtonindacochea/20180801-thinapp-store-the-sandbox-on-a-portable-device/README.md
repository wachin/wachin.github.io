# ThinApp - Store the Sandbox on a Portable Device

**Fuente:** https://washingtonindacochea.blogspot.com/2018/08/thinapp-store-sandbox-on-portable-device.html

---

Quiero que una aplicación portable que hice con ThinApp cree sus carpetas y archivos de configuración en el mismo directorio donde la tengo, esto para borrarlos cuando yo quiera  

[Store the Sandbox on a Portable Device](https://www.blogger.com/null)

[You can use the ](https://www.blogger.com/null)SandboxPath parameter to set a portable device location for the sandbox. You can use any portable device, such as a USB drive, that appears as a disk drive in the My Computer system folder. A portable device location is useful to keep the sandbox data on the device where the application resides.

[For more information about the ](https://www.blogger.com/null)SandboxPath parameter, see “SandboxPath” parameter in ThinApp Package.ini Parameter Reference Guide..

[Store the sandbox in the same directory on a USB drive where the executable file resides](https://www.blogger.com/null)

1 |  [Open the ](https://www.blogger.com/null)Package.ini file.  
---|---  

2 |  [Under the ](https://www.blogger.com/null)SandboxName parameter, set the SandboxPath parameter to this value.  
---|---  

[SandboxName=Mozilla Firefox 3.0](https://www.blogger.com/null)

[SandboxPath=.](https://www.blogger.com/null)

[For example, if ](https://www.blogger.com/null)Mozilla Firefox 3.0 is the value of the SandboxName parameter, the captured Firefox application creates the Mozilla Firefox 3.0 sandbox in the same directory that Firefox runs from.

Ejemplo le puse así a OpenShot  

;-------- General Purpose Parameters ----------  
SandboxName=OpenShot Video Editor 2.4.2  
SandboxPath=.  
InventoryName=OpenShot Video Editor 2.4.2  
;PermittedGroups=Administrators;Remote Desktop Users  
;RemoveSandboxOnExit=1  
;SandboxNetworkDrives=1  
;SandboxRemovableDisk=1  
;VirtualizeExternalOutOfProcessCOM=0  
