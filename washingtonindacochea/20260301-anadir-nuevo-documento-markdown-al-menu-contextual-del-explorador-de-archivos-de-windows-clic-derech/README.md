# Añadir Nuevo "Documento Markdown", al menú contextual del Explorador de archivos de Windows (clic derecho)

**Fuente:** https://washingtonindacochea.blogspot.com/2026/03/anadir-nuevo-documento-markdown-al-menu-del-explorador-de-archivos-de-windows.html

---

Estoy usando VNote en Windows, el cual es un editor gratuito de markdown, pero el programa es portable y aunque he configurado Windows para que abra los programas con este, cada vez que creo un archivo nuevo en blanco doy clic derecho en el Explorador de archivos en Windows en algún lado y doy clic derecho en “Nuevo >”, pero no hay nada para crear nuevos archivos .md

![](images/image_001.jpg)

* * *

## ⚠️ Importante: Mostrar las extensiones de archivo

Antes de empezar, es importante entender algo:

Por defecto, Windows **oculta las extensiones de archivos conocidos**.  
Esto puede causar errores como:

  * Guardar un archivo como `archivo.reg.txt` en lugar de `archivo.reg`
  * Pensar que creaste un archivo correcto, pero en realidad no funciona

👉 En mi caso, tengo activada la opción para **mostrar siempre las extensiones**, por eso puedo ver claramente `.reg`, `.txt`, `.md`, etc.

### ✅ Cómo activar la visualización de extensiones

  1. Abre cualquier carpeta (Explorador de archivos)
  2. En la parte superior, ve a la pestaña:

**Vista**

  3. En el grupo **“Mostrar/ocultar”**, marca la casilla **“Extensiones de nombre de archivo”**:

![](images/image_002.png)

esto **mostrará las extensiones de archivo para tipos de archivos conocidos**, y esde ese momento verás cosas como:

  * `documento.txt`
  * `archivo.reg`
  * `nota.md`

### 💡 Recomendación

Siempre trabaja con esta opción activada.  
Te evita errores y es una buena práctica, especialmente si trabajas con scripts, programación o archivos del sistema, además en un pendrive podrás asegurarte que las carpetas sean carpetas, esto pues hay algunos virus que son extensiones .exe y se quieren hacer pasar por carpetas para que les des doble clic, pero al hacer esto pues los podrías ver (subelos a virustotal.com)

* * *

## 🛠️ Añadir “Documento Markdown” al menú contextual

Para que la opción “Nuevo > Documento Markdown” aparezca en el menú contextual, necesitas añadir una entrada específica en el **Registro de Windows**.

Este método crea un pequeño archivo que, al ejecutarlo, hace todos los cambios en el registro por ti.

  1. **Abre el Bloc de notas, o un editor de texto como Notepad++** de Windows.
  2. **Copia y pega** el siguiente texto exactamente como aparece:

Copiar

    Windows Registry Editor Version 5.00

    [HKEY_CLASSES_ROOT\.md]
    @="Markdown.File"
    "PerceivedType"="text"
    "Content Type"="text/markdown"

    [HKEY_CLASSES_ROOT\.md\ShellNew]
    "NullFile"=""

    [HKEY_CLASSES_ROOT\Markdown.File]
    @="Documento de Markdown"

  3. **Guarda el archivo**. Ve a `Archivo > Guardar como...`.

     * En “Tipo”, selecciona **“Todos los archivos (_._)”**. ¡Esto es muy importante!
     * En “Nombre del archivo”, ponle algo como `añadir_markdown.reg`. La extensión `.reg` es crucial.
     * Guárdalo en tu Escritorio o en un lugar fácil de encontrar.

**¿Qué hace este archivo .reg?**

  * Define que la extensión `.md` es un tipo de archivo llamado `Markdown.File`
  * Indica que es un archivo de texto (`PerceivedType` y `Content Type`)
  * Añade la opción en el menú **Nuevo >** para crear archivos `.md`
  * `"NullFile"` hace que el archivo se cree **vacío**
  * `"Documento de Markdown"` es el nombre que aparecerá en el menú contextual

  4. **Ejecuta el archivo**. Ve a donde lo guardaste, haz doble clic en `añadir_markdown.reg`.
  5. Windows te pedirá confirmación con dos ventanas (Advertencia de seguridad del Editor del Registro y ¿Estás seguro de que quieres continuar?). Haz clic en **“Sí”** o **“Ejecutar”** en ambas:

![](images/image_003.png)

  6. ¡Listo! Reinicia el explorador de archivos (cierra todas las instancias), y abrelo otra vez para asegurarte de que los cambios se apliquen.

Ahora, cuando hagas clic derecho en cualquier carpeta y vayas a `Nuevo >`, deberías ver la opción **“Documento de Markdown”**:

![](images/image_004.png)

* * *

Dios te bendiga

# Consultas

Extensiones de nombre de archivo comunes en Windows  
<https://support.microsoft.com/es-es/windows/extensiones-de-nombre-de-archivo-comunes-en-windows-da4a4430-8e76-89c5-59f7-1cdbbc75cb01>

Cómo agregar, modificar o eliminar subclaves y valores del Registro mediante un archivo de .reg  
[Cómo agregar, modificar o eliminar subclaves y valores del Registro mediante un archivo de .reg - Soporte técnico de Microsoft](https://support.microsoft.com/es-es/topic/c%C3%B3mo-agregar-modificar-o-eliminar-subclaves-y-valores-del-registro-mediante-un-archivo-de-reg-9c7f37cf-a5e9-e1cd-c4fa-2a26218a1a23)
