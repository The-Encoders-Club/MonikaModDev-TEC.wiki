# 👘 Añadir Spritepacks

La versión 0.9.4 introdujo la posibilidad de añadir nuevos trajes, cabellos y accesorios mediante archivos JSON. ⚙

## 📂 Tabla de contenidos
1. [Instalar paquetes de sprites](Añadir-objetos-spritepacks#instalar-paquetes-de-sprites)
2. [Uso en el juego](Añadir-objetos-spritepacks#uso-en-el-juego)
3. [Creación de paquetes de sprites](Añadir-objetos-spritepacks#creación-de-paquetes-de-sprites)
4. [Formatos JSON](Añadir-objetos-spritepacks#formatos-json)
5. [Brillos y luces (Highlights)](Añadir-objetos-spritepacks#brillos-y-luces-highlights)
6. [Explicación de los campos del objeto JSON](Añadir-objetos-spritepacks#explicación-de-los-campos-del-objeto-json)
7. [Ubicación de los archivos](Añadir-objetos-spritepacks#ubicación-de-los-archivos)
8. [Puntos de programación (Prog points)](Añadir-objetos-spritepacks#puntos-de-programación-prog-points)
9. [Reacciones a regalos](Añadir-objetos-spritepacks#reacciones-a-regalos)
10. [Propiedades adicionales (Exprops) disponibles](Añadir-objetos-spritepacks#propiedades-adicionales-exprops-disponibles)
11. [ACSTemplates (Plantillas de accesorios)](Añadir-objetos-spritepacks#acstemplates-plantillas-de-accesorios)
12. [Historial de versiones](Añadir-objetos-spritepacks#historial-de-versiones)

## 📥 Instalar paquetes de sprites

La instalación de paquetes de sprites en el mod se realiza de la misma manera en que instalas actualizaciones de forma manual:

1. **Descarga:** Descarga el archivo zip del paquete de sprites desde el sitio web oficial de lanzamientos. 📥
2. **Descompresión e Instalación:** El archivo zip contendrá carpetas con el nombre del paquete. Dentro de cada una habrá una carpeta llamada `mod_assets`. Copia la carpeta `mod_assets` del paquete que deseas instalar **mientras MAS esté cerrado**, y pégala dentro de la carpeta `game/` ubicada en el directorio base de tu instalación de MAS.
   * **Usuarios de Steam:** Haz clic derecho en el juego *Doki Doki Literature Club* en tu biblioteca de Steam, selecciona `Propiedades`, luego la pestaña `Archivos locales` y finalmente clic en `Explorar archivos locales`.
   * **Windows (sin Steam):** Es la carpeta desde la cual inicias el ejecutable del juego.
   * **Mac (sin Steam):** Haz clic derecho en `DDLC.app`, selecciona `Mostrar contenido del paquete` y navega a `Contents/Resources/autorun/`.

Puedes ver un video de ejemplo de instalación en el canal de YouTube de MAS. 🎞️

### 🔍 Solución de problemas en la instalación
1. **¿Copiaste la carpeta `mod_assets` del paquete de sprites directamente en `game/`?** (Es decir, **no** debe haber una carpeta como `autor-nombrepaquete` dentro de `game/` o `mod_assets/`).
   - *SÍ:* Borra esa carpeta intermedia y copia únicamente `mod_assets` en `game/`. Intenta regalar de nuevo.
   - *NO:* Continúa al paso 2.
2. **¿Muestra el archivo `log/spj.log` los sprites que querías regalar?**
   - *SÍ:* Continúa al paso 3.
   - *NO:* Verifica si instalaste los archivos correctamente. Si lo hiciste mientras el juego estaba abierto, ciérralo, vuelve a iniciarlo y vuelve a intentar.
3. **¿Contiene `log/spj.log` alguna línea con `ERROR`?**
   - *SÍ:* Verifica la integridad y estructura del paquete e inténtalo de nuevo. Si el error persiste, consulta el paso 6.
   - *NO:* Continúa al paso 4.
4. **¿Estás intentando añadir un paquete de peinado (hairstyle)?**
   - *SÍ:* Los peinados **no** se regalan; se desbloquean automáticamente en el juego a menos que el creador del submod requiera código personalizado. Puedes encontrarlos en `Hey, Monika... > Apariencia... > ¿Puedes cambiar tu peinado?`.
   - *NO:* Continúa al paso 5.
5. **¿Copiaste los archivos de la carpeta `gifts/` en tu carpeta `characters/`?**
   - *SÍ:* Ve al paso 6.
   - *NO:* Copia los archivos `.gift` en `characters/`.
6. **Crea un reporte de error (issue) en el GitHub oficial adjuntando:**
   - Nombre del paquete de sprites.
   - Nombre del regalo que intentas darle a Monika.
   - Tu archivo de registro `log/spj.log`.

## 🎮 Uso en el juego

Cada objeto de sprite tiene un nombre de regalo asociado. Los archivos con el nombre del regalo correspondiente se encuentran en la carpeta `gifts/` del paquete de sprites. 🎁

> [!NOTE]
> No todos los objetos de sprite se pueden desbloquear de esta manera. Algunos pueden requerir desbloqueos por eventos.

## 🎨 Creación de paquetes de sprites

Para crear paquetes de sprites solo necesitas dos cosas: el Arte y los archivos JSON correspondientes.

El arte debe tener el tamaño apropiado de **1280x850** píxeles (excepto las miniaturas de selección). Los archivos JSON describen las propiedades y deben seguir los esquemas detallados a continuación. 📐

> [!TIP]
> El archivo `log/spj.log` registra todos los errores de carga. ¡Consúltalo siempre!

## 📝 Formatos JSON

### 🎀 ACS (Accesorios estándar)
```json
{
    "version": 4,
    "type": 0,
    "name": "id-del-sprite",
    "img_sit": "nombre_archivo_base_sin_extension",
    "pose_map": {
        "default": "0",
        "l_default": "5",
        "use_reg_for_l": false,
        "p1": "1",
        "p2": "2",
        "p3": "3",
        "p4": "4",
        "p5": "5",
        "p6": "6",
        "p7": "7"
    },
    "stay_on_start": true,
    "ex_props": {
        "propname": "propvalue"
    },
    "select_info": {
        "display_name": "Nombre visible",
        "thumb": "nombre_miniatura_sin_extension",
        "group": "id-del-grupo-de-seleccion",
        "visible_when_locked": false,
        "select_dlg": [
            "Línea de diálogo al seleccionar"
        ]
    },
    "giftname": "nombre_regalo_sin_extension",
    "dryrun": false,
    "rec_layer": 3,
    "priority": 10,
    "acs_type": "tipo-accesorio",
    "mux_type": [
        "lista-de-tipos-excluyentes"
    ],
    "dlg_desc": "nombre en minúscula para diálogos",
    "dlg_plural": false,
    "keep_on_desk": false
}
```

### ✂️ ACS (Split / Dividido)
```json
{
    "version": 4,
    "type": 0,
    "name": "id-del-sprite",
    "img_sit": "nombre_archivo_base_sin_extension",
    "pose_map": {
        "default": "0",
        "l_default": "5",
        "use_reg_for_l": false,
        "p1": "1",
        "p2": "2",
        "p3": "3",
        "p4": "4",
        "p5": "5",
        "p6": "6",
        "p7": "7"
    },
    "stay_on_start": true,
    "ex_props": {
        "propname": "propvalue"
    },
    "select_info": {
        "display_name": "Nombre visible",
        "thumb": "nombre_miniatura_sin_extension",
        "group": "id-del-grupo-de-seleccion",
        "visible_when_locked": false,
        "select_dlg": [
            "Líneas de diálogo al seleccionar"
        ]
    },
    "giftname": "nombre_regalo_sin_extension",
    "dryrun": false,
    "rec_layer": 3,
    "priority": 10,
    "acs_type": "tipo-accesorio",
    "mux_type": [
        "lista-de-tipos-excluyentes"
    ],
    "arm_split": {
        "default": "0",
        "l_default": "5",
        "use_reg_for_l": true,
        "p1": "0",
        "p2": "",
        "p3": "5",
        "p4": "10",
        "p5": "5^10",
        "p6": "*",
        "p7": "*"
    },
    "dlg_desc": "nombre en minúscula para diálogos",
    "dlg_plural": false,
    "keep_on_desk": false
}
```

### 💇 Peinado (Hair)
```json
{
    "version": 4,
    "type": 1,
    "name": "id-del-sprite",
    "img_sit": "nombre_archivo_base_sin_extension",
    "pose_map": {
        "mpm_type": 0,
        "default": true,
        "l_default": false,
        "use_reg_for_l": false,
        "p1": true,
        "p2": false,
        "p3": true,
        "p4": false,
        "p5": true,
        "p6": false,
        "p7": false
    },
    "mid_hair_map": {
        "mpm_type": 0,
        "default": false,
        "l_default": false
    },
    "stay_on_start": true,
    "ex_props": {
        "propname": "propvalue"
    },
    "select_info": {
        "display_name": "Nombre visible",
        "thumb": "nombre_miniatura_sin_extension",
        "group": "id-del-grupo-de-seleccion",
        "visible_when_locked": true,
        "select_dlg": [
            "Diálogo al seleccionar"
        ]
    },
    "unlock": true,
    "dryrun": false
}
```

### 👗 Ropa (Clothes)
```json
{
    "version": 4,
    "type": 2,
    "name": "id-del-sprite",
    "img_sit": "nombre_archivo_base_sin_extension",
    "pose_map": {
        "mpm_type": 1,
        "default": "steepling",
        "l_default": "def|def",
        "use_reg_for_l": true,
        "p1": "steepling",
        "p2": "crossed",
        "p3": "restleftpointright",
        "p4": "pointright",
        "p5": "steepling",
        "p6": "down"
    },
    "stay_on_start": true,
    "ex_props": {
        "propname": "propvalue"
    },
    "select_info": {
        "display_name": "Nombre visible",
        "thumb": "nombre_miniatura_sin_extension",
        "group": "id-del-grupo-de-seleccion",
        "visible_when_locked": true,
        "hover_dlg": [
            "Diálogo al pasar el cursor"
        ],
        "select_dlg": [
            "Diálogo al seleccionar"
        ]
    },
    "giftname": "nombre_regalo_sin_extension",
    "dryrun": false,
    "hair_map": {
        "all": "def",
        "bun": "def"
    },
    "pose_arms": {
        "crossed": {
            "tag": "crossed",
            "layers": "5^10"
        },
        "left-down": {
            "tag": "down",
            "layers": "0"
        },
        "left-rest": {
            "tag": "rest",
            "layers": "10"
        },
        "right-down": {
            "tag": "down",
            "layers": "0"
        },
        "right-point": {
            "tag": "point",
            "layers": "0"
        },
        "right-restpoint": {
            "tag": "restpoint",
            "layers": "10"
        },
        "steepling": {
            "tag": "steepling",
            "layers": "10"
        },
        "def|left-def": {
            "tag": "def",
            "layers": "10"
        },
        "def|right-def": {
            "tag": "def",
            "layers": "5^10"
        }
    },
    "outfit_hair": "id-de-peinado",
    "outfit_acs": [
        "id-de-accesorio",
        "otro-id-de-accesorio"
    ]
}
```

## 🌟 Brillos y luces (Highlights)

Los brillos y luces (*highlights*) permiten añadir capas de imágenes a un sprite que **no** se verán afectadas por el sistema de filtros climáticos ni horarios (útil para hacer que un objeto brille en la oscuridad a nivel de píxeles).

```json
    "highlight": {
        "mapping": {
            "0": {
                "night": "0"
            },
            "1": {
                "night": "1"
            }
        }
    }
```

Las rutas y archivos asociados se organizarían de esta manera:
* `glowingacs/0.png`
* `glowingacs/0-h0.png` - capa de brillo aplicada a la pose que use la pose `0` en la noche.

> [!NOTE]
> El código del brillo (`-h#`) no necesita coincidir con el código de la pose. El ejemplo usa el mismo valor solo para facilidad de organización.

## 🧩 Explicación de los campos del objeto JSON

### 📌 Propiedades compartidas:
* `version`: (`int`) Versión de la estructura de archivos.
  > [!IMPORTANT]
  > Usa la **versión 4** para la estructura de archivos basada en carpetas (v0.12.16+).
* `type`: (`int`) Tipo de sprite:
  - `0` - Accesorio (ACS).
  - `1` - Cabello/Peinado (Hair).
  - `2` - Ropa (Clothes).
* `name`: (`string`) Identificador único del sprite.
* `img_sit`: (`string`) Nombre del archivo base para el sprite en posición sentada (sin ruta ni extensión).
* `pose_map`: (`object`) Mapa de poses.
* `stay_on_start`: (`boolean`) Si es `true`, Monika seguirá vistiendo el objeto tras reiniciar el juego.
* `ex_props`: (`object`) Diccionario de propiedades o etiquetas personalizadas de tipo *string*.
* `select_info`: (`object`) Configuración para el selector del menú de juego.

## 📍 Ubicación de los archivos

* Todos los archivos JSON deben colocarse en `game/mod_assets/monika/j/`.
* La información sobre la carga se registrará en `log/spj.log`.

### 📂 Estructura física en Versión 4 (v0.12.16+):
Los accesorios (ACS) y cabellos deben guardarse en carpetas dedicadas dentro de `a/` y `h/` respectivamente:
* `game/mod_assets/monika/a/nombre_accesorio/` - Accesorios.
* `game/mod_assets/monika/h/nombre_cabello/` - Cabello.
* `game/mod_assets/monika/c/nombre_ropa/` - Ropa.
* `game/mod_assets/thumbs/` - Miniaturas del menú.

## ⚙️ Puntos de programación (Prog points)

Se pueden asociar funciones que se ejecutan al ponerse o quitarse un sprite, declaradas en el nivel de *init* -2 en el *store* `mas_sprites` con los siguientes nombres:
* Accesorios: `_acs_<name>_entry` / `_acs_<name>_exit`
* Cabello: `_hair_<name>_entry` / `_hair_<name>_exit`
* Ropa: `_clothes_<name>_entry` / `_clothes_<name>_exit`

Donde `<name>` corresponde al campo `name` del JSON.

## 🎁 Reacciones a regalos

Si se define un `giftname`, la reacción al recibir el regalo se puede personalizar con etiquetas especiales:
* Accesorios: `mas_reaction_gift_acs_<name>`
* Cabello: `mas_reaction_gift_hair_<name>`
* Ropa: `mas_reaction_gift_clothes_<name>`

## 🏷️ Propiedades adicionales (Exprops) disponibles

| exprop | acs | hair | clothes | función |
| --- | :---: | :---: | :---: | --- |
| `bare-right-shoulder` | | | X | Indica que la prenda expone el hombro derecho de Monika. |
| `cosplay` | | | X | Marca la prenda como un cosplay. |
| `costume` | | | X | Marca la prenda como un disfraz (ej. Halloween). |
| `desired-ribbon` | | | X | Fuerza el uso de un lazo/listón específico al vestir esta ropa. |
| `drink` | X | | | Clasifica el accesorio como bebida. |
| `food` | X | | | Clasifica el accesorio como comida. |
| `lingerie` | | | X | Clasifica la prenda como lencería. |
| `no-tails` | | X | | Indica que el cabello no tiene coletas. |
| `ribbon` | | X | | Habilita el uso de lazos en el peinado. |
| `twintails` | | X | | Marca el peinado como coletas (*twintails*). |

## 📋 ACSTemplates (Plantillas de accesorios)

Las plantillas (`ACSTemplates`) permiten rellenar por defecto propiedades comunes para tipos específicos de accesorios (como lazos `bow`, diademas `headband`, tazas `mug`, etc.) para ahorrar líneas de código en el JSON.

## 📜 Historial de versiones

* **0.12.16:** Introducción de la versión 4 de JSON con estructura de carpetas modularizada.
* **0.11.0:** Añadida la propiedad `keep_on_desk`, remoción de `hover_dlg` de JSONs e incorporación de `highlight` para luces nocturnas.
* **0.9.4:** Creación inicial del sistema de importación JSON.
