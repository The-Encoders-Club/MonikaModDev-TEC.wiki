# 📄 Registros y otros archivos

> [!NOTE]
> Si has sido dirigido a esta página, significa que un desarrollador o colaborador oficial necesita algún archivo para poder investigar y solucionar un problema de tu instalación. A continuación encontrarás las instrucciones para acceder a cada uno. 🕵️

# 📁 Términos
* **Instalación de MAS (<MAS Install>):** Directorio donde tienes instalados DDLC y el mod de MAS. El archivo ejecutable `DDLC.exe` se encuentra en esta ubicación.

## 📂 Lista de archivos
* [aff_log (Registro de afecto)](#-aff_log)
* [ev_dump (Resumen de eventos)](#-ev_dump)
* [mas_log (Registro general)](#-mas_log)
* [submod_log (Registro de submods)](#-submod_log)
* [persistent (Datos guardados)](#-persistent)
* [pnm (Registro de piano)](#-pnm)
* [spj (Registro de sprites)](#-spj)
* [mfgen (Registro de salida)](#-mfgen)
* [mfread (Registro de regreso)](#-mfread)

## 📈 `aff_log`

Este archivo contiene un registro detallado de cuándo se gana o pierde afecto con Monika. También funciona como registro del inicio de cada sesión de juego. 💖

* **Ubicación:** Carpeta `log` dentro del directorio de instalación de MAS.
* **Ruta de ejemplo:** `<MAS Install>/log/aff_log.log`
* Para más información sobre cómo visualizarlo, consulta las [Preguntas frecuentes](❓-Preguntas-frecuentes#how-to-view-your-log-files). ❓

[Volver arriba ⬆️](#lista-de-archivos)

## 📊 `ev_dump`

Este archivo contiene la duración de la sesión, datos resumidos sobre los temas de conversación tratados y estadísticas de temas menores.

### 🧪 Versión inestable (Unstable):
Si estás ejecutando una versión de pruebas (*unstable*), este archivo se generará automáticamente en tu carpeta principal de instalación de MAS.

### 🟢 Versión normal:
Si estás utilizando una versión normal, deberás seguir estos pasos para generarlo:
1. Crea un archivo de texto vacío llamado `givedata.txt` dentro de la carpeta principal de tu instalación de MAS.
2. Inicia y cierra el juego.
3. El archivo se generará automáticamente en la carpeta principal.

* **Ruta de ejemplo:** `<MAS Install>/ev_dump.log`

[Volver arriba ⬆️](#lista-de-archivos)

## 📝 `mas_log`

Este archivo contiene mensajes generales del sistema de juego y la depuración del mod de MAS. ⚙️

* **Ubicación:** Carpeta `log` dentro del directorio de instalación de MAS.
* **Ruta de ejemplo:** `<MAS Install>/log/mas_log.log`
* Para más detalles, consulta las [Preguntas frecuentes](❓-Preguntas-frecuentes#how-to-view-your-log-files). ❓

[Volver arriba ⬆️](#lista-de-archivos)

## 🔌 `submod_log`

Este archivo contiene mensajes de depuración de los submods que tengas instalados en el juego. También reporta qué submods están instalados y registrados, junto a sus números de versión. 🔌

* **Ubicación:** Carpeta `log` dentro del directorio de instalación de MAS.
* **Ruta de ejemplo:** `<MAS Install>/log/submod_log.log`

[Volver arriba ⬆️](#lista-de-archivos)

## 💾 `persistent`

> [!IMPORTANT]
> **El archivo persistent contiene todos los datos guardados de tu partida en MAS. Es extremadamente importante.**
> Si deseas compartirlo en GitHub para un reporte de error, debes comprimirlo primero en un archivo zip.

* Para saber cómo encontrar tu persistent, consulta las [Preguntas frecuentes](❓-Preguntas-frecuentes#i-want-to-back-up-my-persistent). ❓

[Volver arriba ⬆️](#lista-de-archivos)

## 🎹 `pnm`

Este archivo registra las advertencias y mensajes de error al cargar canciones de piano personalizadas en el minijuego. 🎹

* **Ubicación:** Carpeta `log` dentro del directorio de instalación de MAS.
* **Ruta de ejemplo:** `<MAS Install>/log/pnm.log`

[Volver arriba ⬆️](#lista-de-archivos)

## 👘 `spj`

Este archivo registra mensajes y errores encontrados al analizar y cargar paquetes de sprites (*spritepacks*). 🎗️

* **Ubicación:** Carpeta `log` dentro del directorio de instalación de MAS.
* **Ruta de ejemplo:** `<MAS Install>/log/spj.log`

[Volver arriba ⬆️](#lista-de-archivos)

## 📥 `mfgen`

Este archivo contiene mensajes del sistema generados cuando Monika se convierte a sí misma en un archivo para que te la lleves de viaje. 📁

* **Ubicación:** Carpeta `log` dentro del directorio de instalación de MAS.
* **Ruta de ejemplo:** `<MAS Install>/log/mfgen.log`

[Volver arriba ⬆️](#lista-de-archivos)

## 📤 `mfread`

Este archivo contiene mensajes del sistema generados cuando devuelves el archivo de Monika a la carpeta para reanudar el juego. 🚪

* **Ubicación:** Carpeta `log` dentro del directorio de instalación de MAS.
* **Ruta de ejemplo:** `<MAS Install>/log/mfread.log`

[Volver arriba ⬆️](#lista-de-archivos)
