****************************************************************************************************
15/12/2026 06:25 - RolemIAster: fra Qwen 3.5 til fellesskapets Qwen 3.8 - Beta_v064
****************************************************************************************************
- What's New (NO):
  Siden forrige oppdatering har jeg **bygget om RolemIAster-motoren fra grunnen av** og gjort **hundrevis av små endringer**. Én ting er at en scene høres bra ut; noe helt annet er at spillet gjør det det nettopp har fortalt. Det er der jeg har lagt ned mest arbeid.
  
  For å finne feilene **lot jeg flere toppmoderne KI-modeller spille**. De tok avgjørelser, havnet i trøbbel og ga meg mer enn nok å gjøre. Ved å se nøyaktig når et spill begynte å gå galt, kunne jeg finne roten til feil som ikke lot seg løse ved å endre noen få setninger.
  
  - 🎲 **Fra Qwen 3.5 til fellesskapets Qwen 3.8.** Jeg har oppdatert modellen som styrer lokale spill. Størrelsene 2B, 4B og 9B er fortsatt tilgjengelige.
  - **Et eventyr som ikke starter, blir ikke stående halvferdig.** Spillet fortsetter å svare mens det gjør klart den første scenen. Hvis det ikke klarer å starte eventyret, oppretter det ikke et halvferdig spill.
  - **Hvis innlastingen mislykkes, fortsetter du der du slapp.** Hvis du prøver å åpne et annet spill og noe går galt, blir det åpne spillet liggende.
  - **Du kan avbryte ventingen på KI-en** uten å lukke spillet.
  - **Karakterarket beholder ferdighetsfordelingen.** Jeg har også rettet tilfeller der et reserveimplantat ble regnet som om du hadde det på deg.
  - **Hvis handelen ikke går i boks, blir du ikke belastet.** Kjøp, reparasjoner og implantater skal ikke lenger etterlate deg uten penger og uten det du avtalte hvis transaksjonen mislykkes.
  - **Fortellingen flytter ikke karakteren din på magisk vis.** Hvis spilllederen sender karakteren din til et sted som ikke finnes, avviser spillet bevegelsen.

****************************************************************************************************
10/05/2026 02:24 - Test de juego ampliado: acciones conectadas a mecánicas reales - Beta_v063
****************************************************************************************************
- What's New (NO):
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
27/04/2026 18:22 - Mer sammenhengende delte verdener, onboarding og kamp - Beta_v062
****************************************************************************************************
- What's New (NO):
  - **🌍 Mer fornuftige delte verdener**
    - Jeg har forbedret kontinuiteten når flere karakterer deler samme verden. Spillet gjenbruker nå bedre eksisterende steder og gir mindre rom for å finne opp «samme område, bare med et annet navn og hatt».
    - Jeg har også korrigert plasseringsinformasjon i velgeren og på profilen, slik at hver karakter viser sin virkelige plassering og ikke en som er lånt fra naboen.
  - **👥 Mer sammenhengende NPC-er og mindre tilbøyelighet til dobbelgjengere**
    - Jeg har styrket logikken slik at en eksisterende NPC dukker opp igjen som seg selv når det er meningen, i stedet for å finne opp en ny med et annet navn, et annet ansikt eller et nytt kort som dukker opp fra intet.
    - Dessuten burde en fiendtlighet forårsaket av én karakter ikke lenger «smitte» til alle andre magisk. Hvis Kaelen blir sint på deg, er meningen at hun skal bli sint på deg… ikke på hele menneskeheten.
  - **🎬 Oppstart og utforskning med mindre rar teater**
    - Jeg har korrigert flere tilfeller der fortellingen antydet at noen sto foran deg, men systemet ikke støttet det under. Nå er det færre spøkelsesselgere, færre forsvinnende samtalepartnere og færre scener som virker som et lavbudsjetts eksperimentelt teaterstykke.
    - Jeg har også redusert tilfeller der AI-en plasserte gaver, lager eller narrative gjenstander der de ikke hørte hjemme, spesielt ved ankomster og innledende scener.
  - **⚔️ Mer feilfri kamp og avgjørelser**
    - Jeg har styrket kontinuiteten mellom utforskning og kamp slik at inngangen til kamp i bedre grad avhenger av faktisk tilstedeværende NPC-er og ikke av narrativ røyk.
    - Jeg har også korrigert flere hikke der scenen fortsatte, men grensesnittet falt inn i dårlige eller generiske avgjørelser. Mindre «Fortsett» bare for å fortsette, mer valg med reell intensjon.
  - **🧬 Mer pålitelig karakteropprettelse og miljøer**
    - Tilfeldig karakteropprettelse er mer stabil igjen og respekterer bedre det biografiske formatet spillet forventer.
    - Jeg har justert flere inkonsekvenser i miljø og ressurser slik at cyberpunk, fantasi og deres derivater ikke blandes som om en middelaldersk taverna og en hemmelig operasjonssal hadde bestemt seg for å leie samme lokale.

****************************************************************************************************
23/04/2026 03:01 - Forbedringer av spillmekanikken - Beta_v061
****************************************************************************************************
- What's New (NO):
  - **📖 Utforskning med bedre flyt**
    - Jeg har forhindret at utforskningsrunder drar med seg regler fra andre deler av spillet. Dette reduserer oppblåste svar, merkelige repetisjoner og scener som tidligere virket fastlåste i en evig loop når alt allerede var sagt.
    - Jeg har også justert tonen slik at narrativet beholder dybden, uten at det føles som å skrive en roman for hver eneste interaksjon.
  - **🎯 Knappene er nå mer kontekstsensitive**
    - Jeg har rettet opp flere tilfeller der KI-en etterlot grensesnittet med generiske knapper.
    - Nå henter spillet bedre inn disse stiene og konverterer dem til faktiske valg, så det bør bli færre øyeblikk med "veldig fint, men hvor i alle dager skal jeg trykke".
  - **🦾 Cyberpunk høres ut og fungerer som cyberpunk igjen**
    - Jeg har rettet opp i miksen av settinger som kunne snike inn middelalderske elementer når man opprettet karakterer i cyberpunk-verdener.
    - Jeg har også fikset Humanity-systemet slik at det beregnes og vises korrekt igjen, selv i unike verdener. Hvis en karakter har implantater, bør ikke spillet lenger behandle dem som om deres største problem er at de har gått tom for mana.
  - **💰 Mer pålitelig handel**
    - Jeg har sørget for at en kjøpmann som blir beskrevet som sådan, nå gjenkjennes korrekt som selger av systemet, noe som forhindrer absurde låsninger ved åpning av en handelsmeny.
    - I tillegg er prisen nå korrekt igjen ved salg av gjenstander til den generiske handelsmannen, i stedet for slike tilbud som bare inviterer deg til å legge fra deg sverdet og gå i stillhet.
  - **🎬 Mer konsistent spillstart**
    - Jeg har styrket sammenhengen i startscenene når spillet introduserer noen fysisk foran karakteren, for å redusere tilfeller der fortellingen antydet en klar tilstedeværelse som systemet ikke støttet godt nok under panseret.

