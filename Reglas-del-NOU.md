# 🃏 Reglas del NOU

Esta página explica las reglas y la API del juego de cartas NOU (el equivalente a UNO en MAS). 🎴

### 🔓 Cómo desbloquear

Recibirás una pista dentro del juego, tras lo cual aparecerá una carta con las instrucciones físicas dentro de la carpeta `characters/` del directorio de MAS. 📩

### 📝 Reglas básicas del NOU

* **Objetivo:** Descartar todas las cartas de tu mano antes que tu oponente. 🏆
* **Puntuación:** Cada ronda otorga al ganador una cantidad de [puntos](Reglas-del-NOU#tabla-de-costo-de-cartas) equivalente a la suma de los valores de las cartas que le queden al oponente en la mano.
  - Es posible ganar una ronda pero no sumar puntos si el oponente no tiene cartas de valor acumulable, y viceversa.
  - El primer jugador en alcanzar la meta de puntos (200 por defecto) gana la partida.
* > [!IMPORTANT]
  > **Antes** de jugar tu penúltima carta (es decir, antes de colocarla en el montón de descarte, quedándote con una sola carta en la mano), el jugador **debe decir "NOU"**.
  > * Si lo olvidas y tu oponente te descubre antes de jugar su carta, te penalizará haciéndote robar **2 cartas** de la pila.
  > * Solo se puede penalizar al oponente **antes** de jugar una carta en tu turno.
* Si en tu turno no puedes (o no quieres) jugar ninguna carta que coincida en número, color o símbolo, debes robar una carta de la pila.
  - No estás obligado a jugar la carta robada en ese momento y puedes simplemente pasar el turno.
* Por defecto, los jugadores pueden **reflejar** (*reflect*, nota: **no** acumular) ciertas cartas de acción si tienen una carta correspondiente en su mano. Ver la [Tabla de reflejo de cartas](Reglas-del-NOU#tabla-de-reflejo-de-cartas).
* Por defecto, solo puedes jugar un *Roba 4* (Draw 4) si **no** tienes cartas en tu mano que coincidan con el color actual de la pila de descarte. ⚠️

#### 📊 Tabla de costo de cartas

| Cartas Numéricas (0-9) | Cartas de Acción (Reversa, Salto, Roba 2) | Comodines / Roba 4 |
| :----------: | :----------: | :--------: |
| Valor de la carta | 20 puntos | 50 puntos |

#### 🔀 Tabla de reflejo de cartas

| La carta ↓ se puede reflejar usando → | Reversa | Salto | Roba 2 | Roba 4 |
| :---------------------: | :-----: | :---------: | :---------: | :----: |
| **Reversa** | Cualquiera | | | |
| **Salto** | | Mismo color | | |
| **Roba 2** | | | Cualquiera | |
| **Roba 4** | | | Mismo color | |

### ⚙️ Reglas de la casa del NOU (House Rules)

Es posible ajustar la configuración del juego para cambiar la experiencia:

* 🎯 **Puntos de victoria:** Cambia la meta de puntos para ganar la partida. *(Por defecto: 200 puntos)*
* 🃏 **Cartas iniciales:** Modifica el número de cartas con las que inicia cada jugador. *(Por defecto: 7 cartas)*
* ➕ **Roba 2 acumulables (Stackable):** Permite que los efectos de *Roba 2* o *Roba 4* se acumulen consecutivamente mediante reflejos. El jugador que no pueda reflejar la carta acumulada deberá robar la suma total de las cartas. *(Por defecto: `False`)*
* 🔓 **Roba 4 sin restricciones:** Permite jugar una carta de *Roba 4* en cualquier momento, incluso si tienes cartas del color actual en juego. *(Por defecto: `False`)*
* 🌀 **Caos de Reflejo (Reflect Chaos):** Hace que la partida sea más caótica facilitando las reglas de reflejo:
  - Se puede reflejar cualquier *Salto* con un *Salto* de cualquier color.
  - Se puede reflejar un *Roba 2* usando un *Roba 4*.
  - Se puede reflejar un *Roba 4* usando otro *Roba 4*.
  - *(Por defecto: `False`)*

#### 🌀 Tabla de reflejo de cartas (con *Caos de Reflejo* activado)

| La carta ↓ se puede reflejar usando → | Reversa | Salto | Roba 2 | Roba 4 |
| :---------------------: | :-----: | :--: | :---------: | :----: |
| **Reversa** | Cualquiera | | | |
| **Salto** | | Cualquiera | | |
| **Roba 2** | | | Cualquiera | Cualquiera |
| **Roba 4** | | | Mismo color | Cualquiera |

### 💻 API de Reglas de la Casa del NOU

#### Claves utilizadas actualmente:
* `points_to_win`
* `starting_cards`
* `stackable_d2`
* `unrestricted_wd4`
* `reflect_chaos`

#### Funciones de Python:
* `mas_nou.get_house_rule(rule_key)`: Retorna el valor actual de una regla de la casa.
* `mas_nou.set_house_rule(rule_key, value)`: Establece un nuevo valor para una regla de la casa.
* `mas_nou.reverse_house_rule(rule_key)`: *(ÚNICAMENTE PARA BOOLEANOS)* Invierte el valor actual de una regla.
* `mas_nou.get_default_house_rules()`: Retorna un diccionario (`dict`) con las reglas por defecto y sus valores.
* `mas_nou.are_default_house_rules()`: Comprueba si las reglas de la sesión actual coinciden con las predeterminadas.
* `mas_nou.update_house_rules(force=False)`: Actualiza las variables de `persistent` en caso de que se añadan nuevas reglas de la casa tras una actualización.
