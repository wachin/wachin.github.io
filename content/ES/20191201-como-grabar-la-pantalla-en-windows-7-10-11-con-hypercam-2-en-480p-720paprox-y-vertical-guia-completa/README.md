# Cómo grabar la pantalla en Windows 7, 10, 11 con HyperCam 2 en 480p, 720p(aprox.) y vertical (Guía completa)

**Fuente:** https://washingtonindacochea.blogspot.com/2019/12/como-instalar-el-codec-xvid-mp4-en.html

---

Este tutorial es para la versión antigua de HyperCam 2 del año 2014 que es gratis, pero ya no está disponible en la página [original](https://www.hyperionics.com/), y como yo tengo los ejecutables los he subido a archive.org

## Descargar HyperCam 2

Entre en la siguiente pagina y descargue el .exe de acuerdo a la arquitectura de su ordenador:

<https://archive.org/details/hypercam-2-setup-32-64-bits>

![](images/image_001.png)

## Instalar HyperCam 2

Dele doble clic e instálelo

## Poner a HyperCam 2 en Modo de Compatibilidad para Windows 8

Diríjase al lugar donde se instaló HyperCam 2.

**32 bit**

    C:\Program Files (x86)\HyperCam 2

**64 bit**

    C:\Program Files\HyperCam 2

dele clic derecho al archivo:

    HyCam2.exe

**Nota:** Se ve el .exe porque tengo configurado el Explorador de Windows para ver las extensiones de archivos.

y pongalo en Modo de Compatibilidad para Windows 8

![](images/image_002.png)

* * *

**Nota 2:** En la actualidad (2023) los desarrolladores han actualizado este programa y ya no es gratis. La nueva versión se puede conseguir en: <https://www.solveigmm.com/es/products/hypercam/>

* * *

## Probado en:

  * Windows 7
  * Windows 8
  * Windows 10
  * Windows 11
* * *

## Instalando el Codec MPEG-4 de Xvid

HyperCam 2 es un programa muy bueno para grabar el escritorio, pero los archivos AVI que crea por defecto son muy grandes. La solución es instalar el codec MPEG-4 de Xvid.

Descargar desde: <https://www.xvidmovies.com/codec/>

O el respaldo:

<https://archive.org/details/xvid-codec-for-hypercam2>

![](images/image_003.png)

Póngalo en español:

![](images/image_004.png)

O en el idioma que usted quiera y clic en OK:

![](images/image_005.png)

Instalar:

![](images/image_006.png)

Dar clic en **Siguiente**, aceptar la licencia, continuar hasta terminar la instalación y clic en **Finalizar**.

Luego abrir HyperCam 2 (si estaba abierto, cerrarlo y volverlo a abrir) y elegir en la pestaña **AVI File**:

![](images/image_007.png)

Así:

![](images/image_008.png)

Dar clic en **configurar este compresor**:

![](images/image_009.png)

Poner en la máxima calidad:

![](images/image_010.png)

También puede ajustar:

![](images/image_011.png)

Desde ahora los archivos no serán tan grandes.

* * *

### Ajustes de compresión

  * Frame compression quality: 85%
  * También se puede poner en 0% (máxima calidad, mayor tamaño)
  * O valores intermedios como 30%
* * *

## Mejorar la calidad del audio

Configurar a:

**44100 Samples per sec**

![](images/image_012.png)

* * *

## Grabar el escritorio en una pantalla con resolución 1366x768 px (HD) con rectángulo a 852x480 px (480p) en HyperCam 2

Para grabar la pantalla en Windows 10 con resolución **1366x768 px (HD)** utilizando un rectángulo de **852x480 px (480p)** en HyperCam 2, primero asegúrese de que su pantalla esté configurada correctamente.

En la siguiente imagen se muestra cómo debe estar configurada la resolución en Windows:

![](images/image_013.png%20=650x)

Esta resolución es muy común en laptops, las fuentes de los textos se ven muy bien, y permite trabajar cómodamente con un área de captura de tamaño medio.

* * *

### Configuración en HyperCam 2

Abra HyperCam 2 y diríjase a la pestaña **Screen Area**:

![](images/image_014.png)

Por defecto, HyperCam 2 suele mostrar valores como:

  * Width: 320  
  * Height: 240

Debe cambiarlos por:

  * Width: **852**  
  * Height: **480**

![](images/image_015.png)

* * *

### ¿Por qué 852x480?

Esta resolución corresponde a **480p en formato panorámico (16:9)**, lo cual tiene varias ventajas:

  * Mantiene la proporción correcta de video (sin deformaciones)  
  * Es compatible con la mayoría de reproductores y plataformas  
  * Reduce significativamente el tamaño del archivo generado  
  * Es ideal para tutoriales donde no se necesita alta resolución

En una pantalla de **1366x768**, este rectángulo ocupa aproximadamente:

  * **62% del ancho de la pantalla**  
  * **62% del alto de la pantalla**

Esto permite que el área de grabación sea suficientemente grande y visible, sin cubrir toda la pantalla.

* * *

### Resultado

Al aplicar esta configuración, el área de grabación se verá como un rectángulo centrado en la pantalla:

![](images/image_016.png%20=650x)

* * *

### Nota importante

El valor estándar más exacto para 480p es **854x480**, pero **852x480** funciona perfectamente en HyperCam 2 y evita algunos problemas de compatibilidad o ajuste manual.

* * *

## Grabar el escritorio en una pantalla con resolución 1920×1080 px (Full HD) con rectángulo a 1200×675 px en HyperCam 2

Cuando se utiliza HyperCam 2 en una pantalla con resolución **1920×1080 px (Full HD)**, el rectángulo de **852×480 px (480p)** se verá muy pequeño, ya que esta resolución es considerablemente mayor que 1366×768.

Para mantener un tamaño visual similar al usado en pantallas de menor resolución, se recomienda usar un rectángulo proporcionalmente mayor.

En la pestaña **“Screen Area”** configure los siguientes valores:

    Width: 1200
    Height: 675

Esta resolución mantiene la relación de aspecto **16:9** y permite:

  * Tener un área de grabación más cómoda en pantallas Full HD
  * Mantener una buena calidad de video
  * Evitar que el área de captura sea demasiado pequeña

Queda así:

![](images/image_017.jpg%20=650x)

**Nota:** Esta resolución no es un estándar de video como 480p o 720p, pero es ideal para grabaciones de escritorio donde se busca equilibrio entre tamaño visual y peso del archivo.

**Alternativas:**

  * **960×540 px (540p):**  
  * **1280×720 px (720p):**

Puede elegir la resolución que mejor se adapte a sus necesidades.

* * *

## Grabación en vertical pantalla **1366x768 px (HD)** en HyperCam 2 a 420x648 px

Cuando se utiliza HyperCam 2 en una pantalla con resolución **1366x768 px (HD)** y se desea grabar en formato vertical (ideal para contenido tipo móvil), es importante ajustar correctamente el tamaño del rectángulo de captura.

A diferencia de la grabación horizontal, en formato vertical el **alto (Height)** aumenta considerablemente, por lo que se debe tener cuidado de no llegar demasiado cerca de los bordes de la pantalla.

* * *

### Valores recomendados

  * Width: **420**
  * Height: **648**
* * *

### ¿Por qué estos valores?

  * Mantienen una proporción vertical cercana a **9:16**  
  * Aprovechan bien el espacio en una pantalla HD  
  * Permiten que el rectángulo sea visible y manejable  
  * Evitan errores comunes de HyperCam 2

En una pantalla de **1366x768**, estos valores ocupan aproximadamente:

  * **31% del ancho**
  * **84% del alto**

Esto es importante porque HyperCam 2 funciona mejor cuando no se utiliza el 100% del alto de la pantalla.

* * *

### Comportamiento del programa

HyperCam 2 tiene una limitación:  
si el rectángulo de captura es demasiado alto o toca los bordes de la pantalla, pueden ocurrir problemas como:

  * Saltos en la grabación  
  * Parpadeos  
  * Fallos al iniciar la captura
* * *

### Nota importante

**No usar Height: 852**

Este valor supera la altura de la pantalla (**768 px**), por lo que provocará errores en la grabación.

Incluso valores cercanos al límite pueden causar inestabilidad.

* * *

### Recomendación

Si experimenta fallos, puede reducir ligeramente la altura, por ejemplo:

  * **400x620**  
  * **380x600**

Esto mejora la estabilidad en equipos más antiguos o con menor rendimiento.

* * *

### Uso recomendado

Esta configuración es ideal para:

  * Videos tipo **TikTok, Shorts o Reels**  
  * Grabaciones verticales de aplicaciones  
  * Demostraciones de uso en formato móvil
* * *

## Grabación en vertical en pantalla Full HD (1920x1080) en HyperCam 2

Cuando se utiliza HyperCam 2 en una pantalla con resolución **1920x1080 px (Full HD)** y se desea grabar en formato vertical (ideal para contenido tipo móvil o redes sociales), es importante ajustar correctamente el tamaño del rectángulo de captura.

Si se usan valores muy altos en el **Height**, el rectángulo puede tocar los bordes de la pantalla, provocando errores como saltos en la grabación o mal funcionamiento del programa.

* * *

### Valores recomendados

Puede utilizar los siguientes valores:

  * Width: **540**
  * Height: **900**
* * *

### ¿Por qué estos valores?

  * Mantienen una proporción vertical cercana a **9:16**  
  * Aprovechan mejor el espacio en una pantalla Full HD  
  * Evitan que el rectángulo toque los bordes superior e inferior  
  * Permiten una grabación estable sin fallos
* * *

### Alternativa más segura

Si desea mayor estabilidad (especialmente en equipos más antiguos), puede usar:

  * Width: **480**
  * Height: **800**
* * *

### Nota importante

Al igual que en pantallas HD (1366x768), **no se recomienda usar alturas demasiado grandes**.

Por ejemplo:

  * Evitar valores cercanos a **1080 px de alto**  
  * No usar toda la altura de la pantalla

Esto se debe a que HyperCam 2 puede presentar fallos cuando el área de captura está demasiado cerca de los bordes.

* * *

### Recomendación práctica

  * Para videos tipo TikTok, Shorts o Reels → use **540x900**  
  * Para mayor estabilidad → use **480x800**

Puede ajustar ligeramente estos valores según su pantalla, pero siempre dejando un margen respecto a los bordes.

* * *

## Cómo usar HyperCam 2

Dar clic en **Start Rec.** y mantener presionado:

**Ctrl + Shift**

Mover el cursor para seguir el área a grabar.

* * *

Dios les bendiga 🙏

* * *

## CONSULTAS

**Install Xvid MPEG-4 Video Compressor Codec in Hypercam 2 - YouTube** <https://www.youtube.com/watch?v=DLHhVW9CZ_A>

* * *
