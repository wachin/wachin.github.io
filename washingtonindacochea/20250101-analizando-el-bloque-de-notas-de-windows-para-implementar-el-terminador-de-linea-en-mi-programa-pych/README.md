# Analizando el bloque de notas de Windows para implementar el terminador de línea en mi programa py_chord_autoscroll

**Fuente:** https://washingtonindacochea.blogspot.com/2025/01/analizando-el-bloque-de-notas-de-windows.html

---

estoy analizando este programa de Windows, en la siguiente imagen tengo un archivo de textos abierto:  

![](images/image_001.png)

allí aparece en ese archivo abierto: Windows (CRLF)

y necesito implementar la funcionalidad para mostrar el tipo de terminador de línea (Windows CRLF, Unix LF, o Mac CR) junto con la codificación en mi programa:

<https://github.com/wachin/py_chord_autoscroll>

### **¿Qué es el terminador de línea?**

El **terminador de línea** indica cómo se separan las líneas de texto en un archivo. Existen tres formatos principales:

  1. **CRLF (Windows):**

     * Utiliza dos caracteres para separar líneas: `Carriage Return` (`\r`) seguido de `Line Feed` (`\n`).
     * Se muestra como `Windows (CRLF)` en editores como el Bloc de notas.
  2. **LF (Unix/Linux):**

     * Usa solo `Line Feed` (`\n`) para separar líneas.
     * Se muestra como `Unix (LF)`.
  3. **CR (Antiguo Mac):**

     * Utiliza solo `Carriage Return` (`\r`) como separador de líneas.
     * Raramente usado hoy en día.

### **¿Por qué es importante?**

El terminador de línea afecta cómo se interpretan los archivos de texto en diferentes sistemas operativos. Por ejemplo:

  * Un archivo con **CRLF** puede mostrarse con líneas duplicadas o caracteres extra en Linux.
  * Un archivo con **LF** podría no tener saltos de línea visibles en programas antiguos de Windows.

### Codificaciones disponibles para el archivo guardado por el Bloque de notas

Están disponibles las siguientes:

![](images/image_002.png)

Bien la implementación está hecha ya en:

<https://github.com/wachin/py_chord_autoscroll/blob/main/src/Versiones/chord_autoscroll_v47_guardar_codificacion_%2B-qt6-translations-l10n-para-abrir-y-guardar_OK.py>  

Dios les bendiga  
