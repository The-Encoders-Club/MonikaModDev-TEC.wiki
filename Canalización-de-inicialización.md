# 🔄 ACTUALIZACIÓN:
> [!WARNING]
> **El equipo de desarrollo oficial no actualizará más esta lista debido a la gran cantidad de cambios en el código.**

Esta página explica todos los niveles de inicialización (*init levels*) utilizados en MAS, sirviendo como una línea de tiempo para los eventos de inicio. ⏱️
> [!NOTE]
> Aunque anteriormente se listaban todas las funciones, variables y constantes de forma detallada, ahora solo se incluye información resumida de cada evento de inicialización.

Los niveles de inicialización van desde -999 hasta 999. Es posible usar niveles inferiores o superiores, pero Ren'Py aconseja no hacerlo.
La inicialización de Python temprana (*early*) ocurre incluso antes de -999, y antes de que se cargue la variable `persistent`.

En general:
1. El framework de eventos (`Event`) se crea en early.
2. El registro (logging) se puede realizar después de -990. Las funciones de verificación de datos se pueden usar después de -990.
3. Las copias de seguridad de `persistent` se realizan en -900, limpiando además los datos obsoletos.
4. La manipulación del reloj del sistema (Time travel) se detecta en -890.
5. La migración de datos de guardado se realiza en -897.
6. La verificación de consistencia de datos ocurre en -895.
7. Los archivos residuales de actualizaciones fallidas se limpian en -894.
8. Los DelayedActions se pueden construir después de -880.
9. La pre-adición de DelayedActions ocurre después de -880.
10. Las funciones constructoras de DelayedAction deben definirse antes de -875.
11. El guardado de datos históricos se realiza en -800.
12. La base de datos de bloqueos se puede usar después de -500.
13. El sistema Docking Station (para llevar de viaje a Monika) se puede usar después de -45.
14. El valor numérico de afecto se puede cargar después de -10.
15. Las imágenes de los sprites de Monika se pueden construir después de -5.
16. Las bases de datos se mapean a códigos y los conjuntos de años se limpian en 4.
17. Todos los temas de diálogo (topics) se crean en el nivel 5.
18. Las funciones de eventos (EV) se pueden usar después de 6.
19. El mapeo de migración de actualizaciones se configura en 9.
20. Los scripts de actualización del mod se ejecutan en 10.
21. Las funciones de afecto se pueden usar después de 20.
22. Los sprites basados en JSON se cargan en 190.
23. Los datos de elementos seleccionables se cargan de persistent en 200.
24. Las imágenes finales del juego se construyen en 500.
25. Las superposiciones (overlays) se pueden ocultar, mostrar, habilitar o deshabilitar después de 501.
26. Las canciones de piano en formato JSON se cargan en 800.
27. El mapa en tiempo de ejecución de DelayedAction se carga en 994.
28. Los DelayedActions de la etapa init se ejecutan en 995.
29. Los scripts de actualización tardía se ejecutan en el nivel 999.

# 📂 ENLACES RÁPIDOS

## Niveles

* [early](#early)
* [-999](#-999)
* [-990](#-990)
* [-985](#-985)
* [-950](#-950)
* [-900](#-900)
* [-897](#-897)
* [-895](#-895)
* [-894](#-894)
* [-890](#-890)
* [-880](#-880)
* [-875](#-875)
* [-876](#-876)
* [-860](#-860)
* [-850](#-850)
* [-816](#-816)
* [-815](#-815)
* [-810](#-810)
* [-800](#-800)
* [-750](#-750)
* [-600](#-600)
* [-500](#-500)
* [-150](#-150)
* [-101](#-101)
* [-100](#-100)
* [-45](#-45)
* [-21](#-21)
* [-20](#-20)
* [-11](#-11)
* [-10](#-10)
* [-9](#-9)
* [-5](#-5)
* [-4](#-4)
* [-3](#-3)
* [-2](#-2)
* [-1](#-1)
* [0](#0)
* [1](#1)
* [2](#2)
* [4](#4)
* [5](#5)
* [9](#9)
* [10](#10)
* [11](#11)
* [15](#15)
* [20](#20)
* [21](#21)
* [100](#100)
* [189](#189)
* [190](#190)
* [200](#200)
* [205](#205)
* [500](#500)
* [501](#501)
* [790](#790)
* [800](#800)
* [810](#810)
* [899](#899)
* [900](#900)
* [970](#970)
* [994](#994)
* [995](#995)
* [999](#999)

Ahora, los niveles de inicialización reales:

# early
[volver arriba ⬆️](#quicklinks)

## global (definitions)
Aquí se definen las clases `Event`, `MASButtonDisplayable`, `MASQuipList` y `MASMailbox`.
También incluye la estructura básica del framework Event.

### 📥 Importaciones
* `singleton`
* `datetime`

### 🏷️ Constantes
* `MAS_MONIKA_Z` - orden z (zorder) para la visualización de Monika
* `MAS_BACKGROUND_Z` - orden z (zorder) para la visualización del fondo (bg)
* `EV_ACT*` - constantes de acción de EV + lista de esas constantes

### 🧩 Clases
* `Event` - core class that represents basically every topic
* `MASButtonDisplayable` - visualizable principal que puede actuar como un botón en elementos visualizables personalizados
* `MASQuipList` - clase gestora de frases rápidas (quips) para una administración sencilla. No se usa a menudo, pero puede lanzar etiquetas aleatorias de forma limpia
* `MASMailbox` - ayudante de comunicación asíncrona entre objetos. Los usuarios deberían extender esta clase en lugar de usarla directamente.
* `MASLinearForm` - clase para representar funciones lineales, utilizada en zonas de clic (clickzones)
* `MASEdge` - clase para representar una línea de 2 puntos (borde), utilizada en zonas de clic (clickzones)
* `MASClickZone` - zona poligonal que reacciona al hacer clic dentro. Capaz de usar una lista de vértices arbitraria.
* `MASInteractable` - clase base para todos los elementos visualizables interactivos que usan zonas de clic (clickzones)

## `mas_ev_data_ver` (event-handler)
Declara todas las funciones de verificación.

### 📥 Importaciones
* `__builtin__`
* `datetime`

## global (event-handler)
Las constantes de Flowcheck (FC) se definen aquí.

### 🏷️ Constantes
* `MAS_FC_*` - constantes de comprobación de flujo (flowcheck) y lista de las mismas para el framework de DelayedAction

## global (zz_backup)
Realiza comprobaciones de persistent y desactiva el sistema de copias de seguridad si es necesario.

# -999
[volver arriba ⬆️](#quicklinks)

## global (definitions)
Establece la comprobación de `not_finite_loop` a 120 segundos en lugar de 60.
También crea la carpeta log si no existe.

### 📥 Importaciones
* `os`

## `_mas_dm_dm` (`zz_dm`)
Contiene todas las funciones así como la versión de datos actual para las migraciones de datos.
Todas las funciones de migración de datos se ubican aquí.

### 📥 Importaciones
* `store`

# -990
[volver arriba ⬆️](#quicklinks)

## `mas_utils` (definitions)
Las funciones de utilidad principales se definen aquí.

### 📥 Importaciones
* `store`
* `os`
* `stat`
* `shutil`
* `datetime`
* `codecs`
* `platform`
* `time`
* `expanduser` from `os.path`
* `LogFile` from `renpy.log`

### ⚙️ Funciones
* `clean_gui_text` - limpia el texto de la interfaz eliminando símbolos clave
* `copyfile` - copia archivos de una ubicación a otra 
* `getMASLog` - obtiene el archivo de registro apropiado para escribir logs
* `logrotate` - realiza la rotación de registros para un log dado
* `pdget` - GET de diccionario protegido (Protected Dict GET). Obtiene un elemento de un diccionario con protección para Nones y similares
* `trydel` - intenta eliminar un archivo en una ruta
* `tryparsedt` - intenta parsear una cadena a un objeto datetime
* `tryparseint` - intenta parsear un valor a entero
* `trywrite` - intenta escribir un archivo
* `writelog` - escribe mensajes en el registro (log) de MAS

# -985
[volver arriba ⬆️](#quicklinks)

## global (definitions)
Varias funciones globales importantes.

### ⚙️ Funciones
* `mas_getAbsenceLength` - obtiene la diferencia de tiempo entre el inicio de la sesión actual y el final de la última sesión. Siempre devuelve un `datetime.timedelta`
* `mas_getCurrSeshStart` - obtiene el inicio de la sesión actual. Siempre devuelve un `datetime.datetime`
* `mas_getFirstSesh` - obtiene la fecha y hora de la primera sesión. Siempre devuelve un `datetime.datetime`
* `mas_getLastSeshEnd` - obtiene el final de la última sesión. Siempre devuelve un `datetime.datetime`
* `mas_getSessionLength` - obtiene la duración de la sesión actual. Siempre devuelve un `datetime.timedelta`
* `mas_isFirstSeshPast` - comprueba si la primera sesión ha pasado de una fecha dada
* `mas_TTDetected` - comprueba si se detectó viaje en el tiempo (time travel)

# -950
[volver arriba ⬆️](#quicklinks)

## `mas_ev_data_ver` (event-handler)
Declara objetos de verificación currificados (curried).

### 📥 Importaciones
* `store`

# -900
[volver arriba ⬆️](#quicklinks)

## `mas_affection` (script-affection)
Constantes de afecto y funciones principales.

### 🏷️ Constantes
* `BROKEN` - broken aff state
* `DISTRESSED` - distressed aff state
* `UPSET` - upset aff state
* `NORMAL` - normal aff state
* `HAPPY` - happy aff state
* `AFFECTIONATE` - aff aff state
* `ENAMORED` - enamored aff state
* `LOVE` - love aff state
* `_aff_order` - estados de afecto en el "orden natural" de afecto, de menor a mayor
* `_aff_level_map` - mapa de estados de afecto, utilizado en validaciones.
* `_aff_cascade_map` - estados de afecto en un mapa que dirige un estado de afecto al siguiente estado más cercano a NORMAL
* `_affg_order` - estados de grupos de afecto en el "orden natural" de afecto, de menor a mayor
* `_affg_cascade_map` - estados de grupos de afecto en un mapa que dirige un grupo de afecto al siguiente estado de grupo más cercano a G_NORMAL

## global (script-holidays)
Elimina `christmas.rpy` y `rpyc`.

## global (zz_backup)
Ejecuta el sistema de copias de seguridad de `persistent`. Todo el código aquí no está destinado a su uso en tiempo de ejecución.

### 📥 Importaciones
* os
* mas_utils

## `mas_ics` (`zz_dockingstation`)
Inicializa las sumas de comprobación de imágenes y los mapas de archivos para decodificar imágenes en tiempo de ejecución.

### 📥 Importaciones
* `os`

# -897
[volver arriba ⬆️](#quicklinks)

## global (`zz_dm`)
Migración de datos que ocurre después de la copia de seguridad. Las versiones de datos deben ser establecidas. 

# -895
[volver arriba ⬆️](#quicklinks)

## `mas_ev_data_ver` (event-handler)
Verifica los datos de eventos de persistent.

# -894
[volver arriba ⬆️](#quicklinks)

## `global` (`updater`)
Limpia archivos de actualización corruptos/incorrectos.

# -890
[volver arriba ⬆️](#quicklinks)

## `mas_globals` (`script-ch30`)
Se detecta viaje en el tiempo (Time travel).

### 📥 Importaciones
* `datetime`
* `store`

### 💾 Variables
* `tt_detected` - Verdadero si se detectó viaje en el tiempo. Esto se limita a verificar si retrocedimos en el tiempo.

# -880
[volver arriba ⬆️](#quicklinks)

## `global` (`event-handler`)
Configura el núcleo del framework `MASDelayedAction`.

### 💾 Variables
* `persistent._mas_delayed_action_list` - lista estática de IDs de `MASDelayedAction`. Inicializada si es None
* `mas_delayed_action_map` - mapa en tiempo de ejecución de `MASDelayedActions`

### 🧩 Clases
* `MASDelayedAction` - clase utilizada para el framework de DelayedAction

### ⚙️ Funciones
* `mas_removeDelayedAction` - funciones utilizadas para eliminar/desencolar DelayedActions
* `mas_runDelayedAction` - intenta ejecutar las DelayedActions
* `mas_addDelayedAction` - funciones utilizadas para añadir/encolar DelayedActions

## `mas_delact` (`event-handler`)
Declara una función especial para añadir IDs de `MASDelayedAction` de forma temprana en el flujo.

### 📥 Importaciones
* `store`

### ⚙️ Funciones
* `_MDA_safeadd` - función especial para añadir de forma temprana `MASDelayedAction`. Los usuarios normales deberían usar las funciones aprobadas para añadir/eliminar en su lugar.
* `_MDA_saferm` - función especial para eliminar de forma temprana `MASDelayedAction`. Los usuarios normales deberían usar las funciones aprobadas para añadir/eliminar en su lugar.

# -876
[volver arriba ⬆️](#quicklinks)

En general, todas las funciones constructoras de `MASDelayedAction` se crean aquí.

## `mas_delact` (`script-greetings`)
Contiene las funciones constructoras de `MASDelayedAction` para saludos.

## `mas_delact` (script-holidays)
Contiene las funciones constructoras de `MASDelayedAction` para eventos festivos.

## `mas_delact` (`script-islands-event`)
Contiene las funciones constructoras de `MASDelayedAction` para el evento de las islas.

## `mas_delact` (`script-story-events`)
Contiene las funciones constructoras de `MASDelayedAction` para los eventos de cumpleaños. También contiene los ejecutables de acción para esas `MASDelayedActions`.

# -875
[volver arriba ⬆️](#quicklinks)

## `mas_delact` (`event-handler`)
Contiene un mapa que asocia las funciones de creación de `MASDelayedAction` con sus respectivos IDs.
Debido a esto, todas las funciones de creación de `MASDelayedAction` deben ser creadas antes de este nivel de init.

### 📥 Importaciones
* `datetime`

# -860
[volver arriba ⬆️](#quicklinks)

## `mas_history` (`zz_history`)
Declara las funciones y constantes principales del guardado de historial, así como algunos persistents.

### 📥 Importaciones
* `store`
* `datetime`

### 🏷️ Constantes
* `L_FOUND` - datos encontrados en los archivos
* `L_NO_YEAR` - no se encontró el año en los archivos
* `L_NO_KEY` - no se encontró la clave en los archivos

### ⚙️ Funciones
* `addMHS` - añade un objeto `MASHistorySaver` a la base de datos.
* `getMHS` - retrieves a `MASHistorySaver` object based on ID

# -850
[volver arriba ⬆️](#quicklinks)

## `global` (`zz_history`)
Declara las funciones públicas del guardado de historial y la clase principal.

### 🧩 Clases
* `MASHistorySaver` - objeto de guardado de historial que automatiza la migración de datos así como otras cosas

### ⚙️ Funciones
* `mas_HistLookup` - busca datos en los archivos
* `mas_HistLookup_k` - versión centrada en claves de `mas_HistLookup`
* `mas_HistLookup_ot` - busca datos en los archivos, a lo largo de múltiples años
* `mas_HistLookup_otl` - busca datos en los archivos, dada una lista de años
* `mas_HistLookup_otl_k` - versión centrada en claves de `mas_HistLookup_otl`
* `mas_HistVerify` - comprueba si algunos datos coinciden con lo que se almacenó en los archivos en algún momento (comprueba múltiples años)
* `mas_HistVerify_k` - versión centrada en claves de `mas_HistVerify`

# -816
[volver arriba ⬆️](#quicklinks)

Los callbacks de `MASDelayedAction` se pueden definir aquí, pero es mejor definirlos más cerca de donde se necesitan.

# -815
[volver arriba ⬆️](#quicklinks)

## `mas_history` (script-holidays)
Donde se definen los puntos de programación para los objetos `MASHistorySaver` de días festivos.

## `mas_history` (`zz_history`)
Donde se pueden definir los puntos de programación para los objetos `MASHistorySaver`.

### 📥 Importaciones
* `_MDA_safeadd, _MDA_saferm` from `mas_delact`

# -810
[volver arriba ⬆️](#quicklinks)

Most `MASHistorySaver` objects are created here.

## `global` (`script-holidays`)
Crea el objeto `MASHistorySaver` para o31, d25, nye, cumpleaños del jugador, f14.

## `global` (`zz_history`)
Crea el objeto `MASHistorySaver` para las variables del modelo del jugador y su cumpleaños.

# -800
[volver arriba ⬆️](#quicklinks)

## `mas_history` (`zz_history`)
Ejecuta el algoritmo `MASHistorySaver`.

# -750
[volver arriba ⬆️](#quicklinks)

## `mas_threading` (`zz_threading`)
Declara la clase `MASAsyncWrapper`.

### 📥 Importaciones
* `threading`

### 🧩 Clases
* `MASAsyncWrapper` - clase que realiza multihilo / funciones asíncronas de manera abstracta y limpia

# -600
[volver arriba ⬆️](#quicklinks)

## mas_delact (event-handler)

### 📥 Importaciones
* store

# -500
[volver arriba ⬆️](#quicklinks)

## global (event-handler)
Inicializa la parte de LOCK DB del framework de `Event`.

### 💾 Variables
* `mas_init_lockdb_template` - plantilla de lockdb (diseñada para modificarse al añadir propiedades)
* `persistent._mas_event_init_lockdb` - base de datos real para los datos de bloqueo. Inicializada si es None
* `persistent._mas_event_init_lockdb_template` - plantilla de lockdb almacenada (usada para comprobar si se han añadido propiedades al framework de Event)
* `Event.INIT_LOCKDB` - establece esto en la base de datos de bloqueo

## `mas_dockstat` (`zz_dockingstation`)
Inicializa constantes clave de dockstat.

### 🏷️ Constantes
* `blocksize` - tamaño de bloque en la vida real (irl) que deberíamos usar para cualquier E/S (I/O) de archivos
* `b64_blocksize` - tamaño de bloque en la vida real (irl) que deberíamos usar para E/S (I/O) de archivos con archivos codificados en base64
* `MAS_PKG_*` - monika status constants
* `MAS_SBD_*` - monika surprise party constants

# -150
[volver arriba ⬆️](#quicklinks)

## `mas_selspr` (`zz_selector`)
Las reglas de selección deben definirse aquí.

# -101
[volver arriba ⬆️](#quicklinks)

## `mas_sprites` (`sprite-chart`)
Se definen las `ACSTemplate`s aquí.

# -100
[volver arriba ⬆️](#quicklinks)

## `mas_utils` (definitions)
Inicializa funciones de utilidad, principalmente aquellas que no se necesitan de forma muy temprana.

### 📥 Importaciones
* `datetime`
* `ctypes`
* `random`
* `cStringIO.StringIO`

### ⚙️ Funciones
* `add_years` - date adjusting function
* `add_months` - date adjusting function
* `am3` - toma un objeto datetime y lo devuelve con la hora establecida en las 3 a.m.
* `log_entry` - registra entradas históricas en el registro dado
* `mdnt` - toma un objeto datetime y lo devuelve con la hora establecida en la medianoche
* `normalize_points` - normaliza una lista de puntos con desplazamientos (offsets)
* `sod` - toma un objeto datetime y lo devuelve con la hora establecida en el "inicio del día"
* `randomblob` - genera un fragmento de datos aleatorios en un búfer StringIO
* `tryparsefloat` - attempts parsing a value into a float

## global (splash)
verifica si los archivos de DDLC están en la carpeta game.

## `mas_selspr` (`zz_selector`)
configura el mapa de indicaciones (prompts)

### 📥 Importaciones
* `store`
* `mas_utils`

### ⚙️ Funciones
* `get_prompt` - obtiene el texto de solicitud (prompt) para un tema selector mediante la clave
* `in_prompt_map` - comprueba si existe un selector de solicitudes para una clave
* `set_propmt` - establece el texto de solicitud (prompt) para un tema selector mediante la clave

# -45
[volver arriba ⬆️](#quicklinks)

## global (zz_dockingstation)
Inicializa el framework DockingStation.

### 📥 Importaciones
* `os`

### 💾 Variables
* `mas_docking_station` - instancia de `MASDockingStation`, centrada en la carpeta characters

### 🧩 Clases
* `MASDockingStation` - clase diseñada para facilitar la E/S (I/O) de archivos base64 + sumas de comprobación (piensa en dar archivos y sacar a Monika)

# -21
[volver arriba ⬆️](#quicklinks)

## `mas_sprites_json` (`zz_sprites_json`)
Define constantes clave y mapas para sprites basados en JSON.

# -20
[volver arriba ⬆️](#quicklinks)

## `mas_background` (`zz_backgrounds`)
Declara funciones clave para cargar/guardar `MASBackground`. 
**NOTE:** `MASBackground` se declara tontamente más tarde en el flujo, por lo que no debes llamar a nada aquí hasta después de `-10`.

## `global` (`zz_selector`)
Declara las clases seleccionables. -> Declara las clases seleccionables.

### 🧩 Clases
* `MASSelectableAccessory` - clase seleccionable para accesorios
* `MASSelectableHair` - clase seleccionable para peinados
* `MASSelectableClothes` - clase seleccionable para ropa

## `mas_weather` (`zz_weather`)
Important weather data + weather programming points

### 📥 Importaciones
* `random`
* `datetime`
* `store`

### 🏷️ Constantes
* `WEATHER_MAP` - base de datos de objetos climáticos

### ⚙️ Funciones
* `loadMWData` - loads weather data from persistent
* `saveMWData` - guarda datos climáticos en persistent
* `unlockedWeathers` - devuelve el número de elementos climáticos desbloqueados
* `weatherProgress` - cambia el clima para climas progresivos si corresponde

# -11
[volver arriba ⬆️](#quicklinks)

## `mas_o31_event` (`script-holidays`)
Configura las variables del evento o31 y el decodificador de imágenes.

### 📥 Importaciones
* `store`
* `mas_dockstat`
* `mas_ics`

### 💾 Variables
* `o31_cg_station` - instancia de `MASDockingStation` centrada en la carpeta o31 cg
* `o31_cg_decoded` - Verdadero si decodificamos la cg, Falso en caso contrario
* `mas_return_from_tt` - Verdadero si acabamos de regresar de la despedida de Truco o Trato

### ⚙️ Funciones
* `decodeImage` - decodes a specific cg image
* `removeImages` - removes all cg images
* `isMonikaInCostume` - Verdadero si Monika está disfrazada, Falso en caso contrario
* `isTTGreeting` - Verdadero si tenemos un tipo de saludo asociado con una despedida de Truco o Trato
* `spentO31` - Verdadero si el usuario pasó Halloween (o31) con el jugador, Falso si no

## global (script-holidays)
1 function

### ⚙️ Funciones
* `mas_player_bday_curr` - establece la fecha del cumpleaños del año actual, teniendo en cuenta los años bisiestos

## `mas_player_bday_event` (script-holidays)
Image functions

### ⚙️ Funciones
* `show_player_bday_Visuals` - shows player bday visuals
* `hide_player_bday_Visuals` - hides player bday visuals

## `mas_island_event` (`script-islands-event`)
Configura la función decodificadora de imágenes del evento de las islas.

### 📥 Importaciones
* `store`
* `mas_dockstat`
* `mas_ics`

### 💾 Variables
* `islands_station` - instancia de `MASDockingStation` centrada en la carpeta islands

### ⚙️ Funciones
* `decodeImages` - decodes island images
* `removeImages` - removes island images

## `mas_dockstat` (`zz_dockingstation`)
Configura las funciones decodificadoras de imágenes.

### 📥 Importaciones
* `mas_utils`

### ⚙️ Funciones
* `decodeImages` - generic image decoder
* `removeImages` - generic image remover

## `mas_filereacts` (`zz_reactions`)
Configura el framework de reacciones a archivos.

### 📥 Importaciones
* `store`
* `mas_utils`
* `datetime`
* `random`

### 💾 Variables
* `filereact_db` - File reaction `Event` database
* `filereact_map` - mapea nombres de archivos a eventos de reacción a archivos.
* `foundreact_map` - mapa volátil que contiene nombres de archivos reaccionables a nombres de archivos en disco.
* `th_foundreact_map` - variante con hilos (threaded) de `foundreact_map`
* `connectors` - `MASQuipList` de conectores para reacciones a archivos
* `gift_connectors` - `MASQuipList` de conectores de regalos para reacciones a archivos

### ⚙️ Funciones
* `addReaction` - añade una reacción a archivos (esto es interno, hay una variante global)

# -10
[volver arriba ⬆️](#quicklinks)

All Date-related functions should be init'd here. Please move them here if not already done so.

## global (script-affection)
Declara las funciones para cargar/guardar afecto.

## `mas_apology` (script-apologies)
La base de datos de disculpas se inicializa aquí.

## global (script-ch30)
Inicialización de `mas_idle_mailbox` (el buzón de inactividad).

### 💾 Variables
* `mas_idle_mailbox` - el buzón de inactividad

## `mas_fun_facts` (`script-fun-facts`)
Base de datos de datos curiosos (fun-fact) y tipos.

## global (script-holidays)
Funciones de comprobación de fechas para días festivos.

### ⚙️ Funciones
* `mas_isO31` - determina si la fecha dada es Halloween (o31)
* `mas_isD25` - determina si la fecha dada es Navidad (d25)
* `mas_isD25Eve` - determina si la fecha dada es Nochebuena (d25 eve)
* `mas_isD25Season` - determina si la fecha dada está en la temporada navideña
* `mas_isD25Post` - determina si la fecha dada está en la temporada navideña pero después de Navidad
* `mas_isD25PreNYE` - determina si la fecha dada está en la temporada navideña pero antes de Año Nuevo
* `mas_isD25PostNYD` - determina si la fecha dada está en la temporada navideña pero después del día de Año Nuevo
* `mas_isD25Gift` - determina si la fecha dada está en el rango de días donde los regalos se consideran regalos navideños
* `mas_isD25Outfit` - determina si la fecha dada está en el rango de días donde Monika usa el traje de Santa
* `mas_isNYE` - determina si la fecha dada es Nochevieja (nye)
* `mas_isNYD` - determina si la fecha dada es el día de Año Nuevo (nyd)
* `mas_isplayer_bday` - determina si la fecha dada es el cumpleaños del jugador
* `mas_isF14` - determina si la fecha dada es San Valentín (f14)

## global (script-islands-event)
Decodes images.

### 💾 Variables
* `mas_cannot_decode_images` - Verdadero si no se pudieron decodificar las imágenes, Falso en caso contrario.

## `mas_songs` (`script-songs`)
song database defined hre

## global (updates)
Configura algunos flags utilizados por el actualizador. La mayoría son legacy para actualizar desde versiones muy antiguas.

### 💾 Variables
* `found_monik_ani` - Verdadero significa que `persistent.monika_anniversary` está configurado. Muy antiguo.
* `no_topics_list` - Verdadero significa que no tenemos la antigua lista aleatoria de temas. Ya no es relevante.

## global (`zz_backgrounds`)
Define la clase `MASBackground`.

## mas_calendar (zz_calendar)
calendar constants

### 🏷️ Constantes
* CAL_TYPE_* - calendar Event types

## mas_hotkeys (zz_hotkeys)
Variables de estado para habilitar ciertas funciones.

### 💾 Variables
* allow_dismiss - True enables dismissing, False disables

### ⚙️ Funciones
* `allowdismiss` - devuelve el estado de allow_dismiss.

## `mas_interactions` (`zz_interactions`)
Funciones clave y constantes para elementos interactivos.

## `mas_selspr` (`zz_selector`)
Declares constantes y funciones de la pantalla de selección, y la clase del buzón seleccionable.
Also generic selector dialgoue

## global (zz_transforms)
Solo una cosa: el verificador de existencia de imágenes.

### ⚙️ Funciones
* `getCharacterImage` - obtiene el Displayable de un personaje + expresión.

## `mas_windowreacts` (`zz_windowreacts`)
Variables iniciales y base de datos.

### 💾 Variables
* `can_show_notifs` - Verdadero si podemos mostrar notificaciones, Falso si no

# -9
[volver arriba ⬆️](#quicklinks)

## global (`zz_interactions`)
`MASBoopInteractable` defined here, but unused.

# -5 
[volver arriba ⬆️](#quicklinks)

## `mas_sprites` (`sprite-chart`)
Declara todas las funciones y constantes usadas para la creación de DynamicDisplayable.

### 🏷️ Constantes
**NOTA:** Hay muchas constantes aquí. Solo se incluyen las que podrían necesitar cambiarse a menudo.
* `POSES` - lista de poses sin apoyarse (non-leaning)
* `L_POSES` - lista de poses apoyándose (leaning)
* `SP_ACS` - código de sprite para ACS (extraído de los archivos JSON de sprites)
* `SP_HAIR` - código de sprite para HAIR (peinado) (extraído de los archivos JSON de sprites)
* `SP_CLOTHES` - código de sprite para CLOTHES (ropa) (extraído de los archivos JSON de sprites)
* `EXPROP_TOPIC_MAP` - asocia un exprop a una lista de temas relacionados
* `ACSTYPE_TOPIC_MAP` - asocia un tipo de accesorio a su tema selector

### 💾 Variables
* `lean_acs_blacklist` - lista de accesorios que deberían deshabilitar el apoyarse (leaning)

### ⚙️ Funciones
**NOTA:** Hay muchas funciones de generación de imágenes aquí. Solo se incluyen las funciones que podrían usarse fuera de este archivo.
* `init_acs` - inicializa un accesorio para su uso posterior. **Requerido para todos los accesorios**
* `init_hair` - inicializa un peinado para su uso posterior. **Requerido para todos los peinados**
* `init_clothes_` - inicializa la ropa para su uso posterior. **Requerido para toda la ropa**
* `tryparsehair` - comprueba si existe la cadena del peinado dado
* `tryparseclothes` - comprueba si existe la cadena de la ropa dada
* `rm_acs` - elimina un accesorio (acs) del mapa
* `lock_exprop_topics` - bloquea los temas relacionados con un exprop
* `lock_acstype_topics` - bloquea los temas relacionados con un tipo de accesorio (acs)
* `unlock_exprop_topics` - desbloquea los temas relacionados con un exprop
* `unlock_acstype_topics` - desbloquea los temas relacionados con un tipo de accesorio (acs)
* `get_sprite` - devuelve el objeto sprite dado el nombre y tipo del sprite

# -4
[volver arriba ⬆️](#quicklinks)

## global (zz_poemgame)
Inicializa algunas clases y funciones del juego de poemas (poemgame).

### 🧩 Clases
* `MASPoemWord` - versión de PoemWord que incluye a Monika.
* MASPoemWordList - encapsulates MASPoemWords into a list

### ⚙️ Funciones
* `glitchWord` - aplica glitch al texto dado con probabilidades de espacio / unicode. Es mejor usar glitchtext para texto completamente glitcheado.

# -3
[volver arriba ⬆️](#quicklinks)

## mas_piano_keys (zz_pianokeys)
Inicializa gran parte del framework del minijuego de piano y sus menús.

### 📥 Importaciones
* pygame
* os

### 🏷️ Constantes
**NOTA:** Contiene una gran cantidad de constantes. Ninguna es realmente útil fuera del piano. Solo se mencionan las más importantes.
* `NOTE_SIZE` - controla cuántas notas se tocan antes de intentar coincidir cuando no se está en SONG_MODE.

### 💾 Variables
* `log` - registro de depuración puramente para las teclas de piano. No usar a menos que esté relacionado con el piano.
* `pnml_db` - base de datos principal de PianoNoteMatchList. Usada para mostrar qué canciones se pueden tocar.
* `pnml_bk_db` - base de datos de respaldo de PianoNoteMatchList. Usada para coincidencia de canciones en modo libre.

### 🧩 Clases
* `PianoNoteMatch` - representa una frase de notas + letra en el piano.
* `PianoNoteMatchList` - representa una lista de PianoNoteMatches (es decir, una canción) en el piano.

### ⚙️ Funciones
**NOTA:** Contiene una gran cantidad de funciones necesarias para la conversión JSON. Ninguna es útil fuera del piano.

# -2
[volver arriba ⬆️](#quicklinks)

## `mas_anni` (`script-anniversary`)
Declara funciones auxiliares de construcción de aniversarios.
**NOTA:** contiene una copia de puntero a `persistent`.

### 📥 Importaciones
* `evhand`
* `mas_calendar`
* `mas_utils`
* `datetime`

### ⚙️ Funciones
* `build_anni` - construye una fecha de aniversario utilizando la fecha y hora de `first_session` y los avances dados
* `build_anni_end` - igual que `build_anni`, excepto que obtiene la fecha y hora de finalización de un aniversario
* `isAnni` - comprueba si hoy es un aniversario, utilizando el hito (milestone) dado
* `isAnniWeek` - comprueba si hoy es un aniversario de 1 semana
* `isAnniOneMonth` - comprueba si hoy es un aniversario de 1 mes
* `isAnniThreeMonth` - comprueba si hoy es un aniversario de 3 meses
* `isAnniSixMonth` - comprueba si hoy es un aniversario de 6 meses
* `isAnniAny` - comprueba si hoy es cualquier aniversario
* `anniCount` - devuelve cuántos años ha estado el jugador con Monika
* `pastOneWeek` - Verdadero si el jugador ha estado con Monika por al menos 1 semana
* `pastOneMonth` - Verdadero si el jugador ha estado con Monika por al menos 1 mes
* `pastThreeMonths` - Verdadero si el jugador ha estado con Monika por al menos 3 meses
* `pastSixMonths` - Verdadero si el jugador ha estado con Monika por al menos 6 meses

## mas_topics (script-topics)
Inicializa constantes relacionadas con temas y funciones auxiliares.

### 🏷️ Constantes
* `S_MOST_SEEN` - porcentaje de temas vistos. Usado en los cálculos para dividir los temas en los grupos de vistos. Piensa en esto como un porcentaje de la colección.
* `S_TOP_SEEN` - porcentaje de temas vistos considerados como los más vistos. Usado en los cálculos para dividir los temas en grupos de vistos. Piensa en esto como un percentil superior.
* `S_TOP_LIMIT` - si el porcentaje de temas que caen bajo el percentil S_TOP_SEEN es mayor que esta cantidad, entonces usamos el porcentaje S_MOST_SEEN al dividir los temas en grupos de vistos.
* `UNSEEN` - probabilidad entre 100 de seleccionar un tema no visto.
* `SEEN` - probabilidad entre 100 de seleccionar un tema ya visto.
* `MOST_SEEN` - probabilidad entre 100 de seleccionar un tema que se considera sobre-visto.

## global (sprite-chart)
Inicializa el objeto de personaje MASMonika para el framework de peinado/ropa/accesorios.

### 📥 Importaciones
* `math`
* `namedtuple` (UNUSED)

### 🧩 Clases
* `MASMonika` - representa la ropa, peinado y accesorios de Monika
* `MASPoseMap` - clase auxiliar para mapear poses a imágenes.
* `MASSpriteBase` - clase base para todos los conjuntos de sprites representados por objetos
* `MASSpriteFallbackBase` - clase base para todos los conjuntos de sprites representados por objetos que pueden usar `MASPoseMap` como sistema de respaldo (fallback)
* `MASAccessory` - representación en clase de un accesorio
* `MASHair` - representación en clase de un peinado
* `MASClothes` - representación en clase de la ropa

### ⚙️ Funciones
* `mas_drawmonika` - función de dibujo utilizada para DynamicDisplayables

## `mas_sprites` (sprite-chart)
Puntos de programación para sprites.

### 📥 Importaciones
* `store`

## `mas_background` (`zz_backgrounds`)
Los puntos de programación para `MASBackground`s deben definirse aquí.

## mas_poemgame_fun (zz_poemgame)
Poemgame-related functions initalized here
Todo aquí es adecuado solo para el juego de poemas (poemgame), por lo que no se mencionará aquí.

## `mas_sprites` (`zz_spriteobjects`)
general-use progpoints

# -1
[volver arriba ⬆️](#quicklinks)

## `_mas_root` (definitions)
Contiene funciones muy potentes. No apto para cardíacos.

### 📥 Importaciones
* `store`
* `datetime`

### ⚙️ Funciones
* `glitchtext` - copia de la función glitchtext existente. Esto fue antes de que supiera de `store`
* `mangleFile` - mangles a file by messing with its bytes
* `resetPlayerData` - resets `persistent` data. pretty dangerous
* `initialSessionData` - restablece los datos de la sesión por defecto

## global (definitions)
basically 4 billion startup-related stuff. Mostly small things that dont go anywhere else.
También es donde se configuran algunas distribuciones de teclado base (no personalizadas).

### 📥 Importaciones
* `datetime`
* `os`

### ⚙️ Funciones
* `get_procs` - recupera la lista de procesos en ejecución si está en Windows
* `is_running` - comprueba si un proceso en la lista dada de nombres de procesos se está ejecutando actualmente
* `is_file_present` - comprueba si un archivo está presente
* `mas_cvToDHM` - convierte minutos en un formato visualizable de horas / minutos
* `mas_cvToHM` - convierte minutos en horas / minutos
* `mas_genDateRange` - genera una lista de fechas dentro de un rango dado (exclusivo)
* `mas_isSTtoAny` - comprueba si un objeto de hora está dentro de una cantidad de suntime y una cantidad de hora / minuto
* `mas_isSRtoAny` - comprueba si un objeto de hora está dentro del amanecer y una cantidad de hora / minuto
* `mas_isSStoAny` - comprueba si un objeto de hora está dentro del atardecer y una cantidad de hora / minuto
* `mas_isAnytoST` - comprueba si un objeto de hora está dentro de una cantidad de hora / minuto y una cantidad de suntime
* `mas_isAnytoSR` - comprueba si un objeto de hora está dentro de una cantidad de hora / minuto y el amanecer
* `mas_isAnytoSS` - comprueba si un objeto de hora está dentro de una cantidad de hora / minuto y el atardecer
* `mas_isMNtoSR` - comprueba si un objeto de hora está dentro de la medianoche al amanecer
* `mas_isSRtoN` - comprueba si un objeto de hora está dentro del amanecer al mediodía
* `mas_isNtoSS` - comprueba si un objeto de hora está dentro del mediodía al atardecer
* `mas_isSStoMN` - comprueba si un objeto de hora está dentro del atardecer a la medianoche
* `mas_isSunny` - comprueba si un objeto de hora está dentro del amanecer al atardecer
* `mas_isNight` - comprueba si un objeto de hora no está dentro del amanecer al atardecer
* `get_pos` - obtiene la posición de la música que se está reproduciendo actualmente
* `delete_all_saves` - elimina todas las partidas guardadas (básicamente inútil)
* `delete_character` - elimina un archivo de personaje (básicamente inútil)
* `pause` - parece ser una variante de pausa. Uso no confirmado
* `enumerate_steam` - devuelve IDs de Steam instalados desde una instalación de Steam. No probado, no usado, probablemente con errores

## evhand (`event-handler`)
Constantes del menú de eventos y funciones clave. También contiene algunas bases de datos de `Event`.

### 📥 Importaciones
* `store`
* `namedtuple`
* `datetime`

### 🏷️ Constantes
* `LAST_SEEN_DELTA` - diferencia de tiempo (time delta) utilizada para determinar si un tema se ha visto recientemente
* `RESTART_BLKLST` - lista de temas que **NO** deberían añadirse a la pila de eventos al reiniciar si fueron interrumpidos.
* `IDLE_WHITELIST` - lista de etiquetas que están permitidas en el modo inactivo (idle)

### 💾 Variables
* `event_database` - base de datos de `Event` para los temas principales (aleatorios + pool)
* `farewell_database` - base de datos de `Event` para las despedidas
* `greeting_database` - base de datos de `Event` para los saludos

### ⚙️ Funciones
* `addIfNew` - añade elementos a una lista si aún no están en ella
* `addYearsetBlacklist` - añade una etiqueta de evento a la lista negra del conjunto de años
* `isYearsetBlacklisted` - comprueba si una etiqueta de evento está en la lista negra del conjunto de años
* `tuplizeEventLabelList` - toma una lista de claves y una base de datos de `Event` y devuelve una lista de (prompt, etiqueta) adecuada para mostrar en un menú
* versiones internalizadas de `isFuture`/`isPresent`/`isPast` (funciones de comparación de fechas de `Event`)
* versiones internalizadas de `hideEvent*`/`lockEvent*`/`unlockEvent*` (funciones fáciles para ocultar / bloquear / desbloquear `Event`s)

## global (event-rules)
Inicializa clases estáticas utilizadas para crear tuplas de reglas para `Event`s.

### 📥 Importaciones
* `datetime`
* `mas_utils`

### 🏷️ Constantes
* `EV_RULE_...` - identificadores de tipo de regla para los diccionarios de reglas en los objetos `Event`
* `EV_NUM_...` - constantes de regla de repetición numérica + lista de ellas

### 🧩 Clases
* `MASNumericalRepeatRule` - crea / modifica / comprueba reglas de repetición numérica. Es decir, repetir cada x días/semanas/meses/año
* `MASSelectiveRepeatRule` - crea / modifica / comprueba reglas de repetición selectivas. Es decir, repetir cuando el día de hoy coincida con los criterios de fecha/hora
* `MASGreetingRule` - crea / modifica / comprueba reglas de saludo. Estas sirven para decidir la probabilidad aleatoria de un saludo y/o si se deben omitir los elementos visuales
* `MASFarewellRule` - crea / modifica / comprueba reglas de despedida. Estas sirven para decidir la probabilidad aleatoria de una despedida
* `MASAffectionRule` - crea / modifica / comprueba reglas de afecto. Estas se utilizan para determinar si se deben mostrar las despedidas **NO DESBLOQUEADO**
* `MASPriorityRule` - otorga valores de prioridad a los eventos (`Event`s). El uso puede variar.
* `MASUndoActionRule` - permite que los eventos deshagan los cambios en su propiedad `action` cuando están fuera de un rango de fechas
* `MASStripDatesRule` - limpia las propiedades `start_date` y `end_date` de los eventos cuando están fuera de un rango de fechas

## mas_pong (pong)
Contiene algunas constantes de etiquetas para pong. Nada aquí es útil fuera del juego de pong.

## global (screens)
Variables de diseño para el mensaje de confirmación de salida, pantallas y estilos de pantalla.
**NOTA:** Las pantallas y estilos aquí se realizan a través de reglas de init_offset.

### 💾 Variables
* `layout.QUIT_YES` - mensaje que se muestra cuando el usuario responde sí al cuadro de confirmación de salida.
* `layout.QUIT_NO` - mensaje que se muestra cuando el usuario responde no al cuadro de confirmación de salida.

### styles
**NOTA:** Una gran cantidad de estilos. No se listarán aquí.

### screens
**NOTA:** Gran cantidad de pantallas aquí. Solo se mencionarán las personalizadas / importantes.
* preferences - aquí es donde añadimos ajustes personalizados
* twopane_scrollable_menu - el menú desplazable de doble panel, usado en el menú de hablar
* scrollable_menu - menú desplazable de un solo panel. No está generalizado, por lo que no debe usarse
* mas_gen_scrollable_menu - menú desplazable generalizado. Úsalo
* mas_background_timed_jump - pantalla utilizada para hacer menús temporizados
* mas_generic_restart - un menú de reinicio genérico.

### 🧩 Clases
* PauseDisplayable - visualizable personalizado que actúa como una pausa mucho mejor

## mas_affection (script-affection)
Registro de auditoría (Audit log) para el sistema de afecto.

### 📥 Importaciones
* os
* datetime
* mas_utils
* store

### ⚙️ Funciones
* `audit` - función para la auditoría de cambios de afecto

## `mas_globals` (`script-ch30`)
Pensado para inicializar variables globales. Aunque no se usa realmente.

### 💾 Variables
* `dlg_workflow` - Verdadero si estamos en medio de un diálogo, Falso en caso contrario
* `show_vignette` - Verdadero si se debe mostrar la máscara de viñeta en todas partes, Falso si no
* `show_lightning` - Verdadero si se deben mostrar relámpagos durante la inactividad, Falso si no
* `lightning_chance` - 1 probabilidad entre x de que se muestren relámpagos durante la inactividad
* `lightning_s_chance` - 1 probabilidad entre x de que se muestre el huevo de pascua del relámpago de Sayori durante la inactividad
* `show_s_light` - Verdadero si se muestra el huevo de pascua del trueno de Sayori, Falso si no
* `text_speed_enabled` - Verdadero si la velocidad del texto está habilitada, Falso si no
* `in_idle_mode` - Verdadero si está en modo inactivo (idle), Falso si no
* `late_farewell` - Verdadero si acaba de ocurrir una despedida tardía
* `last_minute_dt` - último minuto en que se comprobaron los eventos relacionados con el calendario
* `last_hour` - número de la hora en la que se ejecutó `ch30_hour` por última vez
* `last_day` - número del día en el que se ejecutó `ch30_day` por última vez
* `returned_home_this_sesh` - Verdadero si esta sesión comenzó con un regreso a casa

## mas_compliments (script-compliments)
Inicializa las constantes del menú de cumplidos, la base de datos de cumplidos y los diálogos de cumplidos.

### 💾 Variables
* `compliment_database` - base de datos de `Event` para los cumplidos.
* `thanking_quips` - líneas de texto cortas utilizadas para agradecer al jugador por los cumplidos.

## mas_farewells (script-farewells)
Configura la función de selección de despedidas.

### ⚙️ Funciones
* `selectFarewell` - selecciona la despedida a usar. Esto realiza varios procesos algorítmicos.

## `mas_greetings` (script-greetings)
Configura los tipos de saludo y la función de selección de saludos.

### 📥 Importaciones
* `store.mas_ev_data_ver` as `mas_edv`
* `store`
* `datetime`
* `random`

### 🏷️ Constantes
* `TYPE_...` - greeting type constants

### ⚙️ Funciones
* `selectGreeting` - selecciona un saludo para usar. Esto realiza varios procesos algorítmicos

## global (script-introduction)
No estoy seguro de por qué está esto aquí.

### 📥 Importaciones
* mas_affection

## global (`script-holidays`)
holiday functions

## mas_moods (script-moods)
mood constants / database / functions

### 🏷️ Constantes
* TYPE_* - mood types

### 💾 Variables
* `mood_db` - base de datos de `Event` para los estados de ánimo.

### ⚙️ Funciones
* `getMoodType` - obtiene el tipo de estado de ánimo para una etiqueta de estado de ánimo dada.

## mas_ptod (script-python)
Crea la consola para la enseñanza de Python.

### 📥 Importaciones
* mas_utils

### 🏷️ Constantes
**NOTA:** Todas las constantes aquí son puramente para la consola. No se usan fuera de este almacenamiento.

### ⚙️ Funciones
* `clr_cn` - variante corta de la función de limpiar consola.
* `ex_cn` - variante corta de la función de salir de la consola.
* `rst_cn` - variante corta de la función de reiniciar la consola.
* `w_cmd` - variante corta de la función de escribir comando.
* `x_cmd` - variante corta de la función de ejecutar comando.
* `wx_cmd` - realiza tanto la escritura como la ejecución de un comando.
* `write_command` - escribe un comando en la consola. **NO lo ejecuta**.
* `clear_console` - limpia el historial de la consola y la línea actual.
* `restart_console` - limpia el historial de la consola, la línea actual y muestra el texto de la versión.
* `exit_console` - desactiva la consola.
* `exec_command` - ejecuta el comando actualmente escrito (como presionar Enter).
* `get_last_line` - obtiene la última línea del historial de la consola.

## `mas_stories` (script-stories)
Constantes de historia y base de datos.

### 📥 Importaciones
* `store`

### 💾 Variables
* `story_database` - base de datos de `Event` para las historias

## `global` (`script-topics`)
Funciones centrales para el algoritmo de selección de temas. También inicializa la semilla de aleatoriedad (seed).

### 📥 Importaciones
* `random`
* `songs`
* `evhand`

### ⚙️ Funciones
* `remove_seen_labels` - elimina de la lista dada las etiquetas que ya se han visto
* `mas_randomSelectAndRemove` - selecciona aleatoriamente un elemento de la lista dada y lo elimina de la misma
* `mas_randomSelectAndPush` - similar a `mas_randomSelectAndRemove`, pero también añade el evento a la pila (stack)
* `mas_insertSort` - ordena por inserción un elemento en una lista
* `mas_splitSeenEvents` - divide una lista de eventos vistos en "vistos" y "más vistos"
* `mas_splitRandomEvents` - divide un diccionario de eventos en "vistos" y "no vistos"
* `mas_buildEventLists` - construye las listas de eventos no vistos / vistos / más vistos
* `mas_buildSeenEventLists` - construye las listas de eventos vistos / más vistos
* `mas_rebuildEventLists` - reconstruye las listas de eventos no vistos / vistos / más vistos

## global (updater)
Crea la pantalla personalizada del actualizador.

### 🧩 Clases
* `MASUpdaterDisplayable` - visualizable personalizado que realiza una mejor verificación de actualizaciones que la pantalla estándar.

## global (updates_topics)
one function

### ⚙️ Funciones
* `clearUpdateStructs` - elimina datos de actualización obsoletos para ahorrar espacio.

## global (`zz_backgrounds`)
La habitación espacial (spaceroom) por defecto se define como un `MASBackground` aquí.

## global (zz_calendar)
Inicializa el calendario visualizable.

### 📥 Importaciones
* json

### 🧩 Clases
* `MASCalendar` - visualizable que permite un calendario interactivo o un calendario de solo lectura.

## mas_calendar (zz_calendar)
Base de datos del calendario y funciones correspondientes.

### 📥 Importaciones
* datetime
* json
* renpy

### 💾 Variables
* `calendar_database` - diccionario complejo para almacenar eventos del calendario. Consulta el código para más detalles.

### ⚙️ Funciones
* `genFriendlyDispDate` - genera una fecha/hora amigable para mostrar a partir de un objeto datetime (aunque es un poco más complejo que eso).
* `save/loadCalendarDatabase` - guardar y cargar la base de datos.
* `addEvent*` - funciones para añadir eventos al calendario.
* `addRepeatable*` - funciones para añadir eventos repetibles al calendario.
* `removeEvent*` - funciones para eliminar eventos del calendario.
* `removeRepeatable*` - funciones para eliminar eventos repetibles del calendario.

## global (zz_graphicsmenu)
Crea el menú de configuración gráfica personalizado.

### 🧩 Clases
`MASGraphicsMenu` - visualizable personalizado para cambiar la configuración gráfica.

## `mas_hangman` (`zz_hangman`)
Inicializa algunas constantes del ahorcado (hangman).

### 📥 Importaciones
* `store`
* `copy`
* `random`

### 🏷️ Constantes
* `MONI_WORDS` - lista de palabras de Monika
* `EASY_MODE` - constante para el modo fácil del ahorcado (hangman)
* `NORM_MODE` - constante para el modo normal del ahorcado (hangman)
* `HARD_MODE` - constante para el modo difícil del ahorcado (hangman)

### 💾 Variables
* `hm_words` - diccionario de palabras seleccionables actuales por dificultad
* `all_hm_words` - diccionario de todas las palabras del ahorcado por dificultad

## hkb_button (zz_hotkey_buttons)
Variables de estado para habilitar botones.

### 💾 Variables
* talk_enabled - True enables talk button, False disables
* music_enabled - True enables music button, False disables
* play_enabled - True enables play button, False disables
* movie_buttons_enabled - True enables play button, False disables (unused)

## `mas_hotkeys` (`zz_hotkeys`)
Variables de estado para habilitar combinaciones de teclas (hotkeys).

### 💾 Variables
* `talk_enabled` - True enables talk hotkey, False disables
* `music_enabled` - True enables music hotkey, False disables
* `play_enabled` - True enables play hotkey, False disables
* `derandom_enabled` - True enables derandoming, False disables
* `bookmark_enabled` - True enables bookmarking, False disables
* `mu_stop_enabled` - True enables music volume lowering / stopping hotkeys, False disables
* `no_window_hiding` - True disables window hiding, False enables

## songs (zz_music_selector)
Configura las funciones de música y el menú de música.

### 📥 Importaciones
* os
* mutagen.mp3
* mutagen.oggopus
* mutagen.oggvorbis

### 🏷️ Constantes
**NOTA:** Todos los nombres de canciones y rutas de archivo aquí son constantes (canciones oficiales, no personalizadas).
* `PAGE_LIMIT` - número de canciones por página.

### 💾 Variables
* current_track - currently playing song
* selected_track - last selected track
* `menu_open` - Verdadero si el menú de música está abierto, Falso en caso contrario.
* `music_choices` - contiene la lista de canciones.
* music_pages - paginated music list

### ⚙️ Funciones
* `adjustVolume` - ajusta el volumen de un canal de audio.
* `getVolume` - obtiene el volumen de un canal de audio.
* `getPlayingMusicName` - obtiene el nombre de la canción que se está reproduciendo actualmente.
* `initMusicChoices` - inicializa el menú de música.
* `isInMusicList` - comprueba si una canción está en la lista del menú de música.

## `global` (`zz_selector`)
Declara el visualizable para los elementos seleccionables.

### 📥 Importaciones
* `random`

### 🧩 Clases
* `MASSelectableImageButtonDisplayable` - visualizable para un botón de imagen que está asociado con un elemento seleccionable.

### ⚙️ Funciones
* `mas_filterUnlockGroup` - desbloquea un selector para un grupo si cumple con ciertos criterios

## global (`zz_sprite_objects`)
Inicializa los objetos `MASAccessory`, `MASHair` y `MASClothes`.

## global (`zz_weather`)
Weather objects are declared here. We also load weather data.

# 0
[volver arriba ⬆️](#quicklinks)

Este se considera el nivel de init predeterminado cuando no se proporciona un número.
Additionally this init level covers:
- `default` statements
- `define` statements
- screens (unless changed by init offset)
- labels (unless changed by init offset)
- styles (unless changed by init offset)
- transforms (unless changed by init offset)

## mas_chess (chess)
Inicializa constantes de ajedrez. Ninguna es útil fuera de aquí.

## global (definitions)
Inicializa una **tonelada** de cosas. No se listarán aquí porque son demasiadas.

### ⚙️ Funciones (key ones) 
**NOTA: deberíamos mover esto fuera de aquí. init 0 debe evitarse para todas las funciones.**
* `mas_passedILY`
* `mas_ILY` - establece las variables de ILY (I Love You)
* `mas_shouldKiss` 

## config (definitions)
inits some config vars

## audio (definitions)
Todo el audio predeterminado se define aquí. La lluvia también se añade a este almacenamiento.

## mas_suntime (definitions)
Las constantes y variables relacionadas con la posición del sol se definen aquí.

## times (definitions)
Tiempos utilizados en los cálculos de experiencia por inactividad.

## xp (definitions)
Constantes para la cantidad de experiencia ganada por diversas acciones.

## global (event-handler)
inits import `Event` related functions

### 📥 Importaciones
* evhand
* datetime

### ⚙️ Funciones
* `addEvent` - añade un objeto `Event` a una base de datos de `Event`. Función principal utilizada para cada init de `Event`.
* `mas_hideEvent` - locks/derandoms/depools/deconditionals an event
* `mas_hideEventLabel` - lo mismo que lo anterior pero para una etiqueta de evento
* `mas_showEvent` - unlocks/randoms/pools an event
* `mas_showEventLabel` - lo mismo que lo anterior pero para una etiqueta de evento
* `mas_lockEvent` - locks an event
* `mas_lockEventLabel` - lo mismo que lo anterior pero para una etiqueta de evento
* `mas_unlockEvent` - unlocks an event
* `mas_unlockEventLabel` - lo mismo que lo anterior pero para una etiqueta de evento
* versiones globales de las funciones `isFuture`/`isPresent`/`isPast`
* `pushEvent` - añade un evento a la pila de eventos
* `queueEvent` - encola un evento en la pila de eventos
* `popEvent` - extrae (pop) el siguiente evento de la pila.
* `seen_event` - comprueba si un evento ha sido visto o está actualmente en la pila de eventos
* `restartEvent` - devuelve un evento interrumpido a la pila de eventos si no está en la lista negra
* `mas_isRstBlk` - comprueba si la etiqueta dada es parte de la lista negra
* `mas_cleanJustSeen*` - funciones para limpiar una lista de eventos de cosas que se han visto recientemente
* `mas_unlockPrompt` - intenta desbloquear un evento de tipo Pool
* `mas_findEVL` - obtiene el índice de una etiqueta de evento en la lista de eventos
* `mas_inEVL` - comprueba si una etiqueta de evento está en la lista de eventos
* `mas_rmEVL` - elimina una etiqueta de evento de la lista de eventos
* `mas_rmallEVL` - elimina todas las ocurrencias de una etiqueta de evento de la lista de eventos

## global (import_ddlc)
1 function lol

### ⚙️ Funciones
* dumpPersistentToFile - vuelca el persistente a un archivo

## config (options)
key configuration vars

## gui (options)
key gui vars

## build (options)
build settings

## preferences (options)
key preferences

## global (pong)
pong's displayable as well as other pong-stuff

### 📥 Importaciones
* random
* math

### 🧩 Clases
* `PongDisplayable` - visualizable que ejecuta el minijuego de pong.

## global (progression)
Funciones clave para el sistema de experiencia (XP).

### ⚙️ Funciones
* grant_xp - give some experience
* `get_level` - devuelve el nivel actual del usuario.

## global (screens)
Un par de funciones.

### ⚙️ Funciones
* `RigMouse` - también conocido como el glitch del movimiento del mouse.
* FinishEnterName 
* FileActionMod - shows that save dialogue thing

## mas_layout (screens)
Inicializa constantes para ajustes de diseño, y también algunas funciones auxiliares para ellas.

### 📥 Importaciones
* store
* mas_affection

### 🏷️ Constantes
**NOTA:** Esto crea una gran cantidad de constantes, solo se mencionarán las importantes aquí.
* `QUIT_MAP` - mapeo de los niveles de afecto a lo que deberían ser sus mensajes de salida.

## global (script-affection)
Variables de estado de afecto, el visualizable de la despedida final y el código de texto sorpresa.

### 💾 Variables
* `mas_curr_affection` - current affection state
* `mas_curr_affection_group` - current affection state group

### 🧩 Clases
* `MASFinalNoteDisplayable` - visualizable para el poema de despedida final.

## global (script-apology)
just apology related functions

### ⚙️ Funciones
* `mas_checkApologies` - comprueba las disculpas y elimina las antiguas

## global (script-ch30)
Una variedad muy amplia de elementos. Algo así como una segunda parte de definitions.
También recupera el usuario del sistema, comprueba las variables del nombre del jugador, verifica el soporte de batería y registra el canal de audio de fondo.
Solo se mencionarán algunos elementos aquí.

### 📥 Importaciones
* subprocess
* os
* eliza
* datetime
* battery
* re
* songs
* `hkb_button`
* `mas_globals`

### 💾 Variables
* `morning_flag` - Verdadero si es de mañana actualmente, Falso si no. Esto actúa más como una variable de estado previo.

### ⚙️ Funciones
* `show_dialogue_box` - salta al menú de hablar
* `pick_game` - salta al menú de jugar
* `mas_enable_quitbox` - enables monika's quit dialogue warning
* `mas_disable_quitbox` - disables monika's quit dialogue warning
* `mas_enable_quit` - enables quitting without monika knowing
* `mas_disable_quit` - disables quitting without monika knowing
* `mas_drawSpaceroomMasks` - dibuja las máscaras de ventana apropiadas
* `show_calendar` - muestra el calendario. Esta es la función de retorno (callback) al hacer clic en el botón del calendario
* `slow_dismiss` - función de retorno (callback) para cuando Monika habla
* `mas_isMorning` - comprueba si es de mañana actualmente
* `mas_shouldRain` - comprueba si debería llover basado en el afecto actual
* `mas_forceRain` - fuerza el arte y sonidos de lluvia, y bloquea los temas de lluvia
* `mas_lockHair` - locks hair topics
* `mas_resetIdleMode` - resets idle mode vars
* `mas_enableTextSpeed` - enables text speed
* `mas_disableTextSpeed` - disables text speed
* `mas_resetTextSpeed` - enables or disables text speed depending on environment vars
* `mas_isTextSpeedEnabled` - devuelve Verdadero si la velocidad del texto está habilitada, Falso si no
* `mas_isGameUnlocked` - comprueba si el juego dado está desbloqueado
* `mas_unlockGame` - desbloquea el juego dado
* `mas_shouldChangeTime` - comprueba si deberíamos cambiar a día o noche
* `mas_check_player_derand` - comprueba las preferencias guardadas de charlar y des-aleatoriza esos temas

## gmr (script-greetings)
Elementos relacionados con la opción de escuchar en el saludo de abrir la puerta.

### 💾 Variables
* `eardoor` - lista de opciones de escuchar no vistas (o todas).
* `eardoor_all` - lista de todas las opciones de escuchar

## opendoor (script-greetings)
Elementos relacionados con el saludo de abrir la puerta.

### 🏷️ Constantes
* `MAX_DOOR` - no recuerdo para qué sirve esto
* `chance` - 1 probabilidad entre x de que aparezca este saludo

## global (`script-topics`)
Funciones de marcadores y des-aleatorización.

### ⚙️ Funciones
* `mas_derandom_topic` - derandoms a topic
* `mas_bookmark_topic` - bookmarks a topic
* `mas_hasBookmarks` - comprueba si tenemos temas marcados como favoritos

## global (shake)
We dont use this

## global (splash)
Splash messages are defined here

## global (sprite-chart)
Todas las imágenes de Monika se definen aquí.

## `mas_coffee` (sprite-chart)
Coffee-related vars are defined here

## `mas_updater` (updater)
Inicializa una tonelada de cosas relacionadas con el actualizador.

### 🏷️ Constantes
* regular - update link
* unstable - unstable link
* `timeout` - tiempo de espera para comprobar actualizaciones.

### 💾 Variables
* `force` - establecido en Verdadero para forzar una comprobación de actualizaciones.

### ⚙️ Funciones
* `checkUpdate` - comprueba si hay actualizaciones utilizando el actualizador nativo de Ren'Py.

## global (updates)
Funciones relacionadas con las migraciones de scripts de actualización.

### ⚙️ Funciones
* `removeTopicID` - marca un tema como no visto si ya ha sido visto.
* `mas_eraseTopic` - elimina un evento de su base de datos persistente y de la base de datos de bloqueo
* `mas_transferTopic` - transfiere los datos y los datos de la base de datos de bloqueo de un evento a otro
* `mas_transferTopicSeen` - transfiere los datos de visto de un evento a otro
* adjustTopicIDs - removes / transfers an Event's seen status
* `updateTopicIDs` - actualiza un diccionario del estado visto de los eventos (`Event`).
* `updateGameFrom` - ejecuta los scripts de actualización en el orden adecuado.

## updates (updates_topics)
Sistema de mapeo para las migraciones de los scripts de actualización.

### 💾 Variables
* `version_updates` - diccionario que asocia una versión con su siguiente versión de actualización
* `topics` - diccionario que asocia una versión con los ajustes de temas que requiere

## global (zz_calendar)
Declara algunas funciones en tiempo de ejecución, añade eventos repetibles al calendario.

### 📥 Importaciones
* mas_calendar

### ⚙️ Funciones
* `mas_calDropOverlayShield` - habilita la entrada para la superposición del calendario
* `mas_calHideOverlay` - oculta la superposición del calendario
* `mas_calIsVisible_ovl` - comprueba si la superposición del calendario es visible
* `mas_calRaiseOverlayShield` - deshabilita la entrada para la superposición del calendario
* `mas_calShowOverlay` - muestra la superposición del calendario, si no se está mostrando ya

## `mas_dockstat` (`zz_dockingstation`)
not core, but still important functions

### 📥 Importaciones
* `store`
* `cPickle`

### ⚙️ Funciones
* `setMoniSize` - realiza algunos cálculos para determinar el tamaño de archivo de Monika adecuado

## global (`zz_hotkeys`)
Básicamente todas las funciones relacionadas con las teclas de acceso rápido (hotkeys) están aquí. Solo se listan las públicas.

### ⚙️ Funciones
* `mas_HKRaiseShield` - deshabilita las teclas rápidas de hablar/música/jugar (t/m/p)
* `mas_HKDropShield` - habilita las teclas rápidas de hablar/música/jugar (t/m/p)
* `mas_HKIsEnabled` - comprueba si las teclas rápidas de hablar/música/jugar (t/m/p) están habilitadas
* `mas_HKCanQuietMusic` - comprueba si podemos bajar o detener la música
* `enable_esc` - habilita el menú de juego / tecla Escape (a través de `quick_menu`)
* `disable_esc` - deshabilita el menú de juego / tecla Escape (a través de `quick_menu`)
* `set_keymaps` - inicializa el mapa de teclado

## global (`zz_hotkey_buttons`)
Inicializa las funciones de los botones de teclas rápidas en tiempo de ejecución, además de mostrar los botones.

### ⚙️ Funciones
* `HKBHideButtons` - oculta los botones
* `HKBShowButtons` - muestra los botones
* `mas_HKBRaiseShield` - deshabilita los botones
* `mas_HKBDropShield` - habilita los botones
* `mas_HKBIsEnabled` - comprueba si los botones están habilitados
* `mas_HKBIsVisible` - comprueba si los botones son visibles
* `MovieOverlayHideButtons` - hides movie buttons
* `MovieOverlayShowButtons` - shows movie buttons

## global (`zz_music_selector`)
declars music-related functions

### 📥 Importaciones
* songs

### ⚙️ Funciones
* `dec_musicvol` - decreases music channel volume
* `inc_musicvol` - increases music channel volume
* `mute_music` - mutes music channel
* `play_song` - reproduce una canción en el canal de música
* `mas_startup_song` - comienza a reproducir `persistent.current_track`
* `select_music` - ejecuta el menú de selección de música

## `mas_poems` (`zz_poems`)
Define la base de datos de poemas.

## global (`zz_shields`)
Define las funciones de protección (shield).

### ⚙️ Funciones
* `mas_DropShield_core` - enables core interactions
* `mas_RaiseShield_core` - disables core interactions
* `mas_DropShield_dlg` - enables dialogue-breaking interactions
* `mas_RaiseShield_dlg` - disables dialogue-breaking interactions
* `mas_DropShield_mumu` - enables music-menu-breaking interactions
* `mas_RaiseShield_mumu` - disables music-menu-breaking interactions
* `mas_DropShield_idle` - enables idle-breaking interactions
* `mas_RaiseShield_idle` - disables idle-breaking interactions
* `mas_MUMUDropShield` - habilita el menú de música
* `mas_MUMURaiseShield` - deshabilita el menú de música
* `mas_dlgToIdleShield` - realiza la transición entre el modo de diálogo y el modo inactivo (idle)
* `mas_coreToIdleShield` - realiza la transición entre el modo principal y el modo inactivo (idle)
* `mas_mumuToIdleShield` - realiza la transición entre el menú de música y el modo inactivo (idle)

## global (`zz_reactions`)
Versiones públicas de algunas funciones de reacción clave.

### ⚙️ Funciones
* `addReaction` - adds file reactions
* `mas_checkReactions` - comprueba las reacciones a archivos
* `mas_getSpriteObjInfo` - obtiene información de los sprites desde la lista de reacciones a sprites
* `mas_finishSpriteObjInfo` - acciones de limpieza para las reacciones a sprites

## `global` (`zz_weather`)
Funciones para calcular las probabilidades de cambio de clima.

### ⚙️ Funciones
* `shouldRainToday` - comprueba si debería llover hoy

## `global` (`zz_windowreacts`)
Comprueba la reactividad de la ventana de juego.

### 📥 Importaciones
* `os`
* `sys` - windows only
* `win32gui` - windows only
* `win32api` - windows only
* `balloontip` - nix only

### 💾 Variables
* `win_notif_quips` - frases de notificación para Windows
* `other_notif_quips` - frases de notificación para Linux/macOS

### ⚙️ Funciones
* `mas_canCheckActiveWindow` - comprueba si podemos verificar la ventana activa
* `mas_getActiveWindow` - obtiene el nombre de la ventana activa
* `mas_isFocused` - comprueba si MAS está enfocado actualmente
* `mas_isInActiveWindow` - comprueba si hay palabras clave en el nombre de la ventana activa
* `mas_clearNotifs` - clears notifications that we generated
* `mas_checkforWindowReacts` - comprueba si debería ocurrir una reacción a la ventana y la encola
* `mas_resetWindowReacts` - desbloquea las reacciones de ventana en la base de datos correspondiente
* `mas_updateFilterDict` - actualiza el diccionario de filtros
* `mas_addBlacklistReact` 
* `mas_removeBlacklistReact`
* `mas_notifsEnabledforGroup` - comprueba si las notificaciones están habilitadas para un grupo
* `mas_unlockFailedWRS` - desbloquea una reacción de ventana si no se pudo mostrar
* `mas_tryShowNotificationOSX` - intenta mostrar una notificación en macOS
* `mas_tryShowNotificationLinux` - intenta mostrar una notificación en Linux

# 1
[volver arriba ⬆️](#quicklinks)

## mas_chess (chess)
Una gran cantidad de constantes de ajedrez, variables de diálogo de ajedrez y funciones de comprobación de ajedrez.
También inicializa el mapa de acciones de diálogo y las listas de frases de ajedrez.

### 📥 Importaciones
* `os`
* `chess.png`

### 💾 Variables
* `quit_game` - enables quitting a chess match

### ⚙️ Funciones
* `isInProgressGame` - comprueba si una partida pgn es válida y está en progreso

## global (defintions)
Configura correctamente `persistent.steam`.

## mas_randchat (definitions)
Configura las funciones y constantes de la charla aleatoria.

### ⚙️ Funciones
* `adjustRandFreq` - adjusts random chatter frequency given a slider value
* `getRandChatDisp` - converts random chatter frequency into a display string

## evhand (event-handler)
Funciones de acción centrales para el uso de `Event`. Todo este contenido debería ser de uso interno únicamente.

# 2
[volver arriba ⬆️](#quicklinks)

## global (definitions)
Crea funciones relacionadas con el café, y también varias otras funciones.

### ⚙️ Funciones
* `mas_brewCoffee` - starts brewing coffee
* `mas_drinkCoffee` - starts drinking coffee
* `mas_isCoffeeTime` - comprueba si es la hora del café
* `mas_resetCoffee` - resets coffee vars
* `mas_canShowRisque` - comprueba si podemos mostrar contenido picante (risque)
* `mas_getPlayerAge` - obtiene la edad del jugador
* `mas_getRPYFiles` - obtiene la lista de archivos rpy en el directorio del juego
* `mas_hasRPYFiles` - comprueba si hay archivos rpy en el directorio del juego
* `mas_is18Over` - comprueba si el jugador es mayor de 18 años
* `mas_isFirstSeshDay` - comprueba si la fecha dada es la de la primera sesión
* `mas_pastOneDay` - comprueba si ha pasado un día desde un objeto `datetime.date` o `datetime.datetime` dado
* `mas_timePastSince` - comprueba si ha pasado una cantidad de tiempo determinada desde un objeto `datetime.date` o `datetime.datetime` dado

## global (script-affection)
Crea el poema de despedida final.

# 4
[volver arriba ⬆️](#quicklinks)

## global (definitions)
Hace que el almacenamiento `mas_randchat` esté disponible de forma global.

## `global` (`event-handler`)
Mapea las bases de datos de eventos a códigos y limpia la lista negra del conjunto de años.

### ⚙️ Funciones
* `mas_lastSeenInYear` - comprueba si una etiqueta de evento se vio por última vez en un año determinado
* `mas_lastSeenLastYear` - comprueba si una etiqueta de evento se vio por última vez el año pasado

## `mas_gtod` (`script-grammar`)
grammar tip helper functions

### 📥 Importaciones
* `datetime`
* `evhand`

### ⚙️ Funciones
* `has_day_past_tip` - comprueba si se ha visto un consejo y ha pasado un día

## global (script-holidays)
Poems are defined here

## `global` (`script-islands-event`)
adjust islands flag if needed

## `mas_ptod` (`script-python`)
Declara funciones auxiliares para los consejos de Python.

### 📥 Importaciones
* `datetime`
* `evhand`

### ⚙️ Funciones
* `has_day_past_tip` - comprueba si se ha visto un consejo y ha pasado un día
* `has_day_past_tips` - versión con múltiples argumentos de la función anterior

## global (updates)
Ejecuta código de actualización de temas antes del script. Realmente no se utiliza.

## `mas_calendar` (`zz_calendar`)
Funciones de calendario y configuración de la estación del año.

### ⚙️ Funciones
* `addSeasonEvents` - añade las estaciones del año al calendario

# 5
[volver arriba ⬆️](#quicklinks)

Cada tema se crea a este nivel de init. Evita usar este nivel de init para cualquier otra cosa.
También usamos este init para generar las notas de la copia de seguridad.

# 6
[volver arriba ⬆️](#quicklinks)

## `global` (`event-handler`)
Crea todas las bases de datos de eventos, así como funciones clave.

### ⚙️ Funciones
* `mas_getEV` - obtiene un objeto de evento (`Event`) mediante su etiqueta
* `mas_getEVCL` - de uso exclusivo para el calendario.
* `mas_hideEVL` - oculta un evento utilizando un código para determinar la base de datos
* `mas_lockEVL` - bloquea un evento utilizando un código para determinar la base de datos
* `mas_showEVL` - muestra un evento utilizando un código para determinar la base de datos
* `mas_stripEVL` - elimina la condición y acción de un evento, y lo quita de la lista de eventos
* `mas_unlockEVL` - desbloquea un evento utilizando un código para determinar la base de datos

# 9
[volver arriba ⬆️](#quicklinks)

## global (updates_topics)
Ejecuta la etiqueta que inicializa el almacenamiento `updates` con los datos de mapeo de actualización.

# 10
[volver arriba ⬆️](#quicklinks)

## mas_anni (script-anniversary)
Configura la base de datos de aniversarios, así como funciones clave para el ajuste de aniversarios.

### 🏷️ Constantes
* `ANNI_LIST` - lista de aniversarios en orden de aparición potencial

### 💾 Variables
* `anni_db` - base de datos de `Event` para los aniversarios

### ⚙️ Funciones
* `_month_adjuster` - ajusta los meses para una nueva fecha de inicio
* `_day_adjuster` - ajusta los días para una nueva fecha de inicio
* `add_cal_annis` - añade aniversarios al calendario
* `clean_cal_annis` - limpia aniversarios del calendario
* `reset_annis` - resets all anniversaries using a new start date
* `unlock_past_annis` - desbloquea todos los aniversarios que ya pasaron de la fecha actual

## global (script-greetings)
Esto es solo para la opción de escuchar de los saludos. Elimina las etiquetas vistas y realiza reinicios si es necesario.

## global (updater)
Declara la función de comprobación de actualizaciones en segundo plano.

### ⚙️ Funciones
* `mas_backgroundUpdateCheck` - inicia el hilo de comprobación de actualizaciones en segundo plano

## global (updates)
Ejecuta los scripts de migración de actualización de versión.

## global (`zz_hangman`)
Inicializa las listas de palabras para el ahorcado (hangman).

## songs (zz_music_selector)
Establece `music_volume` al volumen actual del canal de música.

## global (zz_music_selector)
Configura correctamente el directorio de música personalizada, la pista actual y las opciones de música disponibles.

## global (`zz_poems`)
Define la clase `MASPoem`.

## global (`zz_weather`)
Weather class

### 🧩 Clases
* `MASWeather` - weather object class

# 11
[volver arriba ⬆️](#quicklinks)

## global (script-topics)
Inicializa las listas de vistos. No se construyen hasta más tarde.

### 💾 Variables
* `mas_rev_unseen` - lista de eventos (`Event`s) no vistos
* `mas_rev_seen` - lista de eventos (`Event`s) vistos
* `mas_rev_mostseen` - lista de eventos (`Event`s) más vistos

## `mas_poems` (`zz_poems`)
Define funciones clave relacionadas con poemas.

# 15
[volver arriba ⬆️](#quicklinks)

## `mas_affection` (`script-affection`)
Contiene todos los puntos de programación de afecto, la lógica para ejecutarlos y funciones de envoltura alrededor de los comparadores principales de estados de afecto.
También inicializa los diálogos variantes de los menús de hablar y jugar.
**NOTA:** Realiza una copia de referencia de `persistent`.
**NOTA:** Realiza una copia de referencia del almacenamiento `layout`.

### 📥 Importaciones
* `store`
* `evhand`
* `mas_layout`

### ⚙️ Funciones
**NOTA:** La mayoría de estos son puntos de programación. No hay necesidad de listarlos aquí.
* `runAffPPs` - ejecuta los puntos de programación del estado de afecto
* `runAffGPPs` - ejecuta los puntos de programación del grupo de estado de afecto

# 20
[volver arriba ⬆️](#quicklinks)

## global (script-affection)
Declara todas las funciones de afecto y poemas disponibles globalmente.

### 📥 Importaciones
* `datetime`
* `mas_affection`
* `mas_utils`

### 💾 Variables
* `mas_apology_reason` - la razón para disculparse

### ⚙️ Funciones
* `mas_FreezeGoodAffExp` - freezes affection gains
* `mas_FreezeBadAffExp` - freezes affection losses
* `mas_FreezeBothAffExp` - congela las ganancias y pérdidas de afecto
* `mas_UnfreezeGoodAffExp` - unfreezes affection gains
* `mas_UnfreezeBadAffExp` - unfreezes affection losses
* `mas_UnfreezeBothAffExp` - descongela las ganancias y pérdidas de afecto
* `mas_betweenAff` - comprueba si el afecto está entre 2 estados
* `mas_compareAff` - función de comparación para contrastar estados de afecto
* `mas_compareAffG` - función de comparación para contrastar estados de grupos de afecto
* `mas_isMoniBroken` - comprueba si el afecto actual está roto (o es menor/mayor)
* `mas_isMoniDis` - comprueba si el afecto actual está en angustiado (o es menor/mayor)
* `mas_isMoniUpset` - comprueba si el afecto actual está molesto (o es menor/mayor)
* `mas_isMoniNormal` - comprueba si el afecto actual es normal (o es menor/mayor)
* `mas_isMoniHappy` - comprueba si el afecto actual es feliz (o es menor/mayor)
* `mas_isMoniAff` - comprueba si el afecto actual es cariñoso (o es menor/mayor)
* `mas_isMoniEnamored` - comprueba si el afecto actual es enamorado (o es menor/mayor)
* `mas_isMoniLove` - comprueba si el afecto actual es amor (o es menor/mayor)
* `mas_isMoniGSad` - comprueba si el grupo de afecto actual está triste (o es menor/mayor)
* `mas_isMoniGNormal` - comprueba si el grupo de afecto actual es normal (o es menor/mayor)
* `mas_isMoniGHappy` - comprueba si el grupo de afecto actual es feliz (o es menor/mayor)
* `mas_updateAffectionExp` - establece los estados de afecto al valor correcto y ejecuta los puntos de programación cuando es apropiado
* `mas_gainAffection` - increases affection
* `mas_loseAffection` - decreases affection
* `mas_setAffection` - establece el afecto a un valor determinado
* `mas_checkAffection` - pushes an appropriate event based on affection level
* `mas_setApologyReason` - enables an apology
* `_mas_getAffection` - obtiene el valor bruto de afecto
* `_mas_getBadExp` - obtiene la configuración de experiencia negativa de afecto
* `_mas_getGoodExp` - obtiene la configuración de experiencia positiva de afecto
* `_mas_getTodayExp` - gest today aff exp setting

# 21
[volver arriba ⬆️](#quicklinks)

## `mas_sprites_json` (`zz_spritejsons`)
Inicializa constantes clave relacionadas con el archivo JSON de sprites.

### 📥 Importaciones
* `json` 
* `store`
* `mas_utils`

### 🏷️ Constantes
* `SP_ACS` - tipo de sprite para ACS (accesorios)
* `SP_HAIR` - tipo de sprite para peinado (hair)
* `SP_CLOTHES` - tipo de sprite para ropa (clothes)
* `SP_CONSTS` - tupla de todos los tipos de sprites
* `SP_STR` - mapeo de tipo de sprite a nombre de cadena (para uso de depuración)
* `SP_UF_STR` - sprite type user friendly string name mapping
* `SP_PP` - mapeo de tipo de sprite a formato de punto de programación
* `SP_RL` - mapeo de tipo de sprite a formato de etiqueta de reacción

### 💾 Variables
* `giftname_map` - asocia nombres de regalos con su tipo de sprite y nombre
* `namegift_map` - asocia tipo de sprite y nombre con el nombre del regalo

# 100
[volver arriba ⬆️](#quicklinks)

## global (screens)
Configura las variables de diseño adecuadas para el texto de la interfaz de usuario.

## global (zz_calendar)
Declara una función para ajustar la condición del `Event` de la fecha de inicio.

### ⚙️ Funciones
* `mas_chgCalEVul` - literalmente solo cambia la condición para el `Event` de la fecha de estado

# 189
[volver arriba ⬆️](#quicklinks)

## `mas_sprites_json` (`zz_spritejsons`)
json parsing functions

### 📥 Importaciones
* `mas_sprites` as `sms`
* `mas_selspr` as `sml`

# 190
[volver arriba ⬆️](#quicklinks)

## `mas_sprites_json` (`zz_spritejsons`)
Comprueba los sprites JSON y los añade.

# 200
[volver arriba ⬆️](#quicklinks)

## `mas_dockstat` (`zz_dockingstation`)
Declares la función dockingstation de Monika.

### 📥 Importaciones
* `store`
* `cStringIO`
* `os`
* `mas_greetings`
* `mas_ics`
* `mas_sprites`
* `evhand`
* `random`
* `datetime`
* `threading`

### ⚙️ Funciones
* `generateMonika` - generates monika's new character file
* `findMonika` - finds Monika's character file
* `init_findMonka` - find Monika, init version
* `parseMoniData` - parses monika character file data into components
* `selectReturnHomeGreeting` - elige un saludo adecuado si estamos devolviendo a Monika a la carpeta characters
* `diffCheckTimes` - returns a timedelta difference between last checkin/checkout times
* `packageCheck` - función de comprobación de paquetes más genérica que puede realizar `signForPackage` o `createPackageSlip`
* `checkinMonika` - ingresa (check-in) a Monika en la docking station
* `checkoutMonika` - retira (check-out) a Monika de la docking station
* `getCheckTimes` - obtiene el tiempo de ingreso/retiro correspondiente para una suma de comprobación dada

## `mas_selspr` (`zz_selector`)
Loads selectable data.

# 205
[volver arriba ⬆️](#quicklinks)

## `mas_dockstat` (`zz_dockingstation`)
Declara promesas asíncronas.

### 📥 Importaciones
* `mas_threading`

### 💾 Variables
* `monikagen_promise` - objeto `MASAsyncWrapper` para la generación de Monika
* `monikafind_promise` - objeto `MASAsyncWrapper` para la búsqueda de Monika

### ⚙️ Funciones
* `abortGenPromise` - aborta específicamente la promesa de generación en caso de que la hayamos cancelado.

# 500
[volver arriba ⬆️](#quicklinks)

All images are built at this init level. 

# 501
[volver arriba ⬆️](#quicklinks)

## global (zz_overlays)
Declara funciones relacionadas con superposiciones (overlays).

### ⚙️ Funciones
* `mas_OVLDropShield` - enables all overlay screens
* `mas_OVLHide` - hides all overlay screens
* `mas_OVLRaiseShield` - disables all overlay screens
* `mas_OVLShow` - shows all overlay screens

# 790
[volver arriba ⬆️](#quicklinks)

## mas_piano_keys (zz_pianokeys)
Contiene las funciones para añadir canciones JSON al piano.

### 📥 Importaciones
* `json`

### ⚙️ Funciones
* `addSong` - añade una canción a la base de datos `PianoNoteMatchList`
* `addCustomSongs` - analiza la carpeta de canciones personalizadas y las añade a la base de datos `PianoNoteMatchList`
* `addStockSongs` - añade una lista predefinida de canciones a la base de datos `PianoNoteMatchList`

# 800
[volver arriba ⬆️](#quicklinks)

## global (`zz_backgrounds`)
background changing functions

## `mas_piano_keys` (`zz_pianokeys`)
Añade las canciones predeterminadas y personalizadas a la base de datos `PianoNoteMatchList`. También declara una función para generar el menú de canciones de piano.

### ⚙️ Funciones
* `getSongChoices` - genera una lista de tuplas para el menú de selección de canciones de piano

## global (`zz_reactions`)
Elimina archivos de reacciones que no pudieron ser eliminados.

## global (`zz_weather`)
Funciones climáticas globales, así como la configuración del clima inicial.

### ⚙️ Funciones
* `mas_setWeather` - establece el clima sin llamar a los puntos de programación de salida
* `mas_changeWeather` - establece el clima llamando tanto a los puntos de programación de entrada como de salida

# 810
[volver arriba ⬆️](#quicklinks)

## global (zz_pianokeys)
Crea el visualizable de piano.

### 📥 Importaciones
* `mas_piano_keys`

### 🧩 Clases
* `PianoDisplayable` - visualizable que ejecuta el minijuego de piano

### ⚙️ Funciones
* `pnmlLoadTuples` - carga datos de `PianoNoteMatchList` desde el `persistent` en los objetos correspondientes de la base de datos
* `pnmlSaveTuples` - guarda datos de `PianoNoteMatchList` en `persistent` desde los objetos correspondientes de la base de datos

# 899
[volver arriba ⬆️](#quicklinks)

## global (chess)
Inicializa la lista de diálogos rápidos de ajedrez.

# 900
[volver arriba ⬆️](#quicklinks)

En general, todas las funciones constructoras de DelayedAction se crean aquí.

## global (screens)
Inicializa los mensajes de salida para el diseño.

# 970
[volver arriba ⬆️](#quicklinks)

## global (script-ch30)
Comprueba si:
* monika's file
* file reactions
* bday stuff
* o31 stuff

### 📥 Importaciones
* `mas_filereacts`

# 994
[volver arriba ⬆️](#quicklinks)

## mas_delact (event-handler)
Configura el mapa de DelayedAction. 

### 🏷️ Constantes
* `MAP` - asocia IDs de DelayedAction con funciones constructoras

### ⚙️ Funciones
* `loadDelayedActionMap` - genera el mapa de DelayedActions en tiempo de ejecución a partir de `persistent`
* `saveDelayedActionMap` - guarda el mapa de DelayedActions en tiempo de ejecución en `persistent`

# 995
[volver arriba ⬆️](#quicklinks)

## global (event-handler)
Ejecuta las DelayedActions en la etapa de init.

# 999
[volver arriba ⬆️](#quicklinks)

## global (updates)
Ejecuta los scripts de actualización tardía.
