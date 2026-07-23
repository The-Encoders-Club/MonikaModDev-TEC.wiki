# 🏞️ Añadir fondos personalizados

Esta guía te ayudará a comprender cómo funciona el sistema de ubicaciones (*location system*) de MAS para añadir tus propios fondos personalizados. 🗺️

## 📂 Tabla de contenidos
* [Introducción](Añadir-fondos-personalizados#bienvenido-a-la-guía-de-ubicaciones-para-principiantes)
* [Paso 1 - Carpetas y archivos](Añadir-fondos-personalizados#paso-1-carpetas-y-archivos-que-necesitas-saber)
* [Paso 2 - Imágenes y edición](Añadir-fondos-personalizados#paso-2-imágenes-y-edición)
* [Paso 3 - Nombres y carpetas](Añadir-fondos-personalizados#paso-3-nombres-de-imágenes-y-carpetas)
* [Paso 4 - Preparación del código](Añadir-fondos-personalizados#paso-4-preparación-del-código)
* [Paso 5 - IDs de fondo](Añadir-fondos-personalizados#paso-5-ids-de-fondo)
* [Paso 6 - Mapas climáticos (MASWeatherMaps)](Añadir-fondos-personalizados#paso-6-mapas-climáticos-de-mas)
* [Paso 7 - Administrador de filtros (MASFilterManager)](Añadir-fondos-personalizados#paso-7-administrador-de-filtros-de-mas)
* [Paso 8 - Desbloqueo y puntos de programación](Añadir-fondos-personalizados#paso-8-desbloqueo-del-fondo-y-puntos-de-programación)
* [Paso 9 - IDs de imagen](Añadir-fondos-personalizados#paso-9-ids-de-imagen)
* [Paso 10 - ¡Terminando!](Añadir-fondos-personalizados#paso-10-terminando)
* [Paso 11 - Objetos decorativos](Añadir-fondos-personalizados#paso-11-objetos-decorativos)

> [!NOTE]
> Esta guía está actualizada con la versión que incluye el atardecer, pero no contiene detalles sobre cómo crear filtros personalizados de Ren'Py.

### Bienvenido a la guía de ubicaciones para principiantes
*Esta guía está destinada a aquellos que tienen poca o ninguna experiencia en programación. Si tienes más experiencia, ¡siéntete libre de leer rápidamente los pasos que necesitas!* 💡

> [!NOTE]
> **¡Importante!:** Por simplicidad, nos referiremos a la carpeta principal donde se guarda MAS como **DDLC**. La tuya puede llamarse de forma diferente (como `DDLC-1.1.1-pc`) dependiendo de la versión de DDLC que estés ejecutando o si cambiaste el nombre de la carpeta.

> [!IMPORTANT]
> **Adenda: El selector de ubicación se desbloquea mediante dos condiciones:**
> 1. Haber creado con éxito un archivo `.rpy` para tu fondo de elección en la carpeta de submods.
> 2. Cumplir con un requisito mínimo de afecto con Monika (Enamorada, o 400+).

## 📁 Paso 1: Carpetas y archivos que necesitas saber

Este paso es el más importante si nunca has añadido submods ni alterado los gráficos en MAS. Para añadir fondos, necesitaremos entender solo **dos** directorios de archivos dentro de MAS:

1. **La carpeta de submods:** Aquí es donde guardarás los archivos `.rpy` que crearemos más adelante. Se encuentra en la carpeta `game` de tu instalación. La ruta se vería así: `DDLC/game/submods`. Debe estar vacía a menos que ya hayas añadido otros submods.
2. **La carpeta de recursos de ubicación:** El segundo directorio de archivos es `DDLC/game/mod_assets/location`. Si miras dentro de esta carpeta, verás otras carpetas, como la de la habitación espacial (*spaceroom*). No editaremos los archivos del *spaceroom*, pero los usaremos como punto de referencia y plantilla.

## 🖼️ Paso 2: Imágenes y edición

Para añadir un fondo personalizado, primero necesitaremos preparar las imágenes. Para esta guía, usaremos la habitación del Protagonista (MC). 🛏️

Si miras dentro de la carpeta `location/spaceroom`, verás que hay varias variaciones para diferentes condiciones climáticas y de tiempo. Si lo deseas, puedes hacer que tu fondo cambie dinámicamente con cualquier tipo de clima del juego. 

> [!IMPORTANT]
> Los únicos archivos **requeridos** son una versión de **día** y otra de **noche**. (El atardecer se puede manejar más adelante si no tienes una imagen para ello).

#### 📌 Consejos para la edición de imágenes:
* Las imágenes deben ser del mismo tamaño/resolución que los archivos del *spaceroom* (**1280x720** píxeles). Esto evita glitches gráficos o imágenes borrosas.
* Las imágenes deben guardarse en un formato compatible con Ren'Py (típicamente archivos **.png**).
* Si tienes preguntas sobre los filtros de imagen del proyecto oficial, consulta la comunidad oficial en GitHub.

## 🏷️ Paso 3: Nombres de imágenes y carpetas

A partir de aquí, las ubicaciones de los archivos y los nombres se vuelven muy importantes. Esto se debe a que cuando programemos, necesitaremos indicarle a MAS qué archivos usar. 📁

Ve a `DDLC/game/mod_assets/location` y crea una carpeta con el nombre de la ubicación que desees (ej. `bedroom`). Dentro de esta carpeta, añade tus variantes de día y noche.

Haremos que los nombres de los archivos coincidan con la estructura del *spaceroom*:
* **Ejemplo:** Si la imagen nocturna del *spaceroom* por defecto se llama `spaceroom-n.png`, tu archivo de habitación nocturna debería llamarse `bedroom-n.png`.

Al finalizar este paso, deberías tener:  
`DDLC/game/mod_assets/location/bedroom/` conteniendo `bedroom.png` y `bedroom-n.png`.

## 💻 Paso 4: Preparación del código

Aquí comenzaremos la parte de programación. Crea un archivo con extensión `.rpy` usando tu editor de texto preferido. Este archivo se colocará en la carpeta `DDLC/game/submods` cuando esté listo.

En los archivos oficiales de MAS, la definición de fondos se realiza mediante la clase `MASFilterableBackground`. Usaremos el código del *spaceroom* como plantilla. ⚙️

## 🆔 Paso 5: IDs de fondo

En el código del *spaceroom* podemos ver:
```renpy
init -1 python: 
    # Spaceroom por defecto
    mas_background_def = MASFilterableBackground(
        # ID
        "spaceroom",
        "Spaceroom",
```
* `mas_background_def = MASFilterableBackground(` le indica al juego que este fondo funciona con el sistema de filtros climáticos.
* La primera cadena (`"spaceroom"`) es el **ID único** de tu fondo. No debe repetirse en ningún otro fondo. Se recomienda añadir un prefijo como `submod_` (ej. `submodbedroom`) para evitar conflictos con actualizaciones oficiales.
* La segunda cadena (`"Spaceroom"`) es cómo se mostrará el nombre del salón en el selector de ubicaciones dentro del juego.

En nuestro archivo `.rpy`, el inicio se vería así:
```renpy
init -1 python: 
    mas_background_def = MASFilterableBackground(
        "submodbedroom",
        "Bedroom",
```

## 🌦️ Paso 6: Mapas climáticos de MAS (MASWeatherMaps)

A continuación, asignaremos los IDs de imagen a cada tipo de clima:
```renpy
        # mapeo de filtros a MASWeatherMaps
        MASFilterWeatherMap(
            day=MASWeatherMap({
                store.mas_weather.PRECIP_TYPE_DEF: "submod_day_mcbedroom",
            }),
            night=MASWeatherMap({
                store.mas_weather.PRECIP_TYPE_DEF: "submod_night_mcbedroom",
            }),
            sunset=MASWeatherMap({
                store.mas_weather.PRECIP_TYPE_DEF: "submod_ss_mcbedroom",
            }),
        ),
```
* Si no tienes imágenes para climas específicos (como lluvia o nieve), puedes omitirlos y el sistema usará por defecto la imagen definida en `PRECIP_TYPE_DEF`.
* Los nombres de los IDs de imagen (ej. `"submod_day_mcbedroom"`) deben ser únicos en el juego.

## ⚙️ Paso 7: Administrador de filtros de MAS (MASFilterManager)

El `MASBackgroundFilterManager` determina qué filtro de color (día, noche, atardecer) se muestra según la hora del día. Consta de 3 objetos `MASBackgroundFilterChunk`:

1. El primer bloque representa el tiempo entre la medianoche y el amanecer.
2. El segundo bloque representa el tiempo entre el amanecer y el atardecer.
3. El tercer bloque representa el tiempo entre el atardecer y la siguiente medianoche.

Si estás copiando los filtros del *spaceroom* original, tu código se vería así:
```renpy
        MASBackgroundFilterManager(
            MASBackgroundFilterChunk(
                False,
                None,
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_NIGHT,
                    60
                )
            ),
            MASBackgroundFilterChunk(
                True,
                None,
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_SUNSET,
                    60,
                    30*60,
                    10,
                ),
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_DAY,
                    60
                ),
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_SUNSET,
                    60,
                    30*60,
                    10,
                ),
            ),
            MASBackgroundFilterChunk(
                False,
                None,
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_NIGHT,
                    60
                )
            )
        ),
```

## 🔓 Paso 8: Desbloqueo del fondo y puntos de programación

Añadiremos los parámetros de desbloqueo:
```renpy
        unlocked=True,
        entry_pp=store.mas_background._def_background_entry,
        exit_pp=store.mas_background._def_background_exit,
    )
```
* Asegúrate de que `unlocked=True` esté configurado para que esté disponible en tu selector de fondos.
* Puedes añadir parámetros adicionales como `hide_calendar = True` (para ocultar el calendario en la pared), `disable_progressive = True` (para desactivar el clima progresivo automático), o `hide_masks = True` (para desactivar el renderizado del clima exterior).

## 🆔 Paso 9: IDs de imagen

Al final del archivo, definiremos las rutas reales de las imágenes asociadas a los IDs que declaramos en el Paso 6:
```renpy
image submod_day_mcbedroom = "mod_assets/location/mcbedroom/mcbedroom.png"
image submod_night_mcbedroom = "mod_assets/location/mcbedroom/mcbedroom-n.png"
image submod_ss_mcbedroom = MASFilteredSprite(
    store.mas_sprites.FLT_SUNSET,
    "mod_assets/location/mcbedroom/mcbedroom.png"
)
```
* Puedes usar la clase `MASFilteredSprite` para aplicar el filtro de atardecer automáticamente sobre tu imagen de día si no tienes una imagen de atardecer dedicada. 🌅

## 🏁 Paso 10: ¡Terminando!

El código completo de tu archivo `.rpy` debería lucir de la siguiente manera:
```renpy
init -1 python: 
    mas_background_def = MASFilterableBackground(
        "submodbedroom",
        "Bedroom",
        MASFilterWeatherMap(
            day=MASWeatherMap({
                store.mas_weather.PRECIP_TYPE_DEF: "submod_day_mcbedroom",
            }),
            night=MASWeatherMap({
                store.mas_weather.PRECIP_TYPE_DEF: "submod_night_mcbedroom",
            }),
            sunset=MASWeatherMap({
                store.mas_weather.PRECIP_TYPE_DEF: "submod_ss_mcbedroom",
            }),
        ),
        MASBackgroundFilterManager(
            MASBackgroundFilterChunk(
                False,
                None,
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_NIGHT,
                    60
                )
            ),
            MASBackgroundFilterChunk(
                True,
                None,
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_SUNSET,
                    60,
                    30*60,
                    10,
                ),
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_DAY,
                    60
                ),
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_SUNSET,
                    60,
                    30*60,
                    10,
                ),
            ),
            MASBackgroundFilterChunk(
                False,
                None,
                MASBackgroundFilterSlice.cachecreate(
                    store.mas_sprites.FLT_NIGHT,
                    60
                )
            )
        ),
        unlocked=True,
        entry_pp=store.mas_background._def_background_entry,
        exit_pp=store.mas_background._def_background_exit,
    )

    # Cargar datos de fondo en el sistema
    store.mas_background.loadMBGData()

image submod_day_mcbedroom = "mod_assets/location/mcbedroom/mcbedroom.png"
image submod_night_mcbedroom = "mod_assets/location/mcbedroom/mcbedroom-n.png"
image submod_ss_mcbedroom = MASFilteredSprite(
    store.mas_sprites.FLT_SUNSET,
    "mod_assets/location/mcbedroom/mcbedroom.png"
)
```

Guarda el archivo en tu carpeta `DDLC/game/submods/` con extensión `.rpy`. La próxima vez que inicies MAS, verás la opción en "Hablar > Ubicación". 🖼️

## 🎀 Paso 11: Objetos decorativos

Si deseas mostrar objetos de decoración en tu fondo (por ejemplo, adornos navideños o de Halloween), deberás registrarlos utilizando el sistema Deco. Consulta [El framework Deco para fondos](El-framework-Deco-para-fondos) para obtener información detallada sobre cómo implementarlo. 🎗️
