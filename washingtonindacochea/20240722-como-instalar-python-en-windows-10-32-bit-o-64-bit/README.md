# Cómo instalar python en Windows 10 (32 bit o 64 bit)

**Fuente:** https://washingtonindacochea.blogspot.com/2024/08/como-instalar-python-en-windows-10.html

---

Entre en:

<https://www.python.org/>

y de clic en:

Download - Windows

![](images/image_001.png)

y de clic en la versión que usted necesite, en mi caso voy a instalar la de 32 bit:

![](images/image_002.png)

descarguela e instálela, y marque las siguientes dos opciones:

  * Use admin privileges when installing py.exe
  * Add python.exe to PATH

![](images/image_003.png)

espere a que se instale y reinicie

Explicaciones:  

**Use admin privileges when installing py.exe** El uso de privilegios de administrador al instalar py.exe garantiza que la instalación se realice como administrador para evitar posibles problemas de permisos durante la instalación.

**Add python.exe to PATH** Agregar python.exe a PATH le permite usar Python en la línea de comando para ejecutar sus programas o usar el intérprete en la línea de comando. 

REINICIAR EL ORDENADOR

Después de reiniciado abra la CMD

en el buscador de windos escriba:

cmd

de ENTER y allí ejemplo si va a instalar algún paquete pip por ejemplo poner:

pip install requests

### Instalar PySide6 (o PyQt6)

### Si vas a desarrollar programas con interfaz gráfica de Qt necesitas el binding de Qt para Python, instalalo desde Power Shell:

### pip install PySide6   

o si vas o has desarrollado algún programa con PyQt (yo uso este porque tengo varios programas creados con PyQt6) debes instalar lo siguiente :

### pip install PyQt6 PyQt6-tools  

### ¿Puedo tener PySide6 y PyQt6 instalados al mismo tiempo? 

Sí, puedes, pero no es lo ideal. Ambos son bindings de Qt para Python, pero entran en conflicto si los usas en el mismo proyecto, porque exponen clases y módulos muy parecidos. Solo te instalado uno de los dos, puedes desinstalar cada uno de ellos así:

### pip uninstall PySide6

### 

### pip uninstall PyQt6 PyQt6-tools

###   

Consultas:

[1.1. Installing Python - The Python Guide (thepyguide.github.io)](https://thepyguide.github.io/getting-started/installing-python/)

[Installation - pip documentation v24.3.dev0 (pypa.io)](https://pip.pypa.io/en/latest/installation/) py -m ensurepip --upgrade
