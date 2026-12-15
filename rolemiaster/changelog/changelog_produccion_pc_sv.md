****************************************************************************************************
15/12/2026 06:25 - RolemIAster: från Qwen 3.5 till communityns Qwen 3.8 - Beta_v064
****************************************************************************************************
- What's New (SV):
  Sedan den senaste uppdateringen har jag **byggt om RolemIAsters motor från grunden** och gjort **hundratals små ändringar**. En sak är att en scen låter bra; en annan är att spelet gör det som det just har berättat. Det är där jag har lagt mest krut.
  
  För att hitta felen **lät jag flera toppmoderna AI-modeller spela**. De fattade beslut, hamnade i knipa och gav mig mer än nog att göra. Genom att se var en spelomgång gick snett kunde jag hitta roten till buggar som inte gick att fixa genom att bara ändra några meningar.
  
  - 🎲 **Från Qwen 3.5 till communityns Qwen 3.8.** Jag har uppdaterat modellen som leder spelomgångarna lokalt. Storlekarna 2B, 4B och 9B finns kvar.
  - **Ett äventyr som inte startar lämnas inte halvfärdigt.** Spelet fortsätter att svara medan det förbereder den första scenen. Om det inte lyckas starta äventyret skapas ingen halvfärdig spelomgång.
  - **Om inläsningen misslyckas är du kvar där du var.** Om du försöker öppna en annan spelomgång och något går fel finns den du hade öppen fortfarande kvar.
  - **Du kan avbryta medan du väntar på AI:n** utan att stänga spelet.
  - **Karaktärsbladet behåller fördelningen av färdighetspoäng.** Jag har också åtgärdat fall där ett reservimplantat räknades som om du bar det.
  - **Om affären inte går igenom debiteras du inte.** Köp, reparationer och implantat ska inte längre kunna lämna dig utan pengar och utan det ni kom överens om när transaktionen misslyckas.
  - **Berättelsen flyttar inte din karaktär genom magi.** Om spelledaren skickar din karaktär till en plats som inte finns avvisar spelet förflyttningen.

****************************************************************************************************
10/05/2026 02:24 - Test de juego prolongado: acciones conectadas a mecánicas reales - Beta_v063
****************************************************************************************************
- What's New (SV):
  - **🧩 Acciones con consecuencias más realistas**
    - He corregido casos en los que la aventura narraba que habías usado una habilidad, un objeto, un implante o un recurso, pero luego la ficha no siempre reflejaba bien lo ocurrido.
    - A partir de ahora debería notarse mejor cuándo una acción consume aguante, munición o consumibles, cuándo afecta a un enemigo y cuándo el personaje gana progreso por lo que acaba de hacer.
  - **🛒 Comercio y servicios más fiables**
    - Comprar, instalar implantes, usar consumibles y tratar con vendedores debería sentirse más consistente.
    - Si la escena indica que hay un servicio disponible, el juego debería responder mejor con opciones útiles y menos momentos de "vale, ¿y ahora dónde pulso?".
  - **🌍 Fantasía y cyberpunk con identidad más clara**
    - He reducido mezclas raras entre ambientaciones. Los mundos medievales deberían hablar más como mundos medievales, y los mundos cyberpunk deberían apoyarse más en tecnología, implantes, servicios urbanos y equipo propio de su estilo.
    - Esto afecta sobre todo a tiendas, escenas, recursos y detalles del entorno.
  - **🎲 Inicio de partida más agradable**
    - La pantalla entre crear personaje y empezar la historia ya no debería mostrar bloques enormes de información interna.
    - Ahora tiene aspecto de pantalla de carga de rol, cambia según la ambientación y puede mostrar consejos breves del manual mientras prepara la primera escena.
    - También puede preparar una imagen relacionada con el contexto sin hacerte esperar más: si llega a tiempo, aparece; si no, la partida empieza igualmente.
  - **🛡️ Derrota e inconsciencia mejor resueltas**
    - He corregido qué ocurre al llegar a 0 PV según la dificultad.
    - En fácil y normal, el personaje cae inconsciente y la historia continúa con un salto temporal contextual. En difícil, si falla la resistencia, la partida muestra una muerte contextual y una pantalla clara para aceptar y volver a la selección.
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
27/04/2026 18:22 - Delade världar, mer konsekvent onboarding och strid - Beta_v062
****************************************************************************************************
- What's New (SV):
  - **🌍 Delade världar som fungerar bättre**
    - Jag har förbättrat kontinuiteten när flera karaktärer delar samma värld. Spelet återanvänder nu befintliga platser bättre och minskar risken för att skapa "samma zon, men med ett annat namn och en annan hatt".
    - Jag har också korrigerat platsinformationen i väljaren och på karaktärssidan, så att varje karaktär visar sin verkliga position och inte en som tillhör grannen.
  - **👥 Mer konsekventa och mindre splittrade NPC:er**
    - Jag har förstärkt logiken så att en befintlig NPC dyker upp igen som sig själv när det är dags, istället för att återuppfinnas med ett nytt namn, ett nytt ansikte eller ett nytt kort som dykt upp ur dimman.
    - Dessutom borde en fiendskap orsakad av en karaktär inte längre magiskt smitta av sig på alla andra. Om Kaelen blir arg på dig, är tanken att hon ska vara arg på dig... inte på hela mänskligheten.
  - **🎬 Startsekvenser och utforskning med mindre konstigt skådespel**
    - Jag har korrigerat flera fall där berättelsen antydde att någon stod framför dig, men systemet inte kunde stödja det. Nu finns det färre spökförsäljare, färre försvinnande samtalspartners och färre scener som känns som ett budgetexperiment.
    - Jag har också minskat antalet fall där AI:n placerade gåvor, lager eller narrativt innehåll där det inte hörde hemma, särskilt vid ankomster och i tidiga scener.
  - **⚔️ Mer pålitlig strid och beslut**
    - Jag har förstärkt kopplingen mellan utforskning och strid så att inledandet av strid bättre beror på faktiskt närvarande NPC:er och inte på narrativ rökridå.
    - Jag har också korrigerat flera låsningar där scenen fortsatte att vara aktiv, men gränssnittet fastnade i dåliga eller generiska beslut. Mindre "Fortsätt" bara för sakens skull, fler alternativ med verklig mening.
  - **🧬 Mer pålitlig karaktärsskapande och miljöer**
    - Slumpmässig karaktärsskapande är nu stabilare igen och respekterar bättre det biografiska format som spelet förväntar sig.
    - Jag har justerat flera inkonsekvenser i miljöer och resurser så att cyberpunk, fantasy och deras derivat inte blandas som om en medeltida taverna och en hemlig operationssal hade beslutat sig för att hyra samma lokal.

****************************************************************************************************
23/04/2026 03:01 - Spelbarhetskorrigeringar - Beta_v061
****************************************************************************************************
- What's New (SV):
  - **📖 Utforskning med bättre tempo**
    - Jag har förhindrat att utforskningsturner drar med sig regler från andra delar av spelet. Det minskar uppblåsta svar, sällsynta upprepningar och scener som tidigare verkade envisas med att ta ytterligare ett varv när allt redan var sagt.
    - Jag har också finjusterat tonen så att berättandet fortfarande har substans, men utan att förvandlas till en roman i varje interaktion.
  - **🎯 Knappar som stämmer bättre med vad som händer**
    - Jag har korrigerat flera fall där AI:n lämnade gränssnittet med generiska knappar.
    - Spelet återhämtar nu dessa vägar bättre och omvandlar dem till faktiska beslut, så det borde vara färre stunder av "allt är vackert, men var i helvete ska jag klicka".
  - **🦾 Cyberpunk låter och fungerar som cyberpunk igen**
    - Jag har korrigerat blandningen av atmosfär som kunde införa medeltida element vid skapandet av karaktärer i cyberpunk-världar.
    - Jag har också fixat Mänskligheten så att den beräknas och visas korrekt igen, även i världar med egna namn. Om en karaktär har implantat, bör spelet inte längre behandla dem som om deras största problem var att få slut på mana.
  - **💰 Mer pålitlig handel**
    - Jag har sett till att en köpman som beskrivs som sådan återigen känns igen korrekt som säljare av systemet, vilket förhindrar absurda blockeringar vid handel.
    - Dessutom, när man säljer föremål till en generell köpman, är priset nu korrekt igen och inte ett erbjudande som inbjuder till att spara svärdet och tyst lämna.
  - **🎬 Mer konsekventa startsekvenser**
    - Jag har förstärkt konsekvensen i inledande scener när spelet presenterar någon fysiskt framför karaktären, för att minska fall där berättelsen antydde en tydlig närvaro men systemet inte stödde den ordentligt under ytan.

