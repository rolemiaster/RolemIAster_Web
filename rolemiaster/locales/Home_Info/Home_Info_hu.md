# 📢 Fejlesztői üzenet (Korai hozzáférés)

Üdvözlünk a RolemIAsterben!

Mielőtt belevetnéd magad a következő nagy kalandodba, szeretnék egy percre feltartani, hogy elmeséljek néhány dolgot. Ígérem, rövid leszek… bár szerepjáték-fejlesztőként már tudod, hogy a mellékküldetések hajlamosak bonyolulttá válni. 🎲

A RolemIAster továbbra is **Korai hozzáférésű (Early Access)** játék.

A projekt mögött továbbra is egyedül állok, a billentyűzetem, aggasztó mennyiségű kávé és egy mesterséges intelligencia társaságában, amely néha úgy tűnik, saját terveket sző a világuralomra.

A játék rengeteget fejlődött az első változatai óta. Sok mechanikáját átdolgoztam, másokat az alapjaiktól építettem újra, néhányat pedig egyenesen a rossz ötletek temetőjébe küldtem.

Még sok munka vár ránk, de minden frissítéssel közelebb kerülünk ahhoz a játékhoz, amelyet mindig is szerettem volna megalkotni, és amely formálásában sokan segítettetek.

---

# 🚀 ÜDV A QWEN 3.8-BAN! ÚJ AGY, ÚJ MOTOR ÉS JÓ PÁR MEGHÚZOTT CSAVAR

## 🧠 Intelligensebb szerepjáték-mesélő

A helyi mesterségesintelligencia-generálást **Qwen 3.8**-ra frissítettem, ezzel újabb nagy lépést téve az előző, Qwen 3.5-ös generációhoz képest.

De egyszerűen modellt váltani és azt várni, hogy minden jobban működjön túl könnyű lenne. És sajnos az alvásra szánt óráim kárára ez nem így működik.

Azt is átnéztem, hogyan kommunikál a játék a mesterséges intelligenciával, hogyan adja át neki a szabályokat, hogyan értelmezi a válaszait, és hogyan ellenőrzi, hogy amit mesél, az illeszkedik-e a játék eseményeihez.

A cél az, hogy a szerepjáték-mesélőnk jobban boldoguljon az alábbiakkal:

- 📖 A történet következetességének megőrzése és a korábbi események észben tartása.
- 🌍 Az egyes világok hangulatának, sajátosságainak és szabályainak tiszteletben tartása.
- 🎭 A karakterek megformálása és természetesebb helyzetek kialakítása.
- ⚔️ A harci mechanikák, képességek és varázslatok helyes alkalmazása.
- 🎒 A leltár, a felszerelés, a tárgyak és a gazdaság kezelése.
- 🎲 A döntéseid tiszteletben tartása anélkül, hogy átvenné az irányítást a karaktered felett.

Egyszóval: a kaland vezetésével foglalkozzon, ne pedig azzal, hogy valahányszor kedve tartja, újraírja a szabálykönyvet.

## ⚙️ A mesterséges intelligencia motorjának megújítása

Azt a technológiai szívet is frissítettem, amely lehetővé teszi, hogy a mesterséges intelligencia közvetlenül a számítógépeteken fusson.

Ez a frissítés fejlesztéseket tartalmaz a következtetési motor, a memóriakezelés, a kontextus feldolgozása és a válaszgenerálás terén.

A főbb újdonságok:

- **A llama.cpp magjának és a helyi futtatáshoz szükséges összetevőinek frissítése.**
- **A rendelkezésre álló grafikus memória (VRAM) jobb kihasználása.**
- **A mesterséges intelligencia által kapott utasítások feldolgozásának optimalizálása.**
- **A kontextusablak kezelésének fejlesztése**, vagyis annak a mennyiségű információnak a növelése, amelyet a mesterséges intelligencia egyszerre tud kezelni.
- **Spekulatív generálás (MTP)** a kompatibilis konfigurációkban. Ez a technológia a válasz több részletének előrejelzésével és ellenőrzésével gyorsítja a generálást.
- **A hiányos válaszok elleni védelem fejlesztése**, miközben azt is elkerüli, hogy a motor szükségtelenül eldobjon olyan válaszokat, amelyeket egyébként képes lenne létrehozni.

Az egyik fő célom továbbra is a várakozási idő csökkentése, különösen azok számára, akik kevesebb memóriával rendelkező grafikus kártyát használtok.

Mert valljuk be, egy dolog, hogy a karakterednek három napot kell várnia, amíg a kovács befejezi a kardját, és egészen más, hogy neked is ennyit kell várnod. 🔨

## 📚 Kevesebb adminisztráció a mesélőnek, több kaland neked

A RolemIAster egyik legnagyobb kihívása, hogy egy viszonylag kisméretű mesterséges intelligencia képes legyen kezelni egy teljes szerepjáték összetettségét.

Nem elég megkérni, hogy írjon egy szép történetet. Meg kell értenie a világot, a karaktereket, a kapcsolataikat, a szabályokat, a leltárt, a cselekedeteid következményeit és még sok minden mást.

Ezért rengeteg munkát szántam a játék belső utasításainak átnézésére, az ellentmondások megszüntetésére, valamint a mesterséges intelligencia és a játékmotor közötti feladatmegosztás javítására.

**Az alapelv egyszerű: az MI-re bízzuk a kreativitást, a motorra pedig azt, amit pontosabban tud kiszámítani és ellenőrizni.**

Minél kevesebb lehetőséget adunk az MI-nek arra, hogy mechanikai kérdésekben hibázzon, annál inkább arra összpontosíthat, ami igazán érdekel minket: egy jó kaland megalkotására.

---

# 🖥️ Melyik mesterségesintelligencia-modellt használjam?

A RolemIAster többféle méretű helyi modellt kínál, hogy megfeleljen a gépetek képességeinek.

- **🟢 Qwen 3.8 — 2B:** A legkönnyebb változat. Kis erőforrásigényre és nagy sebességre törekszik, a következtetési és értelmezési képességek rovására.
- **🟡 Qwen 3.8 — 4B:** Köztes választás azoknak, akik egyensúlyt keresnek a teljesítmény és a minőség között.
- **🔵 Qwen 3.8 — 9B:** Az ajánlott lehetőség, ha a hardveretek elbírja. Jobban értelmez összetett helyzeteket, követi az utasításokat és bontja ki a történetet.

**A nagyobb modell nem mindig a legjobb választás a gépetekhez.**

Ha a grafikus kártyátok kapacitását meghaladó modellt választotok, a munka egy részét a rendszer más erőforrásai végzik majd, ami jelentősen megnövelheti a válaszidőt.

Egy gördülékenyen futó kisebb modell sokkal kellemesebb élményt nyújthat, mint egy nagy, amely csak vánszorog.

## ⚠️ Fontos tudnivalók a hardverről

### 🏠 Helyi mód — Nincsenek lekérdezési díjak, nagyobb adatvédelem

A mesterséges intelligencia a saját számítógépeteken fut.

A teljesítmény elsősorban a grafikus kártyátoktól, a rendelkezésre álló VRAM mennyiségétől, a kiválasztott modelltől és a feldolgozandó kontextus méretétől függ.

A Steam áruházban feltüntetett rendszerkövetelmények továbbra is az ajánlott viszonyítási alapot jelentik. A motor fejlesztései és a kisebb modellek elérhetősége azonban arra szolgálnak, hogy szerényebb gépeken is több lehetőség legyen a játék élvezetére.

A RolemIAster többféle gyorsítási technológiát támogat:

- **NVIDIA:** gyorsítás CUDA-val.
- **AMD és Intel:** gyorsítás Vulkan segítségével, kompatibilis konfigurációk esetén.

Nem minden optimalizálási technológia érhető el minden grafikus kártyán, és az eredmények sem egyformák.

Arra is figyeljetek, hogy más megnyitott programok is használhatják azt a grafikus memóriát, amelyre a játéknak szüksége van a megfelelő működéshez.

### ☁️ Felhőmód — Külső mesterséges intelligencia

Ha külső mesterségesintelligencia-szolgáltatásokat, például a Google Geminit, az OpenAI-t, a DeepSeeket, a Groqot vagy az OpenRoutert szeretnétek használni, közvetlenül a játék MI-beállítási paneljén konfigurálhatjátok őket.

**A mesterséges intelligencia minden konfigurációs lehetősége mostantól minden játékos számára elérhető!** Nincs többé szükség speciális parancsokra vagy indítási paraméterekre.

Ebben a módban a mesterséges intelligencia feldolgozása a szolgáltató szerverein történik, így jelentősen csökken a helyi hardverigény.

Internetkapcsolatra és a megfelelő hitelesítő adatok megadására lesz szükségetek. Egyes szolgáltatók az előfizetett szolgáltatástól függően díjat vagy használati korlátot alkalmazhatnak.

---

# 🤖 Egy kis valóságérzék

Bármennyit is fejlődött a szerepjáték-mesélőnk, továbbra is mesterséges intelligencia.

A helyi futtatás esetében ráadásul viszonylag kis modellekről van szó, amelyeknek egy otthoni számítógépen kell futniuk, nem pedig egy olyan adatközpontban, ahol annyi grafikus kártya van, hogy egy egész várost fel lehetne velük fűteni.

Ha még a Szilícium-völgy óriásainak is gondot okoz, hogy hatalmas infrastruktúrájuk mellett megkülönböztessék a valóságot egy különösen meggyőző hallucinációtól, képzeljétek el, milyen kihívás egy otthoni modellt rávenni arra, hogy egy teljes szerepjáték-kampányt vezessen.

Előfordulhat, hogy hibázik, félreértelmez egy helyzetet, elfelejt egy részletet vagy vitatható narratív döntést hoz.

Az én feladatom egyszerre javítani a teljesítményén, és olyan rendszert építeni, amely csökkenti ezeket a hibákat, lehetőség szerint észleli őket, és megakadályozza, hogy tönkretegyék a kalandotokat.

**Nem az a cél, hogy a mesterséges intelligencia egy előre meghatározott történetet írjon meg helyettetek, hanem hogy veletek együtt alkosson történetet.**

Éppen ez a szabadság teszi különlegessé a RolemIAstert, és egyben ettől olyan pokolian nehéz fejleszteni.

---

# ❤️ Elvárások kezelése és elégedettségi garancia

Ha idáig eljutottál, és egy teljesen kész, hibátlan AAA-szuperprodukciót vársz, még nem tartunk ott.

A RolemIAster független, kísérleti és folyamatosan fejlődő projekt. Néhány technológia olyan gyorsan változik, hogy ami tegnap még forradalmi megoldásnak számított, ma már régészeti leletté válhat.

Ha úgy érzed, hogy a játék még túl kiforratlan számodra, vagy a géped nem nyújtja azt az élményt, amire számítottál, teljesen megértem, ha a Steam feltételeinek megfelelően visszatérítést kérsz.

Örömmel látlak viszont, amikor a játék kiforrottabb lesz, és persze akkor kifizetheted azt a 40 vagy 60 dollárt, amibe elkészültekor kerülhet. 😉

A jelenlegi ár az én módja annak, hogy megköszönjem azoknak, akik úgy döntöttetek, hogy a projekt korai szakaszától kezdve megbíztok benne.

Mindannyiótoknak, akik továbbra is itt vagytok, hibajelentéseket küldtök, megosztjátok a kalandjaitokat, fejlesztéseket javasoltok, és elviselitek virtuális mesélőnk időnkénti egzisztenciális válságait:

**KÖSZÖNÖM.**

A ma elérhető fejlesztések közül sok azért született meg, mert valaki vette a fáradságot, és elmagyarázta, mi nem működik, vagy hogyan működhetne jobban.

**A RolemIAster nektek készül, nem a fejetek fölött.**

És most már tényleg hagyjuk a grafikus kártyákat, a nyelvi modelleket és a többi technológiai varázslatot.

Felfedezésre váró világok, kifosztásra váró kazamaták és meghozandó, rettenetes döntések várnak rátok, teljesen kiszámíthatatlan következményekkel.

*Legyenek veletek a kockák, és a mesélőtök ne találjon ki egy sárkányt a fogadó közepére!* 🐉🎲

<!-- source_hash: 81929ee5 -->