****************************************************************************************************
15/12/2026 06:25 - RolemIAster: de Qwen 3.5 a Qwen 3.8 de la comunidad - Beta_v064
****************************************************************************************************
- What's New (ES-419):
  Desde la última actualización, he **renovado por completo el motor de RolemIAster** y he hecho **cientos de pequeños cambios**. Una cosa es que una escena suene bien; otra, que el juego haga lo que acaba de contar. Ahí es donde más he trabajado.
  
  Para encontrar los fallos, **puse a jugar a varios modelos de IA de última generación**. Tomaron decisiones, se metieron en líos y me dieron trabajo de sobra. Ver en qué punto se torcía una partida me permitió llegar a la raíz de fallos que no se arreglaban cambiando unas cuantas frases.
  
  - 🎲 **De Qwen 3.5 a Qwen 3.8 de la comunidad.** He actualizado el modelo que dirige las partidas en local. Se mantienen los tamaños 2B, 4B y 9B.
  - **Una aventura que no arranca no se queda a medias.** El juego sigue respondiendo mientras prepara la primera escena. Si no logra iniciarla, no deja una partida a medio crear.
  - **Si falla la carga, sigues donde estabas.** Si intentas abrir otra partida y algo sale mal, la que tenías abierta sigue ahí.
  - **Puedes cancelar la espera de la IA** sin cerrar el juego.
  - **La ficha conserva la distribución de habilidades.** También he corregido casos en los que un implante de repuesto acababa contando como si lo llevaras puesto.
  - **Si el trato no se concreta, no te cobran.** Las compras, las reparaciones y los implantes ya no deberían dejarte sin dinero y sin lo acordado cuando la operación falla.
  - **La narración no mueve tu ficha por arte de magia.** Si el director envía a tu personaje a un lugar que no existe, el juego rechaza ese movimiento.

****************************************************************************************************
10/05/2026 02:24 - Pruebas largas: acciones conectadas a mecánicas reales - Beta_v063
****************************************************************************************************
- What's New (ES-419):
  - **🧩 Acciones con consecuencias más reales**
    - He corregido casos en los que la aventura contaba que habías usado una habilidad, un objeto, un implante o un recurso, pero luego la ficha no siempre reflejaba bien lo ocurrido.
    - A partir de ahora debería notarse mejor cuándo una acción consume aguante, munición o consumibles, cuándo afecta a un enemigo y cuándo el personaje gana progreso por lo que acaba de hacer.
  - **🛒 Comercio y servicios más fiables**
    - Comprar, instalar implantes, usar consumibles y tratar con vendedores debería sentirse más consistente.
    - Si la escena dice que hay un servicio disponible, el juego debería responder mejor con opciones útiles y menos momentos de "vale, ¿y ahora dónde pulso?".
  - **🌍 Fantasía y cyberpunk con identidad más clara**
    - He reducido mezclas raras entre ambientaciones. Los mundos medievales deberían hablar más como mundos medievales, y los mundos cyberpunk deberían apoyarse más en tecnología, implantes, servicios urbanos y equipo propio de su estilo.
    - Esto afecta sobre todo a tiendas, escenas, recursos y detalles del entorno.
  - **🎲 Inicio de partida más agradable**
    - La pantalla entre crear personaje y empezar la historia ya no debería enseñar bloques enormes de información interna.
    - Ahora tiene aspecto de pantalla de carga de rol, cambia según la ambientación y puede mostrar consejos breves del manual mientras prepara la primera escena.
    - También puede preparar una imagen relacionada con el contexto sin hacerte esperar más: si llega a tiempo, aparece; si no, la partida empieza igualmente.
  - **🛡️ Derrota e inconsciencia mejor resueltas**
    - He corregido qué ocurre al llegar a 0 PV según la dificultad.
    - En fácil y normal, el personaje cae inconsciente y la historia continúa con un salto temporal contextual. En difícil, si falla la resistencia, la partida muestra una muerte contextual y una pantalla clara para aceptar y volver a selección.
    - Esto evita que la aventura siga como si nada cuando el personaje ya estaba en el suelo. Que una derrota duela está bien; que el juego la ignore, no tanto.
  - **🧠 Partidas con más memoria**
    - Al cargar una partida o avanzar varios turnos, el juego debería continuar mejor desde lo último que viste en pantalla.
    - También debería recordar mejor la intención real de tus decisiones, reduciendo respuestas que parecen volver atrás o interpretar una opción de forma demasiado genérica.
  - **✂️ Narración más cómoda de leer**
    - He ajustado las respuestas de exploración para que no vuelvan a convertirse en paredes enormes de texto.
    - La narración puede seguir siendo rica, pero debería respirar mejor entre párrafos y ser más amable de leer durante partidas largas.
  - **🧼 Menos restos raros en pantalla**
    - He limpiado casos en los que podían aparecer etiquetas, formatos extraños, opciones duplicadas o textos que no deberían llegar al jugador.
    - En general, la interfaz debería mostrar más aventura y menos costuras.
  - **🔧 Más estabilidad en sesiones largas**
    - He revisado sesiones prolongadas jugando con creación de personaje, comercio, implantes, combate, consumibles, munición, carga de partida y continuidad.
    - El objetivo de este bloque es claro: menos interrupciones, menos incoherencias y más sensación de que lo que haces en la historia tiene peso dentro de la partida.

****************************************************************************************************
27/04/2026 18:22 - Mundos compartidos, incorporación y combate más coherentes - Beta_v062
****************************************************************************************************
- What's New (ES-419):
  - **🌍 Mundos compartidos mucho más sensatos**
    - He mejorado la continuidad cuando varios personajes comparten el mismo mundo. Ahora el juego reutiliza mejor las ubicaciones ya válidas y deja menos margen para inventarse "la misma zona, pero con otro nombre y otro sombrero".
    - También he corregido la información de ubicación en el selector y en la ficha, para que cada personaje muestre su localización real y no una prestada del vecino.
  - **👥 PNJs más coherentes y menos dados al desdoblamiento**
    - He reforzado la lógica para que un PNJ ya existente vuelva a aparecer como él mismo cuando corresponde, en lugar de reinventarse con otro nombre, otra cara o una tarjeta nueva salida de la nada.
    - Además, una enemistad provocada por un personaje ya no debería contaminar a todos los demás de forma mágica. Si Kaelen se enfada contigo, la idea es que se enfade contigo... no con la especie humana entera.
  - **🎬 Entradas de partida y exploración con menos teatro extraño**
    - He corregido varios casos en los que la narración insinuaba que alguien estaba delante de ti, pero el sistema no lo respaldaba. Ahora hay menos vendedores fantasma, menos interlocutores evaporados y menos escenas que parecen una obra experimental sin presupuesto.
    - También he reducido casos en los que la IA colaba regalos, existencias o elementos narrativos donde no correspondía, especialmente en las llegadas y primeras escenas.
  - **⚔️ Combate y decisiones con menos tropiezos**
    - He reforzado la continuidad entre exploración y combate para que la entrada en pelea dependa mejor de PNJs realmente presentes y no de humo narrativo.
    - También he corregido varios atascos donde la escena seguía activa, pero la interfaz caía en decisiones pobres o genéricas. Menos "Continuar" porque sí, más opciones con intención real.
  - **🧬 Creación de personaje y ambientaciones más fiables**
    - La creación aleatoria de personaje vuelve a ser más estable y respeta mejor el formato biográfico que espera el juego.
    - He ajustado varias incoherencias de ambientación y recursos para que cyberpunk, fantasía y sus derivados no se mezclen como si una taberna medieval y un quirófano clandestino hubieran decidido alquilar el mismo local.

****************************************************************************************************
23/04/2026 03:01 - Correcciones de jugabilidad - Beta_v061
****************************************************************************************************
- What's New (ES-419):
  - **📖 Exploración con mejor ritmo**
    - He evitado que los turnos de exploración arrastren reglas de otros momentos del juego. Esto reduce respuestas redundantes, repeticiones extrañas y escenas que antes parecían empeñadas en extenderse cuando ya estaba todo dicho.
    - También he ajustado el tono para que la narración siga teniendo peso, pero sin redactar una novela en cada interacción.
  - **🎯 Botones más coherentes con la situación**
    - He corregido varios casos en los que la IA dejaba a la interfaz con botones genéricos.
    - Ahora el juego recupera mejor esas rutas y las convierte en decisiones reales, así que debería haber menos momentos de "todo muy bonito, pero ¿dónde demonios pulso?".
  - **🦾 Cyberpunk vuelve a sonar y funcionar como cyberpunk**
    - He corregido la mezcla de ambientación que podía introducir elementos medievales al crear personajes en mundos cyberpunk.
    - También he arreglado el cálculo y visualización de la Humanidad, incluso en mundos con nombre propio. Si un personaje lleva implantes, el juego ya no debería tratarlo como si su mayor problema fuera quedarse sin maná.
  - **💰 Comercio más fiable**
    - He hecho que un mercader narrado como tal sea reconocido correctamente como vendedor por el sistema, evitando bloqueos absurdos al intentar comerciar.
    - Además, al vender objetos al comerciante genérico, el precio vuelve a ser el correcto y no una oferta de esas que invitan a guardar la espada y marcharse en silencio.
  - **🎬 Arranques de partida más consistentes**
    - He reforzado la coherencia de las escenas iniciales cuando el juego presenta a alguien físicamente frente al personaje, para reducir casos en los que la narración sugería una presencia clara pero el sistema no la respaldaba adecuadamente.

