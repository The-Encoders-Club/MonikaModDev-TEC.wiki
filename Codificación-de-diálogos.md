# 📝 Estructura del diálogo

```renpy
init 5 python:
    addEvent(
        Event(
            persistent.event_database,
            eventlabel="monika_twitter",
            category=['monika'],
            prompt="Twitter",
            random=True
        )
    )

label monika_twitter:
    m 1eud "¿Sabías que estoy en Twitter?"
    # ...
    return
```

El diálogo estándar (diálogo que surge de forma aleatoria o es activado por el jugador usando la opción "Hablar/Oye Monika") se conoce como un **"tema"** (*topic*). La creación de un tema consta de dos partes: el bloque `init 5` y el diálogo real. El bloque `init 5` asigna propiedades al tema, las cuales pueden cambiar la forma en que se muestra y dónde se puede encontrar. 📚

## ⚙️ El bloque `init 5 python`

Aunque se utiliza "Tema" para referirse al diálogo estándar, la estructura detrás de un tema es un evento (`Event`). El bloque `init 5` se utiliza para asignar propiedades a estos eventos, así como para indicarle al sistema que un evento existe.

El objeto `Event` puede aceptar varias propiedades; las más utilizadas se muestran aquí:
```renpy
init 5 python:
    addEvent(
        Event(
            persistent.event_database,
            eventlabel="monika_topic_name",
            category=["nombre de categoría", "otro nombre de categoría"],
            prompt="Nombre del prompt",
            random=True,
            pool=True,
            conditional="<expresión_de_python_aquí>",
            action=<EV_ACTION_AQUÍ>,
            start_date=datetime.date.today(),
            end_date=datetime.date.today() + datetime.timedelta(days=1),
            rules={},
            aff_range=(mas_aff.NORMAL, None)
        )
    )
```

### 📌 Propiedades:
* `eventlabel`: La etiqueta (*label*) para tu tema. Debe corresponder a la etiqueta utilizada para el diálogo real. Los temas estándar deben usar el prefijo **`monika_`** en su etiqueta. **(Requerido)**
* `category`: Una lista de categorías (nombres) a las que pertenece este tema (deben ir en minúsculas). Se utiliza al visualizar el tema en "Repetir conversación" o "Oye Monika".
* `prompt`: El texto que se muestra en el botón que activará este tema.
* `random`: `True` permitirá que este tema se muestre de forma aleatoria (charla de Monika). (*Por defecto:* `False`)
* `pool`: `True` permitirá que este tema aparezca en el menú de no vistos (*Unseen*), así como en el menú "Oye Monika". (*Por defecto:* `False`)
* `conditional`: Un *string* condicional que representa la condición que debe cumplirse para que se ejecute la propiedad `action`.
* `action`: Una acción a realizar cuando la propiedad `conditional` del evento y (si aplica) `start_date` y `end_date` se cumplan.
  - *Acciones comunes:* `EV_ACT_QUEUE` (encolar), `EV_ACT_PUSH` (empujar), `EV_ACT_RANDOM`, `EV_ACT_POOL`, `EV_ACT_UNLOCK`.
* `start_date` / `end_date`: Marca el rango de fechas en que se puede mostrar el evento.
* `years`: Indica en qué años se mantendrán las propiedades de fecha. Si se proporciona una lista vacía (`[]`), el tema se repetirá anualmente.
* `rules`: Un diccionario de reglas especiales para el evento (por ejemplo, `"no_unlock"`, `"skip alert"`, `"force repeat"`, `"bookmark_rule"`).
* `unlocked`: `True` hará que este tema se muestre en su colección respectiva por defecto. (*Por defecto:* `False`)
* `aff_range`: Limita la disponibilidad del tema según el afecto actual de Monika (ej. `(mas_aff.NORMAL, None)`).

> [!IMPORTANT]
> **Las siguientes propiedades NO se cambiarán si ya existen objetos de evento para el eventlabel en el persistent:**
> - `random`, `unlocked`, `pool`, `conditional`, `action`, `start_date`, `end_date`.
> 
> En cambio, `aff_range`, `category`, `rules` y `prompt` siempre volverán al valor establecido en el último `addEvent`.

#### 💞 Niveles de afecto disponibles:
* `BROKEN` -> Rota.
* `DISTRESSED` -> Angustiada.
* `UPSET` -> Molesta (expresión neutral, no necesariamente enfadada).
* `NORMAL` -> Afecto estándar. Sonrisa habitual (`1eua`).
* `HAPPY` -> Feliz.
* `AFFECTIONATE` -> Cariñosa.
* `ENAMORED` -> Enamorada.
* `LOVE` -> Amor absoluto.

## 🗣️ Diálogo

El diálogo es código de diálogo estándar de Ren'Py. El formato general es:

```renpy
m spritecode "Diálogo"
```

## 🔑 Claves de retorno (Return Keys)

Si revisas algunos de los diálogos, encontrarás que algunos temas terminan con un valor de retorno en *string*, por ejemplo: `return "derandom"`, o combinaciones como `return "love|derandom"`.

### 📌 Claves de retorno disponibles:
* `"derandom"`: Quita la aleatoriedad de un tema tras finalizar para que no se repita automáticamente.
* `"no_unlock"`: Evita que el tema aparezca en la sección de repetir conversación.
* `"rebuild_ev"`: Reconstruye las listas de eventos (solo en casos de cambios drásticos de estado).
* `"idle"`: Pone a MAS en modo inactivo (modo "ya vuelvo" / *brb*).
* `"love"`: Convierte el botón de "¡Te amo!" en "¡Yo también te amo!".
* `"quit"`: Cierra el juego de forma segura (usado para despedidas).
* `"prompt"`: Regresa a la pantalla de charla principal directamente.

### 🎭 El sistema de *sprites*

El diálogo utiliza códigos de *sprites* (*spritecodes*). Para compilar estos códigos de expresión de forma visual, puedes utilizar el [Visualizador de Expresiones](❓-Preguntas-frecuentes#how-do-i-find-the-spritecode-for-an-expression).

Notarás al usar esto que los códigos de *sprites* se representarán en texto rosa o rojo:
* 🌸 **Rosa:** El *sprite* existe en el código fuente actual y se puede usar sin problemas.
* ⚠️ **Rojo:**
  > [!WARNING]
  > Si un código de *sprite* aparece en **rojo**, el *sprite* **no** existe en el código fuente del mod; si lo usas en el diálogo, Monika desaparecerá.

## 🛠️ El menú de herramientas (Tools Menu)

En el código fuente de Monika After Story, puedes ejecutar `MonikaModDev/tools/toolsmenu.py` con Python 2 para acceder a utilidades de desarrollo:

1. **Sprite Puller:** Genera listas de sprites de Monika y optimiza archivos `.rpy`. 📂
2. **Check Sprites:** Revisa que todos los códigos de sprites en tus archivos `.rpy` sean válidos y escribe los errores en `zzzz_badcodes.txt`. 🔎
3. **Make Sprites:** Genera sprites de forma interactiva seleccionando componentes (pose, ojos, boca) o mediante código de sprite. 🎭

## 🎛️ Creación de diálogos con menús

MAS utiliza su propio formato para los menús para evitar que la interfaz tape a Monika:
```renpy
m expression "Pregunta?{nw}"
$ _history_list.pop()
menu:
    m "Pregunta?{fast}"

    "Opción 1":
        # Diálogo/código para esta opción

    "Opción 2":
        # Diálogo/código para esta opción
```

#### 📌 Notas clave:
* La etiqueta `{nw}` hace que la pregunta se procese rápido para mostrar el menú de inmediato.
* El comando `$ _history_list.pop()` evita que la pregunta se duplique en el historial.
* La etiqueta `{fast}` muestra el texto de la pregunta al instante.

## 🔠 Uso de `if`, `elif` y `else`

Se utilizan para bifurcar el diálogo según condicionales lógicas de Python.

> [!NOTE]
> Recuerda que las comparaciones de igualdad usan `==` en lugar de `=`.
> Para strings, se recomienda usar `.lower()` para evitar problemas de mayúsculas (ej. `stringvar.lower() == "comparación"`).

## 🔄 Respuestas diferentes al volver a visitar un tema

Puedes saber cuántas veces se ha visto un tema con `mas_getEV("eventlabel").shown_count` y cambiar el diálogo según este contador:

```renpy
label monika_example:
    $ ev = mas_getEV("monika_example")

    if ev.shown_count == 0:
        m 1hub "¡Esta es la primera vez que ves este tema!"

    elif ev.shown_count == 1:
        m 3eub "Esta es la segunda vez que ves este tema."

    else:
        m 1wud "¡Vaya, [player], has visto este tema muchísimas veces!"
    return
```

## ⏱️ Uso de condicionales y fechas

La propiedad `conditional` del `Event` permite desbloquear o empujar acciones cuando la condición sea verdadera. Además, puedes configurar fechas de inicio (`start_date`) y finalización (`end_date`).

* `EV_ACT_QUEUE` -> Encola.
* `EV_ACT_PUSH` -> Empuja (prioritario).
* `EV_ACT_RANDOM` -> Agrega a la charla aleatoria.
* `EV_ACT_POOL` -> Agrega a la lista de temas para hablar.
* `EV_ACT_UNLOCK` -> Desbloquea en repeticiones.
