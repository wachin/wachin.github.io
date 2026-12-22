# Cómo deshabilitar las actualizaciones de windows 10

**Fuente:** https://washingtonindacochea.blogspot.com/2025/05/como-deshabilitar-las-actualizaciones-de-windows-10.html

---

Deshabilitar las actualizaciones de Windows 10 de forma permanente puede generar riesgos de seguridad al no recibir parches importantes. Sin embargo, existen varios métodos para pausarlas o controlarlas si lo necesitas.

Aquí te presento varias opciones, de las más simples a las más avanzadas:

## 1. Pausar actualizaciones desde la Configuración de Windows (temporal):

Esta es la forma más sencilla y recomendada para la mayoría de los usuarios, ya que te permite pausar las actualizaciones por un tiempo limitado.

  * Ve a **Inicio** > **Configuración** (el ícono de engranaje).
  * Haz clic en **Actualización y seguridad**.
  * En el menú de la izquierda, selecciona Windows Update:  

![](images/image_001.png)

  * Haz clic en **Opciones avanzadas**.
  * En la sección "Pausar actualizaciones", puedes seleccionar la cantidad de tiempo que deseas posponerlas (hasta 35 días).

## 2. Desactivar el servicio de Windows Update (efecto más duradero):

Este método detiene el servicio que busca e instala las actualizaciones. Sin embargo, Windows puede intentar reactivarlo en el futuro.

  * Presiona las teclas **Windows + R** para abrir el cuadro de diálogo "Ejecutar".
  * Escribe `services.msc` y presiona **Enter**.
  * En la ventana de "Servicios", desplázate hacia abajo y busca el servicio llamado **"Windows Update"**.
  * Haz doble clic sobre él para abrir sus propiedades.
  * En la pestaña **"General"**, en "Tipo de inicio", selecciona **"Deshabilitado"**.
  * Si el "Estado del servicio" es "En ejecución", haz clic en el botón **"Detener"**.
  * Haz clic en **"Aplicar"** y luego en **"Aceptar"** para guardar los cambios.
  * Reinicia tu equipo.

## 3. Modificar el Registro de Windows (método avanzado, con precaución, para usuarios avanzados):

La modificación del registro de Windows debe hacerse con extrema precaución, ya que un cambio incorrecto puede causar problemas en el sistema. Se recomienda hacer una copia de seguridad del registro antes de proceder.

  * Presiona las teclas **Windows + R** para abrir el cuadro de diálogo "Ejecutar".
  * Escribe `regedit` y presiona **Enter**.
  * Navega a la siguiente clave: `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows`
  * Si no existe, crea una nueva clave (carpeta) llamada **WindowsUpdate** (haz clic derecho en "Windows" > Nuevo > Clave).
  * Dentro de la clave "WindowsUpdate", crea otra nueva clave llamada **AU**.
  * Dentro de la clave "AU", en el panel derecho, haz clic derecho en un espacio vacío > Nuevo > **Valor de DWORD (32 bits)**.
  * Nombra el nuevo valor como **AuOptions**.
  * Haz doble clic en **AuOptions** y cambia su "Información del valor" a **2**. (Un valor de 2 significa "Notificar para descarga y notificar para instalación").
  * Cierra el Editor del Registro y reinicia tu equipo.

**Consideraciones importantes:**

  * **Seguridad:** Deshabilitar las actualizaciones de forma permanente expone tu sistema a vulnerabilidades de seguridad. Las actualizaciones de Windows incluyen parches para fallos de seguridad importantes.
  * **Compatibilidad:** Algunas aplicaciones y controladores pueden requerir las últimas actualizaciones de Windows para funcionar correctamente.
  * **Problemas futuros:** Si deshabilitas las actualizaciones por completo, es posible que en el futuro experimentes problemas de rendimiento o compatibilidad.
  * **Actualizaciones críticas:** Aunque deshabilites las actualizaciones, Windows puede forzar la instalación de actualizaciones críticas de seguridad en ocasiones.

**Recomendación:**

Lo más recomendable es "Pausar actualizaciones" en la configuración de Windows si necesitas un respiro temporal, o en su defecto. Si optas por métodos más avanzados, asegúrate de entender las implicaciones y de realizar copias de seguridad de tu sistema.

## Consultas

**How to Prevent Windows 10 or 11 From Automatically Downloading Updates**  
<https://www.howtogeek.com/224471/how-to-prevent-windows-10-from-automatically-downloading-updates/>

**Cómo desactivar las actualizaciones automáticas de Windows 10**  
<https://www.xataka.com/basics/como-desactivar-actualizaciones-automaticas-windows-10>

**4 Ways to Easily Disable Windows Updates in Windows 10**  
<https://www.ninjaone.com/blog/4-ways-to-disable-windows-updates/>

**Cómo desactivar las actualizaciones automáticas en Windows 10**  
<https://www.genbeta.com/paso-a-paso/como-desactivar-las-actualizaciones-automaticas-en-windows-10>

**How to Delay Windows Updates and Tell Microsoft to Leave You Alone**  
<https://www.pcmag.com/how-to/how-to-delay-windows-10-updates>

**How do I permanently disable automatic Windows 10 Updates?**  
<https://answers.microsoft.com/en-us/windows/forum/all/how-do-i-permanently-disable-automatic-windows-10/82e1e076-8dff-475e-8c5e-a2061d1a4c5a>
