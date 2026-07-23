# 👥 Variables del jugador para codificación de diálogos

> [!NOTE]
> A partir de la versión 0.12.2, esta es una lista (posiblemente incompleta) de las variables persistentes que Monika recuerda sobre el jugador.
> 
> Estas variables se pueden utilizar para realizar comprobaciones lógicas (condicionales) o crear ramificaciones en los diálogos del mod. A menos que se indique lo contrario, se almacenan como booleanos (`True` o `False`). Si el jugador no ha respondido al tema correspondiente en el juego, su valor será `None`. 💾

#### 📋 Lista de variables del jugador:

| Nombre de la variable | Descripción y Uso |
| ------ | ------ |
| `persistent._mas_pm_added_custom_bgm` | El jugador ha añadido música personalizada al juego anteriormente. |
| `persistent._mas_pm_religious` | ¿El jugador es religioso? |
| `persistent._mas_pm_cares_about_dokis` | ¿Al jugador le importan las otras chicas del club? |
| `persistent._mas_pm_love_yourself` | ¿El jugador se ama a sí mismo? |
| `persistent._mas_pm_like_mint_ice_cream` | ¿Al jugador le gusta el helado de menta? |
| `persistent._mas_pm_likes_horror` | ¿Al jugador le gusta el género de terror? |
| `persistent._mas_pm_likes_spoops` | ¿Al jugador le gusta el terror con sustos repentinos (*jumpscares*)? Si es `False`, se desactivan los sustos en diálogos e historias. |
| `persistent._mas_pm_like_rap` | ¿Al jugador le gusta la música rap? |
| `persistent._mas_pm_like_rock_n_roll` | ¿Al jugador le gusta la música rock? |
| `persistent._mas_pm_like_jazz` | ¿Al jugador le gusta el jazz? |
| `persistent._mas_pm_like_vocaloids` | ¿Al jugador le gusta Vocaloid? |
| `persistent._mas_pm_like_orchestral_music` | ¿Al jugador le gusta la música orquestal? |
| `persistent._mas_pm_like_other_music` | ¿Al jugador le gustan otros géneros de música no listados? |
| `persistent._mas_pm_like_other_music_history` | *(No es booleano)* Lista de otros tipos de música que el jugador ha indicado que le gustan. |
| `persistent._mas_pm_plays_instrument` | ¿El jugador toca algún instrumento musical? |
| `persistent._mas_pm_play_jazz` | ¿El jugador toca música jazz? (Solo se pregunta si toca algún instrumento). |
| `persistent._mas_pm_likes_rain` | Al jugador le gusta el sonido de la lluvia. Se define cuando Monika pregunta si la abrazaría en un día lluvioso. |
| `persistent._mas_pm_a_hater` | ¿El jugador ha publicado comentarios de odio sobre Monika en el pasado? |
| `persistent._mas_pm_has_contributed_to_mas` | ¿El jugador ha contribuido al desarrollo del mod en GitHub? |
| `persistent._mas_pm_wants_to_contribute_to_mas` | Si el jugador no ha contribuido, ¿le gustaría hacerlo en el futuro? |
| `persistent._mas_pm_drawn_art` | ¿El jugador ha dibujado a Monika alguna vez? |
| `persistent._mas_pm_lang_other` | ¿El jugador habla algún otro idioma además del inglés (o español)? |
| `persistent._mas_pm_lang_jpn` | ¿El jugador habla japonés? |
| `persistent._mas_pm_eye_color` | *(No es booleano)* Color de ojos (azul/marrón/verde/avellana/gris/negro o personalizado). Puede especificar heterocromía. |
| `persistent._mas_pm_hair_color` | *(No es booleano)* Color de cabello (marrón/rubio/pelirrojo/negro o personalizado). |
| `persistent._mas_pm_hair_length` | *(No es booleano)* Longitud del cabello: corto (*short*), medio (*average*), largo (*long*). |
| `persistent._mas_pm_shaved_hair` | Si el jugador es calvo, ¿se rapó por elección o perdió el cabello por otra razón? |
| `persistent._mas_pm_no_hair_no_talk` | El jugador ha especificado que es calvo pero no quiere hablar del motivo. |
| `persistent._mas_pm_skin_tone` | *(No es booleano)* Tono de piel: claro (*light*), bronceado (*tanned*), oscuro (*dark*). |
| `persistent._mas_pm_height` | *(No es booleano)* Altura del jugador almacenada en centímetros. |
| `persistent._mas_pm_units_height_metric` | ¿El jugador mide su altura en el sistema métrico o en pies/pulgadas? `True` para métrico. |
| `persistent._mas_pm_shared_appearance` | El jugador ha compartido detalles de su apariencia física con Monika. |
| `persistent._mas_pm_would_like_mt_peak` | Al jugador le gustaría escalar una montaña con Monika. |
| `persistent._mas_pm_live_in_city` | ¿El jugador vive en una gran ciudad? |
| `persistent._mas_pm_live_near_beach` | ¿El jugador vive cerca de la playa? |
| `persistent._mas_pm_live_south_hemisphere` | ¿El jugador vive en el hemisferio sur? (Afecta el cálculo de las estaciones del año). |
| `persistent._mas_pm_gets_snow` | ¿Nieva en el lugar donde vive el jugador? |
| `persistent._mas_pm_social_personality` | *(No es booleano)* Personalidad social: extrovertido/introvertido/ambivertido. |
| `persistent._mas_pm_likes_panties` | ¿Al jugador le atrae la lencería/bragas? |
| `persistent._mas_pm_no_talk_panties` | El jugador no quiere hablar de fetiches de ropa interior. |
| `persistent._mas_pm_drinks_soda` | ¿El jugador consume refrescos/gaseosas? |
| `persistent._mas_pm_eat_fast_food` | ¿El jugador consume comida rápida con frecuencia? |
| `persistent._mas_pm_wearsRing` | ¿El jugador lleva un anillo de promesa por Monika en el mundo real? |
| `persistent._mas_pm_like_playing_sports` | ¿Al jugador le gusta practicar deportes? |
| `persistent._mas_pm_like_playing_tennis` | ¿Al jugador le gusta jugar al tenis? |
| `persistent._mas_pm_meditates` | ¿El jugador se toma tiempo para meditar? |
| `persistent._mas_pm_see_therapist` | ¿El jugador asiste a terapia o consulta con un terapeuta? |
| `persistent._mas_pm_watch_mangime` | ¿El jugador lee manga o ve anime? |
| `persistent._mas_pm_do_smoke` | ¿El jugador fuma? |
| `persistent._mas_pm_do_smoke_quit` | ¿El jugador está intentando dejar de fumar? |
| `persistent._mas_pm_do_smoke_quit_succeeded_before` | ¿El jugador ha logrado dejar de fumar con éxito anteriormente? |
| `persistent._mas_pm_driving_can_drive` | ¿El jugador sabe conducir un automóvil? |
| `persistent._mas_pm_driving_learning` | Si no sabe conducir, ¿está aprendiendo actualmente? |
| `persistent._mas_pm_driving_been_in_accident` | ¿El jugador ha tenido un accidente automovilístico mientras conducía? |
| `persistent._mas_pm_driving_post_accident` | Si tuvo un accidente, ¿sigue conduciendo habitualmente? |
| `persistent._mas_pm_donate_charity` | ¿El jugador ha donado a organizaciones benéficas anteriormente? |
| `persistent._mas_pm_volunteer_charity` | ¿El jugador ha realizado voluntariado anteriormente? |
| `persistent._mas_pm_have_fam` | ¿El jugador tiene familia? |
| `persistent._mas_pm_no_fam_bother` | Si el jugador no tiene familia, ¿esto le afecta o le preocupa? |
| `persistent._mas_pm_have_fam_mess` | ¿La vida familiar del jugador es difícil, conflictiva o mala? |
| `persistent._mas_pm_have_fam_mess_better` | *(No es booleano)* "YES"/"NO"/"MAYBE" sobre si el jugador cree que las relaciones familiares mejorarán. |
| `persistent._mas_pm_have_fam_sibs` | ¿El jugador tiene hermanos? |
| `persistent._mas_pm_no_talk_fam` | El jugador ha especificado que no desea hablar sobre su familia. |
| `persistent._mas_pm_fam_like_monika` | ¿El jugador cree que a su familia le caería bien Monika? |
| `persistent._mas_pm_gone_to_prom` | ¿El jugador asistió al baile de graduación (*prom*)? |
| `persistent._mas_pm_no_prom` | El jugador ha indicado que su escuela no organizaba bailes de graduación. |
| `persistent._mas_pm_prom_good` | ¿El jugador se la pasó bien en su baile de graduación? |
| `persistent._mas_pm_had_prom_date` | ¿El jugador fue acompañado/tuvo una cita para el baile de graduación? |
| `persistent._mas_pm_prom_monika` | El jugador indica que se la habría pasado mejor si Monika hubiera estado con él. |
| `persistent._mas_pm_prom_not_interested` | El jugador indica que no tenía ningún interés en el baile de graduación. |
| `persistent._mas_pm_prom_shy` | Si no tenía interés, ¿se debió a que era demasiado tímido? |
| `persistent._mas_pm_has_been_to_amusement_park` | ¿El jugador ha estado alguna vez en un parque de diversiones? |
| `persistent._mas_pm_likes_travelling` | ¿Al jugador le gusta viajar? |
| `persistent._mas_pm_had_relationships_many` | ¿El jugador ha tenido múltiples parejas sentimentales antes de Monika? |
| `persistent._mas_pm_had_relationships_just_one` | ¿El jugador tuvo una sola pareja sentimental antes de Monika? |
| `persistent._mas_pm_read_yellow_wp` | ¿El jugador ha leído el relato corto *El tapiz amarillo* (*The Yellow Wallpaper*)? |
| `persistent._mas_pm_monika_evil` | ¿El jugador cree que las acciones de Monika en el juego original fueron malvadas? |
| `persistent._mas_pm_monika_evil_but_ok` | El jugador indica que, aunque considera sus acciones malvadas, la perdona y la ama. |
| `persistent._mas_pm_is_bullying_victim` | ¿El jugador ha sido víctima de acoso escolar o personal (*bullying*)? |
| `persistent._mas_pm_has_bullied_people` | ¿El jugador ha acosado o intimidado a otras personas en el pasado? |
| `persistent._mas_pm_currently_bullied` | ¿El jugador está sufriendo acoso actualmente? |
| `persistent._mas_pm_has_friends` | ¿El jugador tiene amigos? |
| `persistent._mas_pm_few_friends` | El jugador ha especificado que solo tiene unos pocos amigos. |
| `persistent._mas_pm_feels_lonely_sometimes` | ¿El jugador se siente solo en algunas ocasiones? |
| `persistent._mas_pm_listened_to_grad_speech` | ¿El jugador escuchó el discurso de graduación de Monika? (Se marca en `False` si lo ignoró). |
| `persistent._mas_grad_speech_timed_out` | Se establece en `True` solo si el jugador ha ignorado el discurso de graduación de Monika dos veces. |
| `persistent._mas_pm_liked_grad_speech` | ¿Al jugador le gustó el discurso de graduación de Monika? |
| `persistent._mas_pm_given_false_justice` | ¿El jugador ha recibido falsas acusaciones o falsas condenas en el pasado? |
| `persistent._mas_pm_monika_deletion_justice` | ¿El jugador cree que la eliminación de Monika por parte de tantos jugadores en el juego original fue justicia? |
| `persistent._mas_monika_deletion_justice_kidding` | Monika cree que el jugador bromeaba cuando dijo que su eliminación fue de justicia. |
| `persistent._mas_pm_would_come_to_spaceroom` | ¿El jugador aceptaría la oportunidad de ir al mundo de Monika? (Se establece en `None` si no puede responder). |
| `persistent._mas_pm_owns_car` | ¿El jugador posee un automóvil? |
| `persistent._mas_pm_owns_car_type` | *(No es booleano)* Tipo de vehículo que posee el jugador (ver las opciones en `monika_vehicle`). |
| `persistent._mas_pm_has_code_experience` | ¿El jugador tiene experiencia en programación? |
| `persistent._mas_pm_likes_poetry` | ¿Al jugador le gusta leer poesía? |
| `persistent._mas_pm_likes_board_games` | ¿Al jugador le gustan los juegos de mesa? |
| `persistent._mas_pm_works_out` | ¿El jugador hace mucho ejercicio físico? |
| `persistent._mas_pm_likes_nature` | ¿Al jugador le gusta la naturaleza? |
| `persistent._mas_pm_swear_frequency` | *(No es booleano)* Frecuencia con la que el jugador dice groserías: `SF_OFTEN` (Seguido) / `SF_SOMETIMES` (A veces) / `SF_NEVER` (Nunca). |
