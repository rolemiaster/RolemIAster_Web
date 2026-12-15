****************************************************************************************************
15/12/2026 06:25 - RolemIAster: Qwen 3.5-től a közösségi Qwen 3.8-ig - Beta_v064
****************************************************************************************************
- What's New (HU):
  Az előző frissítés óta **alaposan átdolgoztam a RolemIAster motorját**, és **több száz kisebb változtatást** hajtottam végre. Az egy dolog, hogy jól hangzik egy jelenet; az viszont más, hogy a játék azt teszi-e, amiről épp mesélt. Ezen a téren nyúltam bele a legtöbbet.
  
  A hibák felderítéséhez **több csúcskategóriás MI-modellt is leültettem játszani**. Döntéseket hoztak, bajba keveredtek, és bőven adtak nekem munkát. Amikor láttam, hol siklott félre egy játékmenet, a hibák gyökeréig tudtam visszamenni – ezeket néhány mondat átírásával nem lehetett volna orvosolni.
  
  - 🎲 **Qwen 3.5-től a közösségi Qwen 3.8-ig.** Frissítettem a helyben futó játékmenetet vezérlő modellt. A 2B, 4B és 9B méret továbbra is elérhető.
  - **A félbemaradt kaland nem marad félbe.** A játék továbbra is reagál, amíg előkészíti az első jelenetet. Ha nem tudja elindítani, nem hagy maga után egy félig létrehozott játékot.
  - **Ha a betöltés nem sikerül, ott folytathatod, ahol abbahagytad.** Ha megpróbálsz megnyitni egy másik játékot, de valami félresikerül, a jelenleg megnyitott játékod megmarad.
  - **Megszakíthatod a várakozást az MI-re** anélkül, hogy bezárnád a játékot.
  - **A karakterlap megőrzi a képességek elosztását.** Javítottam azokat az eseteket is, amikor egy tartalék implantátum úgy számított, mintha viselnéd.
  - **Ha az üzlet nem jön létre, nem is kell fizetned.** Vásárlás, javítás és implantátum beszerzése esetén hiba miatt többé nem maradhatsz pénz és a kialkudott áru nélkül.
  - **A narráció nem varázsütésre mozgatja a karakteredet.** Ha a játékmester olyan helyre küldi a karakteredet, amely nem létezik, a játék elutasítja a lépést.

****************************************************************************************************
10/05/2026 02:24 - Testeo prolongado: acciones conectadas a mecánicas reales - Beta_v063
****************************************************************************************************
- What's New (HU):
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
27/04/2026 18:22 - Koherensebb megosztott világok, onboarding és harc - Beta_v062
****************************************************************************************************
- What's New (HU):
  - **🌍 Sokkal értelmesebb megosztott világok**
    - Javítottam a folytonosságot, amikor több karakter osztozik ugyanazon a világon. A játék most jobban újrahasznosítja a már érvényes helyszíneket, és kisebb teret enged az „ugyanaz a terület, csak más névvel és más kalappal” jelenségnek.
    - Javítottam a helyszíninformációkat is a kiválasztóban és az adatlapokon, így minden karakter a saját valós tartózkodási helyét mutatja, nem a szomszéd kölcsönbe adottját.
  - **👥 Koherensebb NPC-k és kevésbé hajlamosak kettőződésre**
    - Megerősítettem a logikát, hogy egy már létező NPC akkor jelenjen meg újra önmagaként, amikor kell, ahelyett, hogy új névvel, új arccal vagy a ködből előkerült új kártyával újulna meg.
    - Ezenkívül egy karakter által kiváltott ellenségeskedés már nem fertőz meg varázslatos módon mindenkit. Ha Kaelen megharagszik rád, az az elképzelés, hogy rád haragszik... nem az egész emberi fajra.
  - **🎬 Kevesebb furcsa színházi előadás indítás és felfedezés**
    - Javítottam több olyan esetet, amikor a narráció azt sugallta, hogy valaki előtted áll, de a rendszer nem támasztotta alá. Most kevesebb a kísértetárus, kevesebb az eltűnő beszélgetőpartner és kevesebb a nem költségvetésű kísérleti színdarabnak tűnő jelenet.
    - Csökkentettem azokat az eseteket is, amikor az AI nem odaillő ajándékokat, készleteket vagy narratív tárgyakat dobott be, különösen az érkezésekkor és az első jelenetekben.
  - **⚔️ Kevésbé akadozó harc és döntések**
    - Megerősítettem a felfedezés és a harc közötti folytonosságot, hogy a harcba lépés jobban függjön a valóban jelenlévő NPC-ktől, és ne narratív füsttől.
    - Javítottam több olyan megrekedést is, ahol a jelenet tovább futott, de az interfész rossz vagy általános döntésekbe esett. Kevesebb a „Folytatás” csak úgy, több a valódi szándékú opció.
  - **🧬 Megbízhatóbb karakteralkotás és környezetek**
    - A véletlenszerű karakteralkotás ismét stabilabb lett, és jobban tiszteletben tartja a játék által elvárt életrajzi formátumot.
    - Beállítottam több környezeti és erőforrásbeli inkonzisztenciát, hogy a cyberpunk, a fantasy és azok származékai ne keveredjenek úgy, mintha egy középkori kocsmát és egy illegális sebészeti rendelőt béreltek volna ugyanazt a helyet.

****************************************************************************************************
23/04/2026 03:01 - Játékmenet-javítások - Beta_v061
****************************************************************************************************
- What's New (HU):
  - **📖 Jobb ritmusú felfedezés**
    - Megakadályoztam, hogy a felfedezési körök más játékbeli pillanatok szabályait használják. Ez csökkenti a felesleges válaszokat, a furcsa ismétléseket és azokat a jeleneteket, amelyek korábban indokolatlanul elnyújtották a történéseket.
    - Emellett finomítottam a hangnemet is, hogy az elbeszélés megőrizze a mélységét anélkül, hogy minden interakciónál regényt írna.
  - **🎯 A történésekhez jobban igazodó gombok**
    - Javítottam több olyan esetet is, amikor a mesterséges intelligencia általános gombokat dobott be a kezelőfelületen.
    - A játék mostantól jobban felismeri ezeket az útvonalakat és valódi döntési lehetőségekké alakítja őket, így kevesebb lesz az olyan pillanat, amikor a játékos nem tudja, hova kattintson.
  - **🦾 A cyberpunk újra cyberpunkként szól és működik**
    - Kijavítottam a környezeti keveredést, ami középkori elemeket csempészett a cyberpunk világok karakteralkotásába.
    - Szintén javítottam az Emberiség (Humanity) érték újraszámítását és megjelenítését, hogy az megfelelően működjön a saját névvel rendelkező világokban is. Ha egy karakter beültetésekkel rendelkezik, a játék többé nem kezeli úgy, mintha a legnagyobb gondja a manahiány lenne.
  - **💰 Megbízhatóbb kereskedelem**
    - Megoldottam, hogy a kereskedőként leírt karaktereket a rendszer valóban eladóként ismerje fel, ezzel elkerülve az abszurd elakadásokat a kereskedés megnyitásakor.
    - Továbbá, az általános kereskedőnek való eladáskor az ár újra a megfelelő, és nem egy olyan nevetséges ajánlat, ami miatt az ember legszívesebben csak eltenné a kardját és csendben továbbállna.
  - **🎬 Következetesebb játékkezdések**
    - Megerősítettem a kezdő jelenetek koherenciáját, amikor a játék fizikailag is megjelenít valakit a karakter előtt, hogy csökkentsem azokat az eseteket, amikor a narratíva egyértelmű jelenlétet sugallt, de a rendszer ezt nem támogatta megfelelően a háttérben.

