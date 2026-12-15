****************************************************************************************************
15/12/2026 06:25 - RolemIAster: de la Qwen 3.5 la Qwen 3.8 a comunității - Beta_v064
****************************************************************************************************
- What's New (RO):
  De la ultima actualizare, **am refăcut din temelii motorul RolemIAster** și am făcut **sute de mici modificări**. Una e ca o scenă să sune bine; alta e ca jocul să facă ceea ce tocmai a povestit. Aici am intervenit cel mai mult.
  
  Pentru a găsi problemele, **am pus mai multe modele de IA de ultimă generație să joace**. Au luat decizii, au intrat în bucluc și mi-au lăsat destul de mult de lucru. Să văd în ce punct o lua jocul razna m-a ajutat să găsesc cauza unor probleme care nu se rezolvau schimbând câteva replici.
  
  - 🎲 **De la Qwen 3.5 la Qwen 3.8 a comunității.** Am actualizat modelul care conduce sesiunile de joc local. Sunt disponibile în continuare versiunile de 2B, 4B și 9B.
  - **O aventură care nu pornește nu rămâne începută pe jumătate.** Jocul continuă să răspundă în timp ce pregătește prima scenă. Dacă nu reușește să o pornească, nu lasă în urmă o partidă creată pe jumătate.
  - **Dacă încărcarea eșuează, continui de unde ai rămas.** Dacă încerci să deschizi altă partidă și ceva nu merge bine, partida pe care o aveai deschisă rămâne acolo.
  - **Poți anula așteptarea IA-ului** fără să închizi jocul.
  - **Fișa păstrează distribuția abilităților.** Am corectat și situațiile în care un implant de rezervă era considerat ca și cum l-ai fi purtat.
  - **Dacă înțelegerea nu se încheie, nu plătești.** Cumpărăturile, reparațiile și implanturile nu ar trebui să te mai lase fără bani și fără ceea ce ai convenit atunci când tranzacția eșuează.
  - **Narațiunea nu-ți mută fișa prin magie.** Dacă directorul încearcă să-ți trimită personajul într-un loc care nu există, jocul respinge mutarea.

****************************************************************************************************
10/05/2026 02:24 - Test de larga duración: acciones conectadas a mecánicas reales - Beta_v063
****************************************************************************************************
- What's New (RO):
  - **🧩 Acciones con consecuencias más realistas**
    - He corregido casos en los que la aventura contaba que habías usado una habilidad, un objeto, un implante o un recurso, pero luego la ficha no siempre reflejaba bien lo ocurrido.
    - A partir de ahora debería notarse mejor cuándo una acción consume aguante, munición o consumibles, cuándo afecta a un enemigo y cuándo el personaje gana progreso por lo que acaba de hacer.
  - **🛒 Comercio y servicios más fiables**
    - Comprar, instalar implantes, usar consumibles y tratar con vendedores debería sentirse más consistente.
    - Si la escena indica que hay un servicio disponible, el juego debería responder mejor con opciones útiles y menos momentos de "vale, ¿y ahora dónde pulso?".
  - **🌍 Fantasía y cyberpunk con identidad más clara**
    - He reducido mezclas extrañas entre ambientaciones. Los mundos medievales deberían sonar más como mundos medievales, y los mundos cyberpunk deberían apoyarse más en tecnología, implantes, servicios urbanos y equipo propio de su estilo.
    - Esto afecta principalmente a tiendas, escenas, recursos y detalles del entorno.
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
27/04/2026 18:22 - Lumi mai coerente, onboarding și luptă - Beta_v062
****************************************************************************************************
- What's New (RO):
  - **🌍 Lumi partajate mult mai sensate**
    - Am îmbunătățit continuitatea atunci când mai multe personaje partajează aceeași lume. Jocul refolosește acum mai bine locațiile deja valide și lasă mai puțin loc pentru a inventa „aceeași zonă, dar cu alt nume și alt pălărie”.
    - Am corectat, de asemenea, informațiile despre locație în selector și pe fișă, astfel încât fiecare personaj să își afișeze locația reală și nu una împrumutată de la vecin.
  - **👥 NPC-uri mai coerente și mai puțin predispuse la dublare**
    - Am întărit logica pentru ca un NPC existent să reapară ca el însuși atunci când este cazul, în loc să se reinventeze cu alt nume, altă față sau o carte nouă ieșită din ceață.
    - În plus, o dușmănie provocată de un personaj nu ar trebui să îi contamineze pe toți ceilalți prin magie. Dacă Kaelen se supără pe tine, ideea este să se supere pe tine... nu pe întreaga specie umană.
  - **🎬 Intrări în joc și explorare cu mai puțin teatru ciudat**
    - Am corectat mai multe cazuri în care narațiunea sugera că cineva era în fața ta, dar sistemul nu o susținea. Acum există mai puțini vânzători fantomatici, mai puțini interlocutori evaporați și mai puține scene care par o piesă experimentală fără buget.
    - Am redus, de asemenea, cazurile în care AI-ul introducea cadouri, stocuri sau obiecte narative unde nu era cazul, în special la sosiri și în scenele de început.
  - **⚔️ Luptă și decizii cu mai puține poticneli**
    - Am întărit continuitatea dintre explorare și luptă, astfel încât intrarea în luptă să depindă mai bine de NPC-urile efectiv prezente și nu de fum narativ.
    - Am corectat, de asemenea, mai multe blocaje în care scena continua să ruleze, dar interfața cădea în decizii slabe sau generice. Mai puțin „Continuă” de dragul continuării, mai multe opțiuni cu intenție reală.
  - **🧬 Creare de personaje și ambientări mai fiabile**
    - Crearea aleatorie de personaje este din nou mai stabilă și respectă mai bine formatul biografic pe care îl așteaptă jocul.
    - Am ajustat mai multe inconsecvențe de ambientare și resurse, astfel încât cyberpunk, fantezie și derivatele lor să nu se amestece ca și cum o tavernă medievală și un cabinet clandestin ar fi decis să închirieze același spațiu.

****************************************************************************************************
23/04/2026 03:01 - Corecții de gameplay - Beta_v061
****************************************************************************************************
- What's New (RO):
  - **📖 Explorare cu un ritm mai bun**
    - Am împiedicat rundele de explorare să preia reguli din alte momente ale jocului. Acest lucru reduce răspunsurile redundante, repetițiile ciudate și scenele care păreau că insistă să continue chiar și atunci când totul fusese deja spus.
    - De asemenea, am ajustat tonul pentru ca narațiunea să rămână densă, dar fără a scrie un roman întreg la fiecare interacțiune.
  - **🎯 Butoane mai coerente cu ceea ce se întâmplă**
    - Am corectat diverse cazuri în care AI-ul lăsa interfața blocată pe butoane generice.
    - Acum jocul recuperează mai bine acele rute și le transformă în decizii reale, deci ar trebui să existe mai puține momente de tipul „foarte frumos totul, dar pe ce naiba apăs”.
  - **🦾 Cyberpunk-ul sună și funcționează din nou ca cyberpunk**
    - Am corectat mixul de ambientare care putea strecura elemente medievale în timpul creării personajelor în lumi cyberpunk.
    - Am reparat și Umanitatea, astfel încât să fie calculată și afișată corect, chiar și în lumile cu nume propriu. Dacă un personaj are implanturi, jocul nu ar mai trebui să îl trateze ca și cum cea mai mare problemă a sa ar fi epuizarea manei.
  - **💰 Comerț mai fiabil**
    - Am făcut ca un comerciant descris ca atare să fie recunoscut corect ca vânzător de către sistem, evitând blocajele absurde la deschiderea unui magazin.
    - În plus, la vânzarea obiectelor către comerciantul generic, prețul este din nou cel corect și nu o ofertă de tipul celor care te îndeamnă să pui sabia în teacă și să pleci în liniște.
  - **🎬 Începuturi de partidă mai consistente**
    - Am întărit coerența scenelor inițiale atunci când jocul prezintă pe cineva fizic în fața personajului, pentru a reduce cazurile în care narațiunea sugera o prezență clară, dar sistemul nu o susținea bine în fundal.

