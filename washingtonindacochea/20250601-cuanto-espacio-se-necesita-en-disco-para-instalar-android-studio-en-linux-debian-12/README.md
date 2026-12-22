# Cuánto espacio se necesita en disco para instalar Android Studio en Linux Debian 12

**Fuente:** https://washingtonindacochea.blogspot.com/2025/06/cuanto-espacio-se-necesita-en-disco-para-instalar-android-studio-en-linux-debian.html

---

Para instalar **Android Studio** en **Debian 12**, necesitas considerar tanto el espacio de instalación del IDE como los componentes adicionales como el SDK, emuladores y dependencias.

### Requisitos aproximados de espacio en disco:

Componente | Espacio requerido aprox.  
---|---  
Android Studio (IDE) | 2–3 GB  
Android SDK | 1.5–2 GB  
Herramientas (Build Tools, etc.) | 1–2 GB  
Emuladores (AVDs) | 3–5 GB (por dispositivo)  
Cachés y otros archivos temporales | 1–3 GB  

### Total recomendado

Para una instalación básica pero funcional, se recomienda tener **mínimo 10 GB libres**. Sin embargo, para trabajar cómodamente con varios emuladores, versiones de SDK y proyectos, lo ideal es disponer de **20 a 30 GB libres**.

### Consejos adicionales:

  * Instala solo los SDKs y emuladores que realmente necesites.
  * Puedes mover la carpeta del SDK a otra partición si tienes poco espacio en `/`.
  * El directorio por defecto del SDK suele estar en `~/Android/Sdk`.

![](images/image_001.png)

Dios les bendiga
