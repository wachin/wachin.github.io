# Cómo instalar Mplayer con Mencoder en Windows 7, 8, 10

**Fuente:** https://washingtonindacochea.blogspot.com/2021/08/como-instalar-mplayer-con-mencoder-en.html

---

Estoy usando mencoder para convertir películas y poderlas ver desde el pendrive USB en Televisores LED, LCD, Plasma, y este programa lo estoy usando principalmente en Linux donde es nativo, pero también se lo puede instalar en Windows  

## DESCARGANDO MENCODER QUE ESTÁ DENTRO DE MPLAYER

Desde la página web original de Mplayer  

<http://www.mplayerhq.hu/>

al dar clic en Download:

<http://www.mplayerhq.hu/design7/dload.html>  
aquí redirige a:  
<https://oss.netfarm.it/mplayer/>

viendo las descargas allí en resumen se redirige a:  

**Mplayer y Mencoder**  
<https://sourceforge.net/projects/mplayer-win32/files/MPlayer%20and%20MEncoder/>

![](images/image_001.png)

como ven allí están las descargas para 64 y 32 bits  

## INTEGRAR MENCODER EN EL SISTEMA OPERATIVO WINDOWS  

Por causas de tiempo no puedo hacer un tutorial demasiado explicado, por favor para integrar mencoder al sistema operativo siga los siguientes pasos que seguí para FFmpeg:   

**Cómo instalar FFmpeg en Windows 7, 8, 10**  
<http://washingtonindacochea.blogspot.com/2018/12/como-instalar-ffmpeg-en-windows-7-10.html>   

ejemplo, al descargar la versión:

MPlayer-generic-r38313+g7ee17ec7e4.7z

al descomprimirla queda la carpeta:  

MPlayer-generic-r38313+g7ee17ec7e4  

esta renombrela a:

MPlayer  

luego pegue esa carpeta a C: y luego la ruta que usted deberá de copiar es:  

C:\MPlayer  

esta ruta o path debe añadir, pues los ejecutables están allí:  

mencoder.exe  
mplayer.exe

Luego de reiniciar, para probar que está instalado pongan en la cmd:  

mencoder -version  

y   

mplayer -version  

y les aparecerá la versión.  

Espero lo puedan hacer, alguna cosa me avisan   

Dios les bendiga  
