****************************************************************************************************
15/12/2026 06:25 - RolemIAster: fra Qwen 3.5 til fællesskabets Qwen 3.8 - Beta_v064
****************************************************************************************************
- What's New (DA):
  Siden den seneste opdatering har jeg **bygget RolemIAsters motor helt om** og foretaget **hundredvis af små ændringer**. Det er én ting, at en scene lyder godt; noget andet er, at spillet gør det, det lige har fortalt. Det er dér, jeg har lagt størstedelen af arbejdet.
  
  For at finde fejlene **lod jeg flere af de nyeste AI-modeller spille**. De traf beslutninger, kom i problemer og gav mig masser at tage fat på. Ved at se, hvor et spil gik skævt, kunne jeg finde roden til fejl, som ikke kunne løses ved bare at ændre et par sætninger.
  
  - 🎲 **Fra Qwen 3.5 til fællesskabets Qwen 3.8.** Jeg har opdateret modellen, der styrer spil lokalt. Størrelserne 2B, 4B og 9B er stadig tilgængelige.
  - **Et eventyr, der ikke starter, bliver ikke hængende halvvejs.** Spillet reagerer stadig, mens det forbereder den første scene. Hvis det ikke kan starte eventyret, efterlader det ikke et halvfærdigt spil.
  - **Hvis indlæsningen mislykkes, fortsætter du, hvor du slap.** Hvis du prøver at åbne et andet spil, og noget går galt, bliver det spil, du havde åbent, liggende.
  - **Du kan annullere AI'ens ventetid** uden at lukke spillet.
  - **Karakterarket bevarer fordelingen af færdigheder.** Jeg har også rettet tilfælde, hvor et reserveimplantat blev talt med, som om du havde det på.
  - **Hvis handlen ikke går igennem, bliver du ikke opkrævet.** Køb, reparationer og implantater burde ikke længere efterlade dig uden penge og uden det aftalte, hvis handlen mislykkes.
  - **Fortællingen flytter ikke din karakter ved et trylleslag.** Hvis spillederen sender din karakter hen til et sted, der ikke findes, afviser spillet bevægelsen.

****************************************************************************************************
10/05/2026 02:24 - Test de juego prolongados: acciones conectadas a mecánicas reales - Beta_v063
****************************************************************************************************
- What's New (DA):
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
27/04/2026 18:22 - Fælles verdener, onboarding og kamp mere sammenhængende - Beta_v062
****************************************************************************************************
- What's New (DA):
  - **🌍 Fælles verdener, der giver meget mere mening**
    - Jeg har forbedret kontinuiteten, når flere karakterer deler den samme verden. Spillet genbruger nu bedre eksisterende steder og giver mindre spillerum for at opfinde "det samme område, men med et andet navn og en anden hat".
    - Jeg har også rettet op på placeringsinformationen i vælgeren og på karakterkortet, så hver karakter viser sin faktiske placering og ikke en lånt fra naboen.
  - **👥 Mere sammenhængende NPC'er og mindre tilbøjelige til at fordoble sig**
    - Jeg har styrket logikken, så en eksisterende NPC dukker op igen som sig selv, når det er meningen, i stedet for at opfinde sig selv med et andet navn, et andet ansigt eller et nyt kort ud af det blå.
    - Desuden bør en fjendtlighed fremprovokeret af én karakter ikke længere smitte alle andre som ved et trylleslag. Hvis Kaelen bliver vred på dig, er meningen, at han bliver vred på dig... ikke på hele menneskeheden.
  - **🎬 Startscener og udforskning med mindre underlig teater**
    - Jeg har rettet flere tilfælde, hvor fortællingen antydede, at nogen stod foran dig, men systemet ikke understøttede det. Nu er der færre spøgelsesforhandlere, færre forsvindende samtalepartnere og færre scener, der ligner et eksperimentelt teaterstykke uden budget.
    - Jeg har også reduceret tilfælde, hvor AI'en placerede gaver, inventar eller narrative genstande, hvor de ikke hørte hjemme, især ved ankomster og indledende scener.
  - **⚔️ Kamp og beslutninger med færre snublesten**
    - Jeg har styrket kontinuiteten mellem udforskning og kamp, så kampopstart afhænger bedre af faktisk tilstedeværende NPC'er og ikke af narrativ røg.
    - Jeg har også rettet flere fastlåste situationer, hvor scenen fortsatte, men brugergrænsefladen faldt tilbage til dårlige eller generiske valg. Mindre "Fortsæt" for ingenting, flere valg med reel hensigt.
  - **🧬 Karakteroprettelse og mere pålidelige omgivelser**
    - Tilfældig karakteroprettelse er igen mere stabil og respekterer bedre det biografiske format, spillet forventer.
    - Jeg har justeret flere uoverensstemmelser i omgivelser og ressourcer, så cyberpunk, fantasy og deres derivater ikke blandes, som om en middelalderlig kro og en hemmelig operationsstue havde besluttet at leje samme lokale.

****************************************************************************************************
23/04/2026 03:01 - Gameplay-rettelser - Beta_v061
****************************************************************************************************
- What's New (DA):
  - **📖 Mere velafbalanceret udforskning**
    - Jeg har forhindret udforskningsture i at trække regler med fra andre dele af spillet. Det reducerer oppustede svar, mærkelige gentagelser og scener, der før virkede fast besluttede på at tage en ekstra runde, når alt allerede var sagt.
    - Jeg har også finjusteret tonen, så fortællingen stadig har substans, uden at det føles som om, vi skriver en roman ved hver interaktion.
  - **🎯 Knapper der passer bedre til situationen**
    - Jeg har rettet flere tilfælde, hvor AI'en efterlod interfacet med generiske knapper.
    - Nu genkender spillet disse stier bedre og omdanner dem til reelle valg, så der burde være færre øjeblikke af “rigtig fint alt sammen, men hvor pokker trykker jeg henne?”.
  - **🦾 Cyberpunk lyder og fungerer igen som cyberpunk**
    - Jeg har rettet blandingen af settings, der kunne snige middelalderlige elementer ind, når man skaber figurer i cyberpunk-verdener.
    - Jeg har også fikset Humanity (menneskelighed), så den beregnes og vises korrekt igen, selv i verdener med deres egne navne. Hvis en figur har implantater, bør spillet ikke længere behandle dem, som om deres største problem er at løbe tør for mana.
  - **💰 Mere pålidelig handel**
    - Jeg har sørget for, at en købmand, der er beskrevet som sådan, igen bliver korrekt genkendt som sælger af systemet, hvilket undgår absurde blokeringer ved åbning af handel.
    - Desuden er prisen ved salg af genstande til den generiske købmand nu korrekt igen, fremfor de tilbud der mest af alt indbyder til at stikke sværdet i skeden og gå i stilhed.
  - **🎬 Mere konsistent start på spillet**
    - Jeg har styrket sammenhængen i startscenerne, når spillet præsenterer nogen fysisk foran figuren, for at reducere tilfælde, hvor fortællingen antydede en klar tilstedeværelse, men hvor systemet ikke understøttede det ordentligt i baggrunden.

