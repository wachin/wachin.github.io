# Cómo usar el Copiador Imparable ( Unstoppable Copier ) para recuperar archivos de un disco dañado

**Fuente:** https://washingtonindacochea.blogspot.com/2026/02/como-usar-el-copiador-imparable-para-recuperar-archivos-de-un-disco-danado.html

---

![](images/image_001.png)

El Copiador Imparable (Unstoppable Copier) es una herramienta gratuita para **copiar archivos incluso si el disco tiene sectores dañados** o errores de lectura. Está especialmente indicada cuando Windows no puede copiar archivos porque dice:

➡️ _“No se puede leer del disco o del archivo de origen”_

O cuando uses un Sistema Operativo Linux y encuentres un problema similar.

Este tutorial te mostrará paso a paso cómo usar el programa

* * *

## 📥 1. Descargar Unstoppable Copier

  1. Abre tu navegador.  
  2. Ve a la página oficial:  
<https://www.roadkil.net/program.php/P29/Unstoppable%20Copier>

este programa es multiplataforma:

![](images/image_002.png)

Está disponible para Windows XP, Vista, NT, 7, 8, 10, 11, Linux 32 y 64 bit

  3. Descarga el archivo ZIP.  
  4. Extrae el contenido en una carpeta.

👉 No necesita instalación, funciona directamente al ejecutar el programa.

* * *

## 🟦 2. Abrir la aplicación

Dentro de la carpeta extraída:

  * Haz doble clic en **Unstoppable Copier.exe**
* * *

## 🎯 3. Seleccionar origen y destino

### 📌 **Archivo de origen**

Aquí es donde debes seleccionar: 👉 La carpeta o unidad donde están los archivos que Windows no pudo copiar (tu disco dañado).

Haz clic en **Browse…** y elige la ruta correcta.

* * *

### 📌 **Destino**

Aquí debes seleccionar: 👉 Una carpeta en otra unidad donde guardar los archivos recuperados.

💡 **IMPORTANTE:** No intentes guardar en el mismo disco con errores — podría empeorar la situación.

**Ejemplo.-** En la siguiente imagen en F: está en Origen un disco duro externo Toshiba con mis archivos, apuntando a una carpeta donde tengo archivos que quiero copiar, y en Destino una carpeta de laptop donde quiero sacar los archivos

![](images/image_003.png)

* * *

# ⚙️ Opciones de Unstoppable Copier, versión 5.2

    Estado
    | Opción
    | ¿Para qué sirve?

    ---|---|---  

    ☑
    | Mantener Atributos
    | Conserva atributos del archivo como “solo lectura”, “oculto” o
    “sistema”.

    ☑
    | Mantener Propietarios
    | Mantiene el propietario original del archivo (permisos NTFS).

    ☑
    | Mantener Hora/Fecha
    | Conserva la fecha original de creación y modificación del
    archivo.

    ☑
    | Sobreescribir los archivos existentes
    | Reemplaza archivos en el destino si ya existen.

    ☐
    | Continuar copia parcial
    | Permite continuar una copia interrumpida desde donde se quedó.

    ☐
    | Apagar después de la copia
    | Apaga el equipo automáticamente al finalizar la copia.

    ☐
    | Mostrar Menus
    | Muestra menús adicionales durante el proceso.

    ☐
    | Copiar sólo archivos recientes
    | Copia únicamente archivos más nuevos que los existentes en el
    destino.

    ☐
    | Calcular tiempo restante
    | Calcula el tiempo estimado para finalizar la copia (puede hacerla un
    poco más lenta).

    ☐
    | Saltar ficheros dañados
    | Omite completamente los archivos que presentan errores de
    lectura.

    ☐
    | Archivos No Dañados Primero
    | Copia primero los archivos que no tienen errores antes de intentar
    los dañados.

    ☐
    | Mover Archivos
    | Elimina los archivos originales después de copiarlos (no
    recomendable en discos dañados).

    ☑
    | Incluir subcarpetas
    | Copia también todas las subcarpetas dentro del directorio
    seleccionado.

    ☐
    | Sobreescribir Archivos de solo lectura
    | Permite reemplazar archivos protegidos como “solo lectura”.

    ☐
    | Copiar carpetas vacías
    | Copia la estructura de carpetas aunque no contengan archivos.

    ☑
    | Fijar las recomprobaciones máximas (4)
    | Define cuántas veces el programa intentará leer sectores defectuosos
    antes de rendirse.

**Nota:** Para ver bien la tabla, usa Shift + la rueda del ratón para ver bien las letras que están a la derecha

* * *

## ▶️ 5. Iniciar la copia

Una vez tengas:

🟢 Origen  
🟢 Destino  
🟢 Opciones seleccionadas

Haz clic en el botón:

➡️ **Start**

La herramienta comenzará a leer el disco y a copiar los archivos que puede.

* * *

## ⏳ 6. Qué puede pasar durante la copia

Unstoppable Copier intentará:

🔹 Leer cada archivo  
🔹 Si encuentra errores, intenta varias veces  
🔹 Si no puede, copia parte del archivo (cuando es posible)

Verás una barra de progreso, tiempos estimados y archivos en proceso.

* * *

## 📌 7. Al terminar

Al finalizar verás:

📁 Archivos copiados exitosamente  
⚠️ Archivos con errores irreparables

Los irreparables aparecerán en rojo o con error.

* * *

## 📝 Consejos adicionales

✔️ Si son muchos archivos dejar el ordenador trabajando porque se demorará mucho  
✔️ No canceles el proceso a menos que sea necesario  
✔️ Si hay muchos errores, deja que termine de leer todo  
✔️ Intenta ejecutar el proceso varias veces; cada vez puede recuperar más

* * *

## 📌 ¿Por qué funciona mejor que el administrador de archivos del Sistema Operativo?

Los administradores de archivos del Sistema Operativo abandonan la copia cuando encuentran sectores dañados.

Unstoppable Copier:

🔹 Intenta varias veces  
🔹 Salta sectores dañados  
🔹 Copia lo que pueda  
🔹 Muestra progreso de cada archivo

* * *

## 📦 Ejemplo de situaciones

    Caso
    | Resultado recomendado

    ---|---  

    Archivos MP3 importantes
    | Usar Unstoppable Copier

    Disco con sectores pendientes
    | Hacer copia completa cuanto antes

    Disco que hace ruidos extraños o se desconecta
    | Evitar usar más y rescatar datos primero

* * *

## 🛠️ Alternativas (más avanzadas)

Si esta herramienta no recupera todos los archivos:

🔹 **ddrescue** (Linux)  
🔹 **H[DD Raw Copy Tool](https://hddguru.com/software/HDD-Raw-Copy-Tool/)** (Windows)

Estas crean una **imagen completa** del disco y trabajan a nivel más bajo.

* * *

## ❗ Conclusión

Unstoppable Copier es ideal para:

✅ Recuperar archivos inaccesibles  
✅ Copiar archivos cuando Windows falla  
✅ Recuperar música, fotos, documentos de discos con errores

💡 Úsalo **antes de intentar otras herramientas** y siempre copia a otra unidad.

* * *
