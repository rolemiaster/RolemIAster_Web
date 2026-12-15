# 📢 Meddelande från utvecklaren (Early Access)

Välkommen till RolemIAster!

Innan du kastar dig in i nästa stora äventyr vill jag låna en minut och berätta några saker. Jag lovar att fatta mig kort … men som utvecklare av ett rollspel vet du säkert att sidouppdrag har en tendens att bli mer komplicerade än man tänkt sig. 🎲

RolemIAster är fortfarande i **Early Access (tidig åtkomst)**.

Bakom det här projektet står fortfarande bara jag, tillsammans med mitt tangentbord, oroväckande mängder kaffe och en artificiell intelligens som ibland verkar ha egna planer på att ta över världen.

Spelet har utvecklats enormt sedan de första versionerna. Många av dess mekaniker har setts över, andra har byggts om från grunden och några har skickats raka vägen till kyrkogården för dåliga idéer.

Det finns fortfarande arbete kvar att göra, men varje uppdatering tar oss närmare spelet jag alltid har velat skapa och som många av er har hjälpt mig att forma.

---

# 🚀 VÄLKOMNA TILL QWEN 3.8! NY HJÄRNA, NY MOTOR OCH MÅNGA ÅTDRAGNA SKRUVAR

## 🧠 En smartare spelledare

Jag har uppdaterat den lokala AI-genereringen till **Qwen 3.8**, ett nytt kliv framåt jämfört med den tidigare Qwen 3.5-generationen.

Men att byta modell och hoppas att allt ska fungera bättre vore alldeles för enkelt. Och tyvärr för min nattsömn fungerar det inte riktigt så.

Jag har också sett över hur spelet kommunicerar med den artificiella intelligensen, hur det förmedlar reglerna, tolkar svaren och kontrollerar att det som berättas faktiskt stämmer med spelets gång.

Målet är att vår spelledare ska bli bättre på att:

- 📖 Bevara den narrativa sammanhållningen och komma ihåg tidigare händelser.
- 🌍 Respektera varje världs miljö, särdrag och regler.
- 🎭 Gestalta rollfigurer och utveckla mer naturliga situationer.
- ⚔️ Tillämpa stridsmekanik, förmågor och besvärjelser korrekt.
- 🎒 Hantera inventarier, utrustning, föremål och ekonomi.
- 🎲 Respektera dina beslut utan att ta kontrollen över din rollfigur.

Kort sagt: att fokusera på att leda äventyret i stället för att hitta på reglerna på nytt varje gång den känner för det.

## ⚙️ Förnyad AI-motor

Jag har också uppdaterat den tekniska kärnan som gör det möjligt att köra den artificiella intelligensen direkt på din dator.

Den här uppdateringen innehåller förbättringar av inferensmotorn, minneshanteringen, kontextbearbetningen och svarsgenereringen.

Bland de viktigaste nyheterna:

- **Uppdaterad kärna i llama.cpp** och dess komponenter för lokal körning.
- **Bättre utnyttjande av tillgängligt grafikminne (VRAM)**.
- **Optimerad bearbetning av instruktionerna** som den artificiella intelligensen får.
- **Förbättrad hantering av kontextfönstret**, det vill säga mängden information som AI:n kan hantera samtidigt.
- **Spekulativ generering (MTP)** i kompatibla konfigurationer, en teknik som låter motorn förutse och verifiera flera delar av ett svar för att snabba upp genereringen.
- **Förbättrat skydd mot ofullständiga svar**, samtidigt som motorn undviker att i onödan kasta bort svar som den faktiskt skulle kunna generera.

Ett av mina främsta mål är fortfarande att minska väntetiderna, särskilt för dig som har ett grafikkort med mindre minne.

För, låt oss vara ärliga: det är en sak att rollfiguren måste vänta i tre dagar på att smeden ska bli klar med svärdet. En helt annan sak är att du också måste göra det. 🔨

## 📚 Mindre pappersarbete för spelledaren, mer äventyr för dig

En av RolemIAsters största utmaningar är att få en relativt liten artificiell intelligens att hantera komplexiteten i ett helt rollspel.

Det räcker inte att be den skriva en fin berättelse. Den måste förstå världen, rollfigurerna, deras relationer, reglerna, inventariet, följderna av dina handlingar och mycket mer.

Därför har jag lagt ner mycket arbete på att se över spelets interna instruktioner, ta bort motsägelser och förbättra fördelningen av ansvar mellan den artificiella intelligensen och själva spelmotorn.

**Tanken är enkel: låt AI:n sköta kreativiteten och låt motorn ta hand om sådant den kan beräkna och kontrollera mer exakt.**

Ju färre tillfällen AI:n får att göra fel i mekaniska frågor, desto mer kan den ägna sig åt det som verkligen intresserar oss: att skapa ett bra äventyr.

---

# 🖥️ Vilken AI-modell bör jag använda?

RolemIAster erbjuder lokala modeller i olika storlekar, anpassade efter datorns kapacitet.

- **🟢 Qwen 3.8 — 2B:** Det lättaste alternativet. Prioriterar låg resursförbrukning och hög hastighet, men har sämre förmåga att resonera och förstå.
- **🟡 Qwen 3.8 — 4B:** Ett mellanalternativ för dig som söker en balans mellan prestanda och kvalitet.
- **🔵 Qwen 3.8 — 9B:** Det rekommenderade alternativet om din hårdvara klarar det. Har bättre förmåga att tolka komplexa situationer, följa instruktioner och utveckla berättelsen.

**Den största modellen är inte alltid det bästa valet för din dator.**

Om du väljer en modell som överstiger grafikkortets kapacitet måste en del av arbetet utföras med andra systemresurser, vilket kan öka svarstiderna avsevärt.

En mindre modell som körs smidigt kan ge en mycket trevligare upplevelse än en stor modell som stapplar fram.

## ⚠️ Viktig information om hårdvara

### 🏠 Lokalt läge — Inga kostnader per förfrågan och bättre integritet

Den artificiella intelligensen körs på din egen dator.

Prestandan beror främst på grafikkortet, tillgängligt VRAM, den valda modellen och mängden kontext som behöver bearbetas.

Systemkraven som anges på Steam-butiken är fortfarande den rekommenderade riktlinjen. Förbättringarna av motorn och tillgången till mindre modeller är dock avsedda att göra det möjligt för fler med enklare datorer att njuta av spelet.

RolemIAster använder flera olika accelerationstekniker:

- **NVIDIA:** acceleration via CUDA.
- **AMD och Intel:** acceleration via Vulkan i kompatibla konfigurationer.

Alla optimeringstekniker finns inte tillgängliga på alla grafikkort, och resultaten varierar.

Tänk också på att andra öppna program kan använda grafikminne som spelet behöver för att fungera korrekt.

### ☁️ Molnläge — Extern artificiell intelligens

Om du föredrar att använda externa AI-tjänster, som Google Gemini, OpenAI, DeepSeek, Groq eller OpenRouter, kan du konfigurera dem direkt i spelets AI-inställningar.

**Alla AI-inställningar är nu upplåsta för alla spelare!** Du behöver inte längre använda särskilda kommandon eller startparametrar.

I det här läget sker AI-bearbetningen på tjänsteleverantörens servrar, vilket minskar kraven på din lokala hårdvara avsevärt.

Du behöver en internetanslutning och måste konfigurera de uppgifter som krävs. Vissa leverantörer kan ta ut avgifter eller ha användningsbegränsningar beroende på vilken tjänst du valt.

---

# 🤖 En liten dos verklighet

Hur mycket vår spelledare än har förbättrats är den fortfarande en artificiell intelligens.

Och när det gäller lokal körning handlar det om relativt små modeller som ska köras på en vanlig hemdator, inte i ett datacenter med tillräckligt många grafikkort för att värma upp en hel stad.

Om till och med Silicon Valleys jättar, med sina enorma infrastrukturer, fortfarande har svårt att skilja verklighet från en särskilt övertygande hallucination, kan du föreställa dig utmaningen i att få en hemmamodell att leda en hel rollspelskampanj.

Den kan göra misstag, misstolka en situation, glömma en detalj eller fatta tveksamma berättarmässiga beslut.

Mitt arbete handlar både om att förbättra dess prestanda och om att bygga ett system som minskar sådana misstag, upptäcker dem när det är möjligt och hindrar dem från att förstöra äventyret.

**Målet är inte att den artificiella intelligensen ska skriva en förutbestämd berättelse åt dig, utan att den ska kunna skapa en berättelse tillsammans med dig.**

Det är just den friheten som gör RolemIAster speciellt och samtidigt gör det till ett så förbaskat komplicerat projekt att utveckla.

---

# ❤️ Förväntningar och nöjdhetsgaranti

Om du har kommit så här långt och förväntar dig en helt färdig AAA-storsatsning utan några buggar är vi inte riktigt där än.

RolemIAster är ett oberoende projekt som fortfarande är experimentellt och under ständig utveckling. Viss teknik utvecklas så snabbt att det som var en revolutionerande lösning i går kan vara en arkeologisk relik i dag.

Om du tycker att spelet fortfarande är för omoget för dig, eller att din dator inte ger dig upplevelsen du hade hoppats på, har jag full förståelse för om du begär en återbetalning enligt Steams villkor.

Jag tar gärna emot dig igen när spelet har mognat mer, och självklart får du då betala de 40 eller 60 dollar det kan komma att kosta när det är färdigt. 😉

Dagens pris är mitt sätt att tacka alla som har valt att tro på det här projektet från början.

Till alla er som fortfarande är här, skickar in buggrapporter, delar era äventyr, föreslår förbättringar och står ut med vår virtuella spelledares återkommande existentiella kriser:

**TACK.**

Många av förbättringarna ni har glädje av i dag finns just för att någon av er tog sig tid att berätta vad som inte fungerade eller hur det kunde fungera bättre.

**RolemIAster byggs för er, inte utan er.**

Och nu räcker det med grafikkort, språkmodeller och annan teknologisk trolldom.

Det finns världar att utforska, grottor att plundra och hemska beslut att fatta med fullständigt oförutsägbara konsekvenser.

*Må tärningarna vara med er och må er spelledare inte få för sig att improvisera fram en drake mitt i värdshuset!* 🐉🎲

<!-- source_hash: 81929ee5 -->