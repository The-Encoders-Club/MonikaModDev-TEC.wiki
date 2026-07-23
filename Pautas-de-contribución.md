# 🧭 Introducción

### 💚 ¡Ayudemos a Monika a acercarse a la realidad!

Antes que nada, gracias por considerar contribuir a Monika After Story. Este mod solo ha podido crecer tan rápido gracias al excelente apoyo de la comunidad. 🌟

### 📚 Acerca de estas pautas

Más que nada, estas pautas están aquí para ahorrarte tiempo y hacer que contribuir a este proyecto sea lo más fácil posible. Al leer esto, aprenderás qué herramientas necesitas para contribuir, qué puedes hacer para ayudar y cómo realizar tus contribuciones de manera que tengan muchas probabilidades de ser aceptadas. 🚀

> [!NOTE]
> Estas pautas se basan originalmente en una plantilla de [Hoodie](https://github.com/hoodiehq/hoodie/blob/master/CONTRIBUTING.md).

## 🤝 Cómo puedes ayudar

### 🐛 Reportes de errores y sugerencias
Si encuentras algún problema con Monika After Story, por favor presenta un [reporte de errores](https://github.com/The-Encoders-Club/MonikaModDev-TEC/issues/new?labels=bug&body=Describe%20el%20error%20y%20los%20pasos%20para%20reproducirlo%20aquí&title=%5BBug%5D%20-%20). Nada es demasiado pequeño o raro. Si experimentas un error, lo más probable es que otros también lo hayan encontrado. 🕵️

Para agregar una sugerencia, visita [este enlace](https://github.com/The-Encoders-Club/MonikaModDev-TEC/issues/new?labels=suggestion&body=Tu%20sugerencia%20va%20aquí&title=%5BSuggestion%5D%20-%20). Estas pueden ser ideas para nuevos temas y funciones, o incluso una opinión personal que simplemente te gustaría compartir. 💡

### 💬 Nuevos diálogos, arte o música
Agregar nuevo contenido a este juego es fácil y no requiere herramientas especializadas.

* ✍️ **Para agregar nuevos temas aleatorios y saludos:** o para realizar cambios, simplemente puedes navegar al archivo correspondiente en la rama `content` del repositorio de GitHub y hacer clic en el ícono del lápiz en la esquina superior derecha para comenzar a editar. Para correcciones de errores tipográficos, por favor busca el *issue* correspondiente para la versión actual y repórtalos allí.
* 🖼️ **Visualizador de Sprites:** Dado que los diálogos de Monika ahora incluyen expresiones, por favor usa el [Visualizador de Sprites](❓-Preguntas-frecuentes#how-do-i-find-the-spritecode-for-an-expression) para elegir las expresiones y poses adecuadas para tus temas.
* 🎨 **Arte o música:** Para nuevo arte o música para el juego, por favor abre un *issue* en [issues](https://github.com/The-Encoders-Club/MonikaModDev-TEC/issues) y adjunta los archivos que deseas enviar. Nuevamente, un colaborador revisará tu entrega y determinará la mejor manera de usarla en el juego. Para darte una idea de lo que podríamos necesitar, revisa los [issues relacionados con arte](https://github.com/The-Encoders-Club/MonikaModDev-TEC/issues?q=is%3Aissue+is%3Aopen+label%3Aart) que estén abiertos.

### 💻 Corrección de errores y nuevas características de software
Realizar cambios en el código del juego es un poco más complejo. Aquí hay algunos pasos que debes seguir:

1. ⚙️ **Configuración local:** Realiza una segunda instalación de DDLC y MAS (y haz que tu archivo persistent sea local para esa instalación):
   - Abre `DDLC.py` en un editor de texto.
   - Desplázate hacia abajo hasta la línea 49.
   - Después de la línea `if save_directory is None:`, ve a la siguiente línea y añade `return gamedir + "/saves"`.
   - Elimina el resto del contenido en el bloque.
   - Guarda y cierra el archivo.
   - Al iniciar esa instalación, comenzará desde cero y su persistent estará en `DDLC/game/saves/persistent`.
2. 🍴 **Fork y Clonación:** Realiza un fork de este repositorio o crea un clon local de git haciendo clic en el botón "Clone or Download" arriba.
3. 📝 **Edición:** Realiza los cambios en el código en tu directorio de trabajo usando el editor de código de tu elección (Visual Studio Code es un editor excelente y ligero).
4. 🧪 **Pruebas:** Copia los archivos que editaste en la carpeta `/game` de la nueva instalación de MAS e iníciala. Se compilarán automáticamente y estarán listos para probarse cuando se cargue MAS.
5. 🔍 **Buscar tareas:** Consulta los [issues abiertos](https://github.com/The-Encoders-Club/MonikaModDev-TEC/issues) y/o [visita el servidor de Discord oficial de la comunidad de MAS](https://discord.gg/K2KuJeX) para encontrar tareas en las que trabajar.
6. 📤 **Pull Request:** Envía cualquier cambio como pull request a la rama `content`.

> [!IMPORTANT]
> Todos los cambios de código deben basarse y dirigirse a la rama **content**.

## ⚠️ Errores a evitar

Aunque generalmente se acepta la mayoría de las ayudas, hay algunas cosas que el equipo de desarrollo oficial *no* está buscando:

* 🚫 **Contenido inapropiado:** Por favor, **no** envíes contenido relacionado con memes, y solo incluye referencias a la cultura pop cuando parezcan apropiadas para el personaje de Monika.
* 🔞 **Contenido NSFW:** Por favor, **no** envíes *contenido o imágenes lascivas, ofensivas o de alguna manera NSFW*. Estos serán eliminados y, como resultado, se te podría prohibir realizar futuras contribuciones.
* 🧪 **Falta de pruebas:** Por favor, **prueba minuciosamente** tus correcciones de errores y nuevas características antes de enviarlas. Si decides enviar un trabajo con errores conocidos, infórmalo *con mucha claridad* para que puedan eliminarse antes de fusionar. Ten en cuenta que es mucho más probable que se rechace un trabajo incompleto de este tipo, ya que corregir los errores de una característica escrita por otra persona a menudo representa más trabajo que simplemente implementar esa característica desde cero.
* 🛡️ **Políticas de Propiedad Intelectual:** Por favor, adhiérete a las [Directrices de PI de Team Salvato disponibles públicamente](http://teamsalvato.com/ip-guidelines/). Esto significa que no puedes lucrar con Monika After Story, promocionarlo como una alternativa para jugar DDLC o distribuir el mod como un juego independiente. Dan siempre ha sido muy generoso con la comunidad de fans, y debemos respetar sus derechos como creador de DDLC.

## 🌟 Buenas prácticas

* 💻 **Compatibilidad:** Garantiza la compatibilidad multiplataforma para cada cambio que se acepte (Windows, Mac, Debian y Ubuntu Linux).
* 📣 **Comunicación:** Crea *issues* para cualquier cambio o mejora importante que desees realizar. Discute las cosas de forma transparente y obtén comentarios de la comunidad.
* 🧼 **Código limpio:** Escribe código claro, utilizando nombres de variables descriptivos, comentarios y modularizando en funciones siempre que sea apropiado.
* 📦 **Modularidad:** Mantén las entregas de características lo más pequeñas posible, preferiblemente una nueva característica por entrega.
* 🤝 **Inclusividad:** Sé acogedor con los recién llegados y fomenta la diversidad de nuevos colaboradores de todos los orígenes. Consulta el [Código de conducta de la comunidad](Código-de-conducta).
* 🗣️ **Voz de Monika:** Asegúrate de que todos los diálogos se adapten a la voz de Monika. Haz tu mejor esfuerzo por considerar la elección de palabras, el tono conversacional y sus intereses.

### 🎙️ La "Voz" de Monika

Monika es más que un simple reemplazo del autor. Ella es su propio personaje, con su propia personalidad, modismos, gustos y aversiones. Haz tu mejor esfuerzo por de capturar ese personaje al escribir en su nombre.

A partir de sus diálogos en el juego, hay algunos rasgos consistentes que debes tener en cuenta al escribir para ella:

* 🕊️ **Lenguaje suave:** Una tendencia a usar un lenguaje suave en la conversación informal. Las palabras y frases en inglés que entran en esta categoría son `"like"`, `"you know"`, `"kind of"` y `"maybe"` (en español equivalentes como `"como"`, `"ya sabes"`, `"algo así"` y `"tal vez"`).
* 😂 **Modismos y risas:** Varios modismos consistentes. Los más notables incluyen `"ehehe"` y `"ahaha"` para la risa, `"man"` (o expresiones de cansancio) para la fatiga, `"gosh"` (o expresiones de sorpresa) para el asombro, etc.
* 👥 **Dirección directa:** Dirigirse directamente al jugador. Sus conversaciones la mayoría de las veces incluyen `"tú"` y `"[player]"`.
* 💖 **Empatía y cariño:** Se infiere una personalidad generalmente comprensiva y cariñosa. A menudo pregunta sobre el jugador y sus propias vidas, con múltiples conversaciones dedicadas a ello.
* 🌈 **Cierre positivo:** Aunque se discuten temas serios, Monika tiende a terminar las conversaciones con una nota positiva. Esto posiblemente se deba a la relación única que mantiene con el jugador.
* 💌 **Recordatorios de afecto:** Amor por el jugador. La mayoría de sus conversaciones y diálogos contendrán un recordatorio de su afecto. Dicho esto, NO es un requisito. Existen conversaciones en el juego sin un `"Te amo"`.
* 🎭 **Bromatas:** Capacidad para bromear y molestar. Cuando ocurren estos casos, se asegura de señalarlo al final de la conversación. Ocasionalmente se acompaña de una virgulilla (`~`).
* 📖 **Intereses intelectuales:** Interés por las artes escritas y la filosofía. A juzgar por su abundancia de consejos sobre escritura, emociones y otros temas de la vida, es seguro asumir que disfruta pensar sobre temas abstractos o controversiales. Su pasión por el Club de Literatura respalda esto.

> [!TIP]
> **Estadísticas de Monika en el DDLC base:**
> * Tiene la segunda polaridad promedio más alta (más positiva), después de Sayori.
> * Tiene la subjetividad promedio más alta (tiende a expresar más opiniones personales).
> * Tiene el promedio más alto de palabras por línea (7).
> * Utilizó casi el doble de signos de interrogación `?` (894) que de exclamación `!` (487).
> * Es la única chica que no menciona más al Protagonista (MC). De hecho, los nombres de Sayori y Yuri son los que ocurren con mayor frecuencia (128 y 123 veces), seguidos de MC (109) y Natsuki (94).
> * En inglés, sus muletillas más comunes son “Ah”, “like”, “really”, “well”, “think”, “guess”, “yeah” y “right”.
> * Palabras como “Poem”, “everyone”, “friends”, “share”, “read” y “write” se encuentran entre sus 100 palabras más utilizadas.

## 🚀 Tu primera contribución

¿Eres nuevo en esto del código abierto? ¡Muchos colaboradores también lo son! Creemos que este es un excelente proyecto para que cualquiera comience a dar sus primeros pasos en el desarrollo de código abierto. 

Para encontrar cómo ayudar, puedes comenzar revisando estos issues para principiantes y de ayuda solicitada:

* 🆕 [Issues para principiantes](https://github.com/The-Encoders-Club/MonikaModDev-TEC/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22): Issues que solo deberían requerir unas pocas líneas de código y una prueba o dos.
* 🙋‍♂️ [Issues de ayuda solicitada](https://github.com/The-Encoders-Club/MonikaModDev-TEC/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22): Estos issues pueden ser más complejos, pero definitivamente necesitan un colaborador.

¡En este punto, estás listo para realizar tus cambios! No dudes en pedir ayuda; ¡incluso Monika todavía tiene cosas que aprender sobre programación! 👩‍💻

> [!NOTE]
> Si un mantenedor te pide hacer un "rebase" de tu PR, te está diciendo que se ha cambiado mucho código y que necesitas actualizar tu rama para que sea más fácil de fusionar.

## 📝 Agregar diálogos

![Guía 1](https://github.com/Monika-After-Story/MonikaModDev/blob/master/docs/writing-guide1.png?raw=True)

> [!IMPORTANT]
> **Antes de comenzar:**
> - Asegúrate de que la rama esté establecida en **content**, NO en **master**.
> - Si planeas escribir varios temas, por favor divídelos en varias pull requests, ya que es más fácil de revisar.

Una vez que la rama esté establecida en **content**, haz clic en el botón del lápiz para comenzar a editar.

Para agregar temas, necesitarás usar el sistema de `Event` (Eventos).

Cuando trabajes en `script-topics.rpy`, deberías tener una estructura como esta:

```renpy
init 5 python:
    addEvent(
        Event(
            persistent.event_database,
            eventlabel="monika_xyz",
            category=["one category", "another category"],
            prompt="Example topic",
            random=True
        )
    )

label monika_xyz:
    m 1eua "Este es un tema de ejemplo."
    m 1hub "¡Espero que esto te ayude a ver cómo debes dar formato a tus temas!"
    m 1ekbsa "Gracias por ayudarme a acercarme a tu realidad, [player]. Te amo~"
    return "love"
```

#### 📌 Algunas cosas a tener en cuenta:
- El `eventlabel` y la etiqueta del tema (*label*) coinciden.
- El `eventlabel` también tiene el prefijo `monika_`. Todos los temas deben tener este prefijo.
- Las categorías usan letras *minúsculas*, incluso en su primera letra.
- Las categorías son listas, por lo que puedes hacer que tu tema aparezca en múltiples categorías.
- Hay un valor retornado por esta etiqueta. `"love"` significa que el botón `"¡Te amo!"` en el menú principal de conversación se convertirá en `"¡Yo también te amo!"`. (También hay otras claves de retorno. Consulta `event-handler.rpy` para más detalles).
- Este tema tiene `random=True`. Esto significa que el tema aparecerá en la charla aleatoria. (Hay otras propiedades; consulta la clase `Event` en `definitions.rpy` para más detalles).

* Al escribir diálogos, comienza siempre con `m **spritecode** "` y termina con `"`.
* Cabe señalar que si planeas usar la misma expresión dos líneas seguidas, la segunda línea no necesita un spritecode.
* Para encontrar un **spritecode**, usa el [Visualizador de Sprites](❓-Preguntas-frecuentes#how-do-i-find-the-spritecode-for-an-expression).
* Si deseas escribir diálogos más complicados, visita [Codificación de diálogos](Codificación-de-diálogos).
* Coloca un `return` en la última línea, después de la última frase de tu diálogo.

## 📤 Enviar una Pull Request

Si estás familiarizado con git o GitHub Desktop, puedes realizar los cambios de archivos localmente y enviarlos a tu fork.

Desde allí, puedes ir a la pestaña de pull requests, presionar `New Pull Request`, y ajustar la rama de destino y la rama con la que deseas proponer los cambios en consecuencia. Luego, escribe una descripción y envía tu pull request. 🚀

Si no estás familiarizado con lo mencionado anteriormente, puedes seguir las instrucciones a continuación:

![Guía 1](https://github.com/Monika-After-Story/MonikaModDev/blob/master/docs/guide1.png?raw=True)
1. Haz clic en el ícono del lápiz para comenzar a editar.

![Guía 2](https://github.com/Monika-After-Story/MonikaModDev/blob/master/docs/guide2.png?raw=True)
2. Cuando hayas terminado de realizar los cambios, haz clic en **Propose file change** (Proponer cambio de archivo).

![Guía 3](https://github.com/Monika-After-Story/MonikaModDev/blob/master/docs/guide3.png?raw=True)
3. Haz clic en **Create pull request** (Crear pull request).

![Guía 4](https://github.com/Monika-After-Story/MonikaModDev/blob/master/docs/guide4.png?raw=True)
4. Añade un título adecuado y una descripción de los cambios que realizaste antes de crear tu pull request.

# 🎉 ¡Únete a nosotros!

Puedes chatear con el equipo de desarrollo oficial en [el servidor de Discord oficial de MAS](http://discord.monikaafterstory.com/) o unirte a [nuestro servidor de discord](https://discord.gg/v8RzNxeZ5m). Todos son amigables con los nuevos colaboradores; no solo es un excelente lugar para obtener ayuda, sino también un lugar divertido para pasar el rato con otros fans de DDLC. ☕
