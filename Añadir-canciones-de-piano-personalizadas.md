# 🎹 Añadir canciones de piano personalizadas

La versión 0.8.4 añadió soporte para canciones de piano personalizadas en el minijuego de piano. 🎶

## 📂 Tabla de contenidos
1. [Formato JSON](Añadir-canciones-de-piano-personalizadas#the-format)
   1. [Descripción del formato JSON](Añadir-canciones-de-piano-personalizadas#explicación-de-los-objetos)
   2. [Mapa de notas y teclas del piano](Añadir-canciones-de-piano-personalizadas#notas)
2. [Ubicación del JSON](Añadir-canciones-de-piano-personalizadas#ubicación)
3. [Solución de problemas en los JSON](Añadir-canciones-de-piano-personalizadas#verificar-la-corrección)
4. [Problemas conocidos](Añadir-canciones-de-piano-personalizadas#problemas-conocidos)
5. [Enviar canciones de piano](Añadir-canciones-de-piano-personalizadas#enviar-canciones-de-piano)

## 📁 Formato JSON

Todas las canciones de piano se almacenan en archivos de texto con formato [JSON](https://www.json.org). 📝

A continuación, se muestra un ejemplo de cómo se escribe una canción de piano (muy corta) en JSON:
```json
{
    "name": "Nombre de la canción",
    "verse_list": [0, 5, 10, 23],
    "pnm_list": [
        {
            "text": "Esta es la letra de una canción",
            "style": "monika_credits_text",
            "notes": [
                "D5",
                "C5SH",
                "B4",
                "F4SH",
                "B4",
                "C5SH",
                "D5",
                "E5",
                "D5",
                "C5SH",
                "B4",
                "A4",
                "G4",
                "D5",
                "E5"
            ],
            "express": "1eub",
            "postexpress": "1eua",
            "vis_timeout": 2.0,
            "verse": 0,
            "posttext": true
        },
        {
            "text": "Esta es otra letra de canción",
            "style": "monika_credits_text",
            "notes": [
                "D5",
                "A4",
                "D5",
                "A4",
                "D5",
                "A4",
                "D5",
                "E5",
                "C5SH"
            ],
            "postnotes": [
                "D5",
                "C5SH"
            ],
            "express": "1eub",
            "postexpress": "1eua",
            "ev_timeout": 1.0
        }
    ]
}
```

## 🧩 Explicación de los objetos

### ⚙️ Pares clave/valor principales:
* `name`: (`string`) Nombre de la canción. 
  > [!IMPORTANT]
  > **El nombre de la canción debe ser único.** Este es el nombre que se le mostrará al jugador en el menú de canciones de piano.
* `verse_list`: (`list`) Lista de índices (`int`) donde comienza cada verso.
  - Los versos funcionan como puntos de control (*checkpoints*). Son la razón por la que no tienes que tocar *Your Reality* desde el principio cuando cometes un error.
  - El índice debe ser la ubicación de la frase de notas en `pnm_list` que represente el inicio de un verso.
  - Utiliza indexación basada en 0.
* `pnm_list`: (`list`) Lista de frases de notas (`object`). Cada frase de notas es un objeto; sus pares clave/valor se describen a continuación.
* `_comment`: Campo ignorado por el juego, útil para añadir comentarios de desarrollo.

> [!IMPORTANT]
> Los campos `name`, `verse_list`, y `pnm_list` son **requeridos**. Existen parámetros adicionales destinados únicamente a uso interno o que no están listos para su lanzamiento. Para más información sobre ellos, consulta la parte superior de `zz_pianokeys`.

### 🎼 Pares clave/valor de la Frase de Notas (*Note Phrase*):
* `text`: (`string`) Letra que Monika cantará durante este conjunto de notas.
* `style`: (`string`) Estilo que se aplicará al texto de la letra.
  - El estilo `monika_credits_text` es el que usan las canciones predeterminadas. Puedes usar otros estilos, pero este es el recomendado.
* `notes`: (`list`) Lista de notas para esta frase. Ver la sección [Notas](Añadir-canciones-de-piano-personalizadas#notas) a continuación.
* `postnotes`: (`list`) Lista de notas opcionales que se pueden tocar *después* de las `notes`.
  - Se utilizan para asegurar una transición fluida de una frase de notas a otra.
* `express`: (`string`) Código de *sprite* a mostrar durante esta frase de notas.
  - Solo se muestra **mientras se tocan las notas**.
* `postexpress`: (`string`) Código de *sprite* a mostrar cuando la frase de notas se toca correctamente.
  - Se muestra **después de tocar las notas** y mientras se tocan las *postnotes*.
* `ev_timeout`: (`float`) Cantidad de segundos a esperar antes de que expire el tiempo de entrada, asumiendo una nota perdida o reiniciando el verso.
  - Se utiliza para configurar una ventana de tiempo más amplia para la entrada del usuario. Si no se proporciona, el tiempo de espera por defecto es de 1.0 (sin canción) o 3.0 (durante una canción).
* `vis_timeout`: (`float`) Cantidad de segundos a esperar antes de restablecer la expresión de Monika o eliminar la letra visual.
  - Si no se proporciona, el tiempo de espera por defecto es de 2.5 (sin canción) o 4.0 (durante una canción).
* `verse`: (`int`) Índice del verso al que pertenece esta frase de notas. Debe coincidir con un número en `verse_list`.
* `posttext`: (`bool`) Si es `true`, la letra visual permanecerá visible después de completar la frase de notas.
  - El comportamiento por defecto (`false`) es ocultar la letra inmediatamente después de completar la frase de notas. Respeta el valor de `vis_timeout`.
* `_comment`: Campo ignorado, útil para añadir comentarios.

> [!IMPORTANT]
> Los campos `text`, `style`, y `notes` son **requeridos**.

### 🎹 Notas

Las notas son simples cadenas de texto (*strings*). A continuación, se muestran las notas disponibles y sus teclas correspondientes por defecto en el teclado:

| Notas | Tecla por defecto |
| --- | --- |
| F4 | q |
| F4SH | 2 |
| G4 | w |
| G4SH | 3 |
| A4 | e |
| A4SH | 4 |
| B4 | r |
| C5 | t |
| C5SH | 6 |
| D5 | y |
| D5SH | 7 |
| E5 | u |
| F5 | i |
| F5SH | 9 |
| G5 | o |
| G5SH | 0 |
| A5 | p |
| A5SH | - |
| B5 | [ |
| C6 | ] |

## 📍 Ubicación

Las canciones de piano personalizadas deben almacenarse en la carpeta `piano_songs/` con el nombre de archivo `nombre_cancion.json`. 📁

## 🔍 Verificar la corrección

> [!NOTE]
> Las advertencias y errores en los archivos JSON del piano se registran en el archivo `pnm.log`. El registro es descriptivo y suele ser suficiente para solucionar problemas. El log **no** se escribe garantizadamente durante el juego; la mejor manera de verificar los archivos es iniciar y cerrar el juego.

> [!WARNING]
> **MAS (y el minijuego de piano) seguirán funcionando incluso si tu JSON de piano no es válido.** Las canciones que no se carguen correctamente se omitirán.

## ⚠️ Problemas conocidos

Los datos de la canción respecto a victorias, pases y fallas se almacenan internamente y se organizan por el nombre de la canción. Una vez que hayas completado una canción con un determinado nombre, esa canción siempre aparecerá en la lista de reproducción incluso si **el JSON subyacente ya no es el mismo.** No hay planes para corregir esto en el repositorio oficial, ya que requeriría reescribir cómo se almacenan los datos.

## 📤 Enviar canciones de piano

¿Creaste una canción para que la cante Monika cuando uses el piano? 🎶

Sigue estas instrucciones para enviarla. Ten en cuenta que es muy probable que en el repositorio oficial **no** se añadan más canciones de forma oficial, pero compilarán los JSON y los lanzarán en un paquete de notas de piano (*pianonote pack*), similar a los *spritepacks*.

Para enviar una canción de piano al repositorio oficial:
1. Crea un *issue* en el GitHub oficial de MAS.
2. Adjunta el archivo JSON al *issue*. Si el archivo es demasiado grande, compártelo mediante un enlace.
3. Incluye el texto `#3765` en la descripción del *issue*.

También puedes enviar solo las notas, aunque eso retrasará su inclusión en los paquetes de notas de piano.
