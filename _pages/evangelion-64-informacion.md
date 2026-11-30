---
title: "Información de Neon Genesis Evangelion 64"
permalink: /evangelion-64/informacion/
header:
  overlay_image: /img/headers/pages/Evan64Header.jpg
comments: false
---

<h2 style="text-align: center;"><strong><a href="/evangelion-64/informacion/">INFORMACIÓN</a> - <a href="/evangelion-64/descargar/">DESCARGAS</a> - <a href="/evangelion-64/capturas/">CAPTURAS</a></strong></h2>

# Índice

1. [Registro de revisiones](#punto1)
2. [Cómo aplicar un parche .XDELTA](#punto2)
3. [Instrucciones para aplicar el parche de traducción en Nintendo 64](#punto3)

<a name="punto1"></a>
### Registro de revisiones

 * 1.0 - Primera versión del parche:
   - Todos los textos y gráficos que contiene el juego están traducidos. 
   - Todos los diálogos que tienen subtítulos están traducidos. Por 
   desgracia, solo unos pocos diálogos tienen subtítulos y no hay planes 
   de organizar un doblaje fan.

<a name="punto2"></a>
### Cómo aplicar un parche .XDELTA

**Necesitarás el archivo original a modificar, el archivo xdelta 
correspondiente y la aplicación Delta Patcher** (puedes conseguirla en **[su página web](https://github.com/marco-calautti/DeltaPatcher/releases/){:target="_blank"}**)**.**

 - Abre el programa Delta Patcher.
 - Asegúrate de que la opción «Backup original file» esté activada en el 
   botón con forma de engranaje, junto al botón «Apply patch».
 - Pulsa en el botón con forma de carpeta que hay dentro del cuadro de 
   «Original file» y selecciona el archivo original que quieras modificar.
 - Pulsa en el botón con forma de carpeta que hay dentro del cuadro de 
   «XDelta patch» y selecciona el archivo .XDELTA.
 - Haz clic en «Apply patch» y se aplicará el parche a una copia del 
   archivo seleccionado que tendrá el sufijo «_PATCHED», mientras que el 
   archivo original se mantendrá igual.

Es posible que los antivirus interfieran con el programa de parcheado 
durante su funcionamiento, pero NO DEBES DESACTIVARLOS mientras utilizas el 
programa.

<a name="punto3"></a>
### Instrucciones para aplicar el parche de traducción en Nintendo 64

**Necesitarás tu copia de seguridad de la ROM en formato Z64, es decir, sin 
«byte-swapping»**, coincidente con un volcado válido de No-Intro.

Estas son las respectivas sumas de comprobación, o checksums:

```
  CRC-32: a10a86af
     MD5: 5e1940ca1236a76e8f2d15de0414ae55
   SHA-1: a9ba0a4afeed48080f54aa237850f3676b3d9980
```

Si tienes tu ROM en cualquier otro formato, deberás convertirla a Z64 sin 
«byte-swapping». Aplica el parche XDELTA correspondiente a la versión de 
Nintendo 64 siguiendo los pasos del punto 3.

*^*AVISO: muchos emuladores que no detectan correctamente el sistema de RAM de 
guardado de los juegos necesitarán que cambiéis este ajuste en las 
propiedades del juego:**
 - Tamaño de guardado predeterminado/Tipo de guardado/«Save Type»: 
   EEPROM de 16 kbits/16-kbit EEPROM

**Si intentas ejecutar la ROM traducida con un emulador y se queda en pantalla 
en negro, es muy probable que esté fallando esto.**

<h2 style="text-align: center;"><a href="/evangelion-64/"><strong>VOLVER</strong></a></h2>
