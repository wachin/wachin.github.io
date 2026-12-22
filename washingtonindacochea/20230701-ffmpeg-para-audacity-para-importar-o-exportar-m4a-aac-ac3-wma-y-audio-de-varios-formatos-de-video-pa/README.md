# FFmpeg para Audacity para importar o exportar m4a (AAC), AC3, WMA y audio de varios formatos de video (Para Windows)

**Fuente:** https://washingtonindacochea.blogspot.com/2023/07/ffmpeg-para-audacity-importar-o-exportar-m4a-ac3-wma-y-audios-de-videos.html

---

Alguna vez te ha pasado que trataste de abrir un archivo, por ejemplo m4a y te salió este mensaje:

![](images/image_001.png)

> No se ha podido abrir el archivo ...m4a: Tipo de archivo incorrecto

y luego 

![](images/image_002.png)

> m4a es un archivo de Advanced Audio Coding (AAC) Audacity no puede abrir este tipo de archivo sin la biblioteca opcional FFmpeg. Deberá convertirlo a un formato de audio compatible, como WAV o AFF

Esto pasa porque [Audacity necesita FFmpeg](https://support.audacityteam.org/basics/installing-ffmpeg) para realizar tareas como importar o exportar m4a (AAC), AC3, WMA y audio de varios formatos de video ya que debido a las patentes de software Audacity no puede incluir el software FFmpeg ni distribuirlo desde sus propios sitios web. 

## Descarga Audacity (Omitir si ya está instalado)

Diríjase a la siguiente dirección:  

<https://www.audacityteam.org/download/>  

Automaticamente se deberia descargar la versión segun su Windows que esté usando

Pero si usted desea instalar alguna versión en específico (lo que hago yo porque elijo una estable) elija segun la versión de Windows que usted quiera, ejemplo yo podria querer Audacity de 64 bits para Windows 8.1 de 64 bits entonces:

rije a:

<https://github.com/audacity/audacity/releases>

allí hay varias versiones hacia abajo, yo doy clic en:

La versión 3.4.2 Es una versión muy estable:  

<https://github.com/audacity/audacity/releases/tag/Audacity-3.4.2>

La versión 3.7.5 también es estable:

_<https://github.com/audacity/audacity/releases/tag/Audacity-3.7.5>_

## Descargar FFmpeg para Audacity

Despúes de tener la versión de audacity instalada, ahora si descargue FFmpeg para Audacity desde:

<https://support.audacityteam.org/basics/installing-ffmpeg>   

![](images/image_003.png)

el enlace al que lleva es:

<https://lame.buanzo.org/ffmpeg.php>

allí escoja segun necesite:

![](images/image_004.png)

yo necesito la version de 64 bits, la descargo:

![](images/image_005.png)

y lo instalo:

![](images/image_006.png)

bien ahora cuando usted trate de abrir ejemplo un archivo:

m4a

cierre Audacity y vuelvalo a abrir. Ahora debería poder importarlo, pero sino, si le aparezca un mensaje en ingles sobre que debe configurarlo haga lo siguiente   

### Configurando FFmpeg para Audacity manualmente

En audacity ahora dar clic en

**Editar > Preferencias**

![](images/image_007.png)

allí en

**Bibliotecas**

de clic en Localizar   

![](images/image_008.png)

allí clic en Explorar:

![](images/image_009.png)

y en la siguiente ruta en mi caso que es de 64 bits:  

![](images/image_010.png)

Ah, por un caso si ambos "**Audacity** " y "**FFmpeg para Audacity** " fueran de 32 bits la ruta sería:

C:\Program Files (x86)\FFmpeg para Audacity

bien, en la ruta indicada segun sean de 32 o 64 bits darle clic al archivo avformat-59.dll y abrir:

![](images/image_011.png)

y Aceptar:

![](images/image_012.png)

ahora si debe funcionar  

Dios les bendiga  
