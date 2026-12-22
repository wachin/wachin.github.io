# Cómo instalar WPS Office 2020 para ordenadores de bajos recuros, versión 11.2.0.9684 en Windows 7, 8, 10 (32 y 64 bit)

**Fuente:** https://washingtonindacochea.blogspot.com/2024/03/instalar-wps-office-2020-version-11.2.0.9684.html

---

La otra vez me encontré varios enlaces de versiones de WPS Office para Linux de lo cual hice una entrada:

<https://facilitarelsoftwarelibre.blogspot.com/2022/06/encontre-unas-descargas-de-versiones-anteriores-de-wps-office-deb.html>

y allí además me encontré versiones de Windos, esta 11.2.0.9684 es una de ellas (sirve para 32 y 64 bit)

### ¿Por qué usar una versión antigua?

A la fecha que hago este tutorial es 2024 y la versión que les hago mención es del 2020, la uso porque es más liviana que la del 2024, esto en un ordenador de pocos recursos.

**DESCARGA**

Dar clic:

<https://wdl1.pcfg.cache.wpscdn.com/wpsdl/wpsoffice/download/11.2.0.9684/WPSOffice_11.2.0.9684.exe>

**Mirror:**

También tengo esta versión en unos respaldos mios:

<https://mega.nz/folder/r5MilYSQ#WoH8EqhImuEBSzL9vZ-DUA>

descargue el instalador .exe ejecútelo e instálelo:

.![](images/image_001.PNG)

elegir All in one mode o Multi-component Mode:

![](images/image_002.png)

Después que lo haya instalado desconéctese del internet para que el programa no se actualice automáticamente (ya le indico más abajo cómo hacer para que eso no pase)

luego de instalado ábralo. Cuando le salga la siguiente ventana no elija ningún plan al menos que vaya a comprar uno:

![](images/image_003.PNG)

también hay una parte que le pregutna si desea usar el modo todo en uno o ventanas por separado, pero no le pude tomar capturas de pantalla

Cree un documento, ejemplo uno de Word:

![](images/image_004.PNG)

**Probado en**

- Windows 10 ([Tiny 10](https://www.ardilu.com/descargar/tiny10https://archive.org/details/tiny-10_202301)) de 32 bit

- Windows 10 Pro mini OS 32 bit

Le puse en el título que también funcionaría en Windows 7, 8, pero no lo he probado, lo más probable es que funcione en Windows completos, es decir si usan un Windows Lite lo mas seguro es que no les funcione, pero igual pueden intentar, si usan un Windows Lite y no les funciona, pueden instalar <https://www.qt.io/offline-installers> pues eso contiene todas las dependencias para desarrollarlo.

### Desactivar la actualización automática

Para evitar que se actualice automáticamente a la versión posterior de WPS, en el buscador de Windows en

C:

![](images/image_005.png)

escriba:

wpsupdate

y aparecerá así y borre los dos archivo :

![](images/image_006.png)

en caso de que no encuentre el archivo l ruta que debemos de encontrar es esta:

C:\Users\tuusuario\AppData\Local

para ir directamente a esa ruta poner:

%LOCALAPPDATA%

![](images/image_007.png)

en el Explorador de Windows, para llegar más rápido a:

![](images/image_008.png)

entrar a la carpeta:

Kingsoft

y allí buscar la palabra: wpsupdate y borrar los dos archivos que aparecen

después de haber borrado los dos archivos el programa no se actualizará automáticamente

Dios les bendiga
