# 🎧 Añadir música personalizada

La versión 0.8.1 añadió soporte para música personalizada (formato OGG/VORBIS) en MAS ([#1592](https://github.com/Monika-After-Story/MonikaModDev/pull/1592)). 🎶

La versión 0.8.2 amplió el soporte para formatos de música adicionales (MP3, OPUS) así como la posibilidad de repetir fragmentos específicos de música mediante etiquetas de metadatos ([#1670](https://github.com/Monika-After-Story/MonikaModDev/pull/1670), [#1695](https://github.com/Monika-After-Story/MonikaModDev/pull/1695)).

## 🎶 Añadir música personalizada

Para añadir tu propia música, sigue estos pasos:
1. 📁 **Formatos compatibles:** Asegúrate de que la música que deseas añadir esté en formato **MP3**, **OGG/VORBIS** o **OPUS**.
2. 📂 **Crear carpeta:** Crea un nuevo directorio llamado `custom_bgm/` en tu carpeta principal de `DDLC/` si aún no existe.
3. 📥 **Copiar archivos:** Coloca tus archivos de música dentro de esa carpeta.
4. 🚀 **Ejecutar:** Inicia el juego.

## 🏷️ Nombres de canciones

* **En la versión 0.8.1:** Los archivos se muestran en el menú de música del juego con su nombre de archivo real.
* **En las versiones 0.8.2 o posteriores:** Los archivos se muestran en el menú de música utilizando sus etiquetas de metadatos internos de la siguiente manera:
  ```
  Artista - Título
  ```
  Si la etiqueta de *Artista* no existe, se usará únicamente el *Título*. Si la etiqueta de *Título* tampoco existe, se mostrará el nombre del archivo.

## 🔁 Bucle (Looping)

Por defecto, las canciones se repetirán de forma normal (desde el principio hasta el final). Para personalizar los puntos de repetición del bucle, existen dos métodos:
1. Usando etiquetas de bucle de MAS.
2. Usando etiquetas de bucle al estilo de RPGMaker.

> [!NOTE]
> Los puntos de bucle indican dónde se **repetirá** el audio, **no dónde comenzará**. Es decir, las canciones siempre comenzarán desde el principio la primera vez, pero después de llegar al final de la canción (o al punto de bucle final), se repetirán desde el punto de bucle inicial definido.

## 🎵 Etiquetas de bucle de MAS

> [!IMPORTANT]
> **Las etiquetas de bucle de MAS solo funcionan para archivos OGG/VORBIS y OPUS.**

1. 🎛️ Abre el archivo de audio en Audacity (o un programa de edición de audio similar).
2. 📤 Exporta el archivo como **OGG/VORBIS** o **OPUS** y edita sus metadatos.
3. 📝 Añade las siguientes etiquetas de metadatos:
   * `masloopstart`: Especifica la marca de tiempo (en segundos, ej. `15.5`) donde debe comenzar el bucle.
     - *Si no se define, el inicio de la canción se considerará como el punto de inicio del bucle.*
   * `masloopend`: Especifica la marca de tiempo (en segundos, ej. `120.3`) donde debe terminar el bucle y regresar al inicio de este.
     - *Si no se define, el final de la canción se considerará como el punto de finalización del bucle.*
4. 💾 Guarda los cambios y coloca el archivo de audio en la carpeta `custom_bgm/`.

## 🎮 Etiquetas de bucle de RPGMaker

> [!IMPORTANT]
> **Las etiquetas de bucle de RPGMaker solo funcionan para archivos OGG/VORBIS.**

Puedes configurar bucles compatibles siguiendo las instrucciones de la guía de RPGMaker en [este enlace](https://rpgmaker.net/tutorials/1341/). 🔗
