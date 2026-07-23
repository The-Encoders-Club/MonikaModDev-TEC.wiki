# 🎗️ El framework de decoraciones para fondos

La versión 0.11.7 introdujo el *framework* de decoración basado en etiquetas de imagen (*image tags*), el cual permite que una etiqueta de imagen se oculte o muestre automáticamente en diferentes ubicaciones dependiendo del fondo actual. 🖼️

La versión 0.12.3 introdujo el reemplazo de etiquetas de imagen, permitiendo usar una etiqueta de imagen completamente diferente según el fondo actual.

> [!NOTE]
> Esta guía está escrita para **creadores de fondos personalizados** y no profundiza en los aspectos técnicos avanzados del framework.

## 🧩 Componentes

### `MASImageTagDecoration`
Es el objeto que representa una decoración y corresponde a una etiqueta de imagen. Su propósito principal es permitir asociar datos adicionales a una decoración, como por ejemplo `ex_props`.
*Generalmente **no** necesitarás instanciar estos objetos directamente.*

### `MASAdvancedDecoFrame`
Almacena los atributos de posicionamiento que se pasan a la función `renpy.show` (similar a funciones currificadas).
* **Uso:** Se utiliza **únicamente** con objetos `MASImageTagDecoration`. Probablemente necesitarás instanciar estos objetos para determinar el posicionamiento de una decoración en tu fondo. El constructor acepta los mismos parámetros que la función [renpy.show](https://www.renpy.org/doc/html/statement_equivalents.html#renpy.show) de Ren'Py, **excluyendo el nombre.**

### `MASImageTagDecoDefinition`
Vincula las etiquetas de imagen (objetos `MASImageTagDecoration`) con los objetos `MASAdvancedDecoFrame` para fondos específicos. Cada decoración basada en etiquetas debe contar con una de estas definiciones para que el *framework* la reconozca.
*Generalmente **no** necesitarás instanciar estos objetos directamente.*

## ⚙️ Comportamiento del sistema (Simplificado)

Cuando queremos mostrar una decoración, solicitamos al sistema que la dibuje a través de la función `mas_showDecoTag`. Esto registra la decoración para que se muestre si tiene una entrada correspondiente en su `MASImageTagDecoDefinition` para el fondo actual.

Sin embargo, la imagen real solo se dibuja cuando el fondo cambia o ocurre un cambio de escena, lo que permite que la decoración se desvanezca (*dissolve*) de forma fluida y natural en la habitación. 🌅

El sistema maneja tanto el ocultado como el mostrado de decoraciones automáticamente basado en los objetos `MASImageTagDecoDefinition`. Si una decoración no tiene una correspondencia definida para tu fondo, se ocultará automáticamente.

## 🛠️ Uso

### 📌 Paso 1 - determinar qué objetos decorativos funcionan en tu fondo
Deberás analizar cada imagen de decoración existente y determinar si se adapta visualmente a tu fondo. Si es así, necesitarás especificar un objeto `MASAdvancedDecoFrame` (o usar uno predeterminado) para posicionarlo adecuadamente en tu habitación. 📐

Si se debe mostrar una imagen completamente distinta, puedes asociar una etiqueta de imagen diferente (y opcionalmente, un *frame* de posición diferente) a la decoración para tu fondo.

### 📝 Paso 2 - registrar esos objetos decorativos para tu fondo
Debes escribir una línea de registro para cada objeto decorativo que deba permitirse en tu fondo. Esto debe colocarse en tu código *después* de la línea que crea el objeto del fondo.

Existen 2 APIs principales para esto:

#### 1. `MASImageTagDecoDefinition.register_img`
##### Parámetros:
* `tag`: (**REQUERIDO**) Etiqueta de la imagen de decoración a registrar.
* `bg_id`: (**REQUERIDO**) ID del fondo de pantalla a registrar (el ID de **tu** fondo).
* `adv_deco_frame`: (**REQUERIDO**) Objeto `MASAdvancedDecoFrame` a utilizar para posicionar la decoración.
* `replace_tag`: (*Opcional*) Etiqueta de imagen a usar en lugar de la imagen de decoración oficial (v0.12.3+).

Utiliza esta función cuando la decoración oficial se muestre en tu fondo pero en una ubicación o capa de renderizado diferente a la estándar.

* **Ejemplo (registra el árbol de Navidad con una capa de orden zorder de 7 en lugar de la habitual de 6):**
```python
MASImageTagDecoDefinition.register_img(
    "mas_d25_tree",
    "tu_id_de_fondo_personalizado",
    MASAdvancedDecoFrame(zorder=7)
)
```

* **Ejemplo (registra un árbol de Navidad personalizado para tu fondo):**
```python
MASImageTagDecoDefinition.register_img(
    "mas_d25_tree",
    "tu_id_de_fondo_personalizado",
    MASAdvancedDecoFrame(),
    replace_tag="tu_arbol_navideno_personalizado"
)
```

#### 2. `MASImageTagDecoDefinition.register_img_same`
##### Parámetros:
* `tag`: (**REQUERIDO**) Etiqueta de la imagen de decoración a registrar.
* `bg_id_src`: (**REQUERIDO**) ID del fondo de origen desde el cual se copiará la posición (`MASAdvancedDecoFrame`).
* `bg_id_dest`: (**REQUERIDO**) ID del fondo de destino a registrar (el ID de **tu** fondo).

Utiliza esta función si la decoración se puede mostrar en tu fondo exactamente en la misma posición que en otro fondo existente (por ejemplo, el salón original, representado por `store.mas_background.MBG_DEF`).

* **Ejemplo (registra el árbol de Navidad en la misma posición que en el spaceroom por defecto):**
```python
MASImageTagDecoDefinition.register_img_same(
    "mas_d25_tree",
    store.mas_background.MBG_DEF,
    "tu_id_de_fondo_personalizado"
)
```

### 🏁 Paso 3 - Completado
¡Y eso es todo! Una vez registradas las imágenes, el *framework* de decoraciones se encargará del resto de forma automática.

## 🌟 Objetos decorativos estándar

### 🎂 `player-bday` (Cumpleaños del jugador)
* *Por anunciar en el repositorio oficial.*

### 🎃 `o31` (Halloween)
* `mas_o31_wall_candle`: Vela en una jaula sostenida por una mano de Demonika. 🕯️
* `mas_o31_cat_frame`: Cuadro de gato en la pared detrás de Monika. 🐈
* `mas_o31_wall_bats`: Calcomanías de murciélagos en la pared debajo del calendario. 🦇
* `mas_o31_window_ghost`: Fantasma de papel que cuelga de la ventana. 👻
* `mas_o31_cobwebs`: Telarañas y araña en las esquinas de la habitación. 🕷️
* `mas_o31_candles`: Candelabro sobre la mesa.
* `mas_o31_jack_o_lantern`: Calabaza tallada en la parte posterior izquierda del salón. 🎃
* `mas_o31_garlands`: Guirnaldas y carteles de Halloween en la pared.
* `mas_o31_ceiling_lights`: Bombillas colgantes del techo. 💡
* `mas_o31_ceiling_deco`: Adornos colgantes del techo.
* `mas_o31_vignette`: Viñeta de sombreado especial de Halloween.

### 🎄 `d25` (Navidad)
* `mas_d25_banners`: Corona navideña y calcetines en la pared. 🎗️
* `mas_d25_garlands`: Guirnaldas verdes.
* `mas_d25_gifts`: Regalos bajo el árbol. 🎁
* `mas_d25_lights`: Luces de colores alrededor del salón. 🚥
* `mas_d25_tree`: El árbol de Navidad. 🎄

## 💻 APIs

### `mas_showDecoTag`
##### Parámetros:
* `tag`: (**REQUERIDO**) Etiqueta de la decoración a mostrar.
* `show_now`: (*Opcional*) Si es `True`, la muestra de inmediato. Si es `False` (por defecto), espera hasta el próximo cambio de fondo o de escena para un desvanecimiento fluido.

### `mas_hideDecoTag`
##### Parámetros:
* `tag`: (**REQUERIDO**) Etiqueta de la decoración a ocultar.
* `hide_now`: (*Opcional*) Si es `True`, la oculta de inmediato. Si es `False`, espera al siguiente cambio de escena.

### `mas_isDecoTagEnabled`
##### Parámetros:
* `tag`: (**REQUERIDO**) Etiqueta de la decoración.
* **Retorna:** `True` si está habilitada en el sistema de guardado de partida, `False` en caso contrario. *(Nota: No implica necesariamente que sea visible en pantalla actualmente, solo que está encolada para mostrarse)*.

### `mas_isDecoTagVisible`
##### Parámetros:
* `tag`: (**REQUERIDO**) Etiqueta de la decoración.
* **Retorna:** `True` si la decoración es visible en pantalla en este momento, `False` en caso contrario. 👁️
