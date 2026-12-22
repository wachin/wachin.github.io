# Acelerando Windows XP, 7 desabilitando los contadores de desempeño, con exctrlst_setup.exe

**Fuente:** https://washingtonindacochea.blogspot.com/2018/12/acelerando-windows-xp-7-10.html

---

"**Extensible Counter List"** una herramienta gratis para desactivar los contadores de desempeño está disponible desde Microsoft  

Descargar "**Extensible Counter List"** _[aquí](https://mega.nz/#!DklWmQCY!Cg8uYZCE-DvhtlVbOmZHPnoadw7ywXP_Jr2p803V7HE) _(contraseña: 123)

**INSTRUCCIONES**

**1.** Descargue e instale la herramienta  

**2.** Busque la carpeta **C:\Program Files\Resource Kit**

![](images/image_001.jpg)  

**3.** Doble clic en **exctrlst.exe**

![](images/image_002.jpg)  

**4.** En la lista "Extensible Performance Counters", desmarque todas las casillas exepto:

**Perfdisk**  
**PerfNet** ([AMP WinOff](http://www.ampsoft.net/utilities/WinOFFEsp.php) lo usa para apagar la PC con el CPU monitorizando internet)  
**PerfOS**  
**Perfproc**

![](images/image_003.jpg)

Todas las demás desmarcadas:

![](images/image_004.jpg)

**6.** Cierre la herramienta y reinicie su computadora y notará la diferencia

**Notas Finales:** Es posible que después de desmarcar todas las casillas (exepto las que les dije pues son del sistema operativo) algún programa no funcione, lo cual nunca me ha pasado a mi y les cuento que ya llevo 5 años usando esta herramienta por eso me atrevo a compartirla. Así que si en caso fuera así usted puede volverlas a marcar todas y dejarlas como estaban (solo que eso demora), o también puede deducir cual es el contador de desempeño que necesite habilitar observando cuál es la aplicación:

![](images/image_005.jpg)  

**Esta herramienta estaba** en la [página de Microsoft](https://blogs.technet.microsoft.com/askperf/2010/03/04/two-minute-drill-disabled-performance-counters-and-exctrlst-exe/) pero ya no, ellos ultimamente han eliminado muchas cosas.  

**Podría funcionar en Windows 10.-** Esta herramienta la probé una vez en Windows 10 y funcionó bien, sin embargo desinstalé windows 10 por ser muy lento y dejé nomás Windows 7 (si la computadora hubiera sido más rapida dejaba a Win 10) y por no haber podido probar mas tiempo, no se que tan bien funcione, pero podría funcionar bien, tal vez alguno de ustedes pueda probar la herramienta y compartir sus experiencias.  

**En VirtualBox y otras Máquinas Virtuales.-** Es recomendable usar esta herramienta en las máquinas virtuales pues para que se hagan más livianas

Dios les bendiga
