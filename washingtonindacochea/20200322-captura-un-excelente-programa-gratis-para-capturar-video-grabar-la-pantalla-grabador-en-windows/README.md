# Captura, un excelente programa gratis para capturar vídeo, grabar la pantalla ( grabador ) en Windows

**Fuente:** https://washingtonindacochea.blogspot.com/2020/02/captura-un-exelente-programa-para.html

---

**Editado 2025-06-06 :** Este es un gran programa para capturar la pantalla, aún lo podemos hacer funcionar aunque [el desarrollador dejó de desarrollarlo en el 2023](https://mensajes-de-programas.blogspot.com/2025/06/mensaje-del-desarrollador-de-captura.html).

### Descarga Captura

Lo he probado en Windows 10 y sólo la versión estable que es la 8 me funciona, descargarla desde:

<https://github.com/MathewSachin/Captura/releases/tag/v8.0.0>

descarga la versión portable, para más facilidad digo yo:

<https://github.com/MathewSachin/Captura/releases/download/v8.0.0/Captura-Portable.zip>

![](images/image_001.png)

**Nota:** Si usted trata de hacer funcionar la versión 9 beta, sucede que el desarrollador comenzó a reestructurar el código, y la versión beta no actualizó bien el manejo de FFmpeg, ni del framework, y en versiones más nuevas de FFmpeg (posteriores a las de Zeranoe), cambiaron algunas rutas y librerías internas que Captura 9 beta no reconoce bien.

Una vez que usted descargue "Captura-Portable.zip" descomprímalo y **cree:**

![](images/image_002.png)

dentro una carpeta llamada "codecs":

![](images/image_003.png)

### Descarga FFmpeg por zeranoe

Este programa fue desarrollado con una versión de FFmpeg que ya no está en desarrollo, pero gracias a Dios está en la siguiente página:

<https://archive.org/details/zeranoe>

para descargarlo a FFmpeg de Zeranoe dar clic en ZIP:

![](images/image_004.png)

e ir hasta abajo, al ultimo archivo, busca la palabra:

ffmpeg-latest-win64-static.zip   

![](images/image_005.png)  

aquí pongo el enlace:

### Para 64 bit

enlace directo:  

<https://archive.org/download/zeranoe/win64/static/ffmpeg-latest-win64-static.zip>

### Para 32 bit

Si necesitas hacer esta instalación en Windows de 32 bit busca la palabra:

ffmpeg-latest-win32-static.zip

Link directo:

<https://archive.org/download/zeranoe/win32/static/ffmpeg-latest-win32-static.zip>

### Ponga ffmpeg en la carpeta codecs

este archivo copielo dentro de la carpeta codecs y allí descompríma su contenido:

![](images/image_006.png)  

###  .NET Framework 4.6.1

Esta versión en específico necesita tener instalado .NET Framework 4.6.1 (en el Windows 10 que estoy usando ya vino instalada ya la versión necesaria) que lo puede descargar desde aquí:  

<https://www.microsoft.com/es-es/download/details.aspx?id=49982>  

y pongo una imagen de dónde dar clic:  

![](images/image_007.png)  

descarguelo e instalelo

### Configurar FFmpeg

De clic en la Tuerca de Captura:

![](images/image_008.png)

allí de clic en "FFmpeg" y en "Carpeta de FFmpeg" y clic en los "tres puntitos":

![](images/image_009.png)

y busca la ruta:

\Captura-Portable-8\codecs\ffmpeg-latest-win64-static\bin

y da clic en "Seleccionar carpeta"

![](images/image_010.png)

y cerrar esa ventana y ya estará configurada

### Configurando el micrófono

Debe de dar clic en "**Audio** " en el micrófono y marcar "Audio" y una de las entradas que desee utilizar:

  * Varios micrófonos
  * Mezcla estero (esta opción puede que no aparezca en algunos ordenadores)
  * Altavoces

allí pruebe cual le funciona para lo que usted desee hacer, esto, porque sino no le graba nada:

![](images/image_011.png)

Si la opción "**Mezcla estéreo** " no te aparece puede que no esté disponible en tu ordenador, o puede que le falte instalar algún driver de audio, consulte con un técnico para resolverlo, aunque eso es para grabar las aplicaciones que suenan y también el micrófono, pero sino puede sólo marcar "**Varios micrófonos** " y con eso se grabará desde el audio de la laptop o si es desde una PC desde el micrófono que esté conectado.

y de clic en el icono rojo de Grabar:

![](images/image_012.png)

y para detener vuélvalo a presionar, o de clic en el botón Pausa

## Cómo hacer funcionar Captura en Windows 11

Es muy fácil, dele clic derecho al ejecutable:

captura.exe

y de clic en "**Propiedades** " y en la ventana que se abre de clic en la pestaña "**Compatibilidad** " y en **"Modo de compatibilidad** " configúrelo para ejecutar **captura.exe** en modo de compatibilidad con Windows 8 marcando la casilla:

Ejecutar este programa en modo de compatibilidad para:

Windows 8

![](images/image_013.png)

Aplicar y Aceptar. Y hacer lo mismo con el ejecutable de ffmpeg que está en:

\Captura\Captura-Portable\codecs\ffmpeg-latest-win64-static\bin\ffmpeg

y ejecutelo normalmente

Dios les bendiga
