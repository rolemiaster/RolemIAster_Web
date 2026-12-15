# 📢 Melding fra utvikleren (tidlig tilgang)

Velkommen til RolemIAster!

Før du kaster deg ut i ditt neste store eventyr, vil jeg stjele et øyeblikk for å fortelle deg et par ting. Jeg lover å fatte meg i korthet … men som utvikler av et rollespill vet du jo at sideoppdrag har en tendens til å bli mer kompliserte enn planlagt. 🎲

RolemIAster er fortsatt i **tidlig tilgang (Early Access)**.

Bak dette prosjektet står fortsatt bare jeg, sammen med tastaturet mitt, bekymringsverdige mengder kaffe og en kunstig intelligens som av og til ser ut til å ha sine egne planer om å ta over verden.

Spillet har utviklet seg enormt siden de første versjonene. Mange av mekanikkene er blitt gjennomgått, andre bygget opp på nytt fra grunnen av, og noen har rett og slett blitt sendt til kirkegården for dårlige ideer.

Det gjenstår fortsatt arbeid, men hver oppdatering bringer oss nærmere spillet jeg alltid har ønsket å lage, og som mange av dere har hjulpet meg med å forme.

---

# 🚀 VELKOMMEN TIL QWEN 3.8! NY HJERNE, NY MOTOR OG MASSE SKRUER SOM ER STRAMMET

## 🧠 En smartere rollespillmester

Jeg har oppdatert den lokale KI-genereringen til **Qwen 3.8**, et nytt steg videre fra forrige generasjon, Qwen 3.5.

Men å bytte modell og håpe at alt skal fungere bedre, ville vært altfor enkelt. Og dessverre for nattesøvnen min fungerer det ikke slik.

Jeg har også gått gjennom hvordan spillet kommuniserer med den kunstige intelligensen, hvordan det formidler reglene til den, hvordan det tolker svarene og hvordan det kontrollerer at det den forteller, gir mening i spillet.

Målet er at rollespillmesteren vår skal bli flinkere til å:

- 📖 Bevare den narrative sammenhengen og huske tidligere hendelser.
- 🌍 Respektere settingen, særtrekkene og reglene i hver verden.
- 🎭 Spille rollene til figurene og utvikle mer naturlige situasjoner.
- ⚔️ Bruke kampmekanikk, ferdigheter og besvergelser på riktig måte.
- 🎒 Håndtere inventar, utstyr, gjenstander og økonomi.
- 🎲 Respektere valgene dine uten å ta kontrollen over figuren din.

Kort sagt: Den skal lede eventyret, ikke finne opp regelverket på nytt hver gang den får lyst.

## ⚙️ Fornyelse av KI-motoren

Jeg har også oppdatert den teknologiske kjernen som gjør det mulig å kjøre kunstig intelligens direkte på datamaskinen din.

Denne oppdateringen gir forbedringer i inferensmotoren, minnehåndteringen, kontekstbehandlingen og genereringen av svar.

Blant de viktigste nyhetene:

- **Oppdatert kjerne i llama.cpp** og tilhørende komponenter for lokal kjøring.
- **Bedre utnyttelse av tilgjengelig grafikkminne (VRAM)**.
- **Optimalisert behandling av instruksjonene** den kunstige intelligensen mottar.
- **Forbedret håndtering av kontekstvinduet**, altså hvor mye informasjon KI-en kan behandle samtidig.
- **Spekulativ generering (MTP)** i kompatible konfigurasjoner. Denne teknologien kan forutse og verifisere flere deler av et svar for å generere det raskere.
- **Forbedret beskyttelse mot ufullstendige svar**, samtidig som motoren unngår å forkaste svar den faktisk kunne ha generert.

Et av hovedmålene mine er fortsatt å redusere ventetiden, særlig for dere som har grafikkort med mindre minne.

For la oss være ærlige: Det er én ting at figuren din må vente i tre dager på at smeden skal bli ferdig med sverdet sitt, og noe helt annet at du også må gjøre det. 🔨

## 📚 Mindre papirarbeid for spillmesteren, mer eventyr for deg

En av de største utfordringene med RolemIAster er å få en forholdsvis liten kunstig intelligens til å håndtere kompleksiteten i et helt rollespill.

Det holder ikke å be den skrive en fin historie. Den må forstå verden, figurene, forholdene mellom dem, reglene, inventaret, konsekvensene av handlingene dine og mye mer.

Derfor har jeg brukt mye tid på å gå gjennom spillets interne instruksjoner, fjerne motstridende krav og forbedre fordelingen av ansvar mellom den kunstige intelligensen og selve spillmotoren.

**Prinsippet er enkelt: KI-en tar seg av kreativiteten, og motoren håndterer det den kan beregne og kontrollere mer presist.**

Jo færre muligheter vi gir KI-en til å gjøre feil med mekanikken, desto mer kan den konsentrere seg om det vi faktisk bryr oss om: å skape et godt eventyr.

---

# 🖥️ Hvilken KI-modell bør jeg bruke?

RolemIAster har lokale modeller i ulike størrelser, slik at de kan tilpasses kapasiteten til utstyret ditt.

- **🟢 Qwen 3.8 — 2B:** Det letteste alternativet. Prioriterer lavt ressursforbruk og høy hastighet, på bekostning av evnen til å resonnere og forstå.
- **🟡 Qwen 3.8 — 4B:** Et mellomvalg for deg som ønsker en balanse mellom ytelse og kvalitet.
- **🔵 Qwen 3.8 — 9B:** Det anbefalte alternativet hvis maskinvaren din støtter det. Gir bedre evne til å tolke komplekse situasjoner, følge instruksjoner og utvikle fortellingen.

**Den største modellen er ikke alltid det beste valget for utstyret ditt.**

Hvis du velger en modell som krever mer enn grafikkortet ditt har kapasitet til, må deler av arbeidet utføres ved hjelp av andre systemressurser. Det kan øke svartiden betraktelig.

En mindre modell som kjører jevnt, kan gi en mye bedre opplevelse enn en stor modell som går på tomgang.

## ⚠️ Viktig informasjon om maskinvaren

### 🏠 Lokal modus — Ingen kostnader per forespørsel og bedre personvern

Den kunstige intelligensen kjører på din egen datamaskin.

Ytelsen avhenger først og fremst av grafikkortet ditt, tilgjengelig VRAM, hvilken modell du velger, og hvor mye kontekst den må behandle.

Kravene som er oppgitt i Steam-butikken, er fortsatt den anbefalte referansen. Forbedringene i motoren og tilgangen på mindre modeller skal likevel gjøre det mulig for flere å spille på mer beskjedne maskiner.

RolemIAster støtter ulike teknologier for maskinvareakselerasjon:

- **NVIDIA:** akselerasjon via CUDA.
- **AMD og Intel:** akselerasjon via Vulkan i kompatible konfigurasjoner.

Ikke alle optimaliseringsteknologier er tilgjengelige på alle grafikkort, og resultatene varierer.

Husk også at andre programmer som kjører, kan bruke grafikkminne som spillet trenger for å fungere som det skal.

### ☁️ Skymodus — Ekstern kunstig intelligens

Hvis du foretrekker å bruke eksterne KI-tjenester som Google Gemini, OpenAI, DeepSeek, Groq eller OpenRouter, kan du konfigurere dem direkte fra spillets KI-innstillinger.

**Alle innstillinger for kunstig intelligens er nå låst opp for alle spillere!** Du trenger ikke lenger bruke spesialkommandoer eller oppstartsparametere.

I denne modusen utføres KI-behandlingen på tjenesteleverandørens servere, noe som reduserer kravene til lokal maskinvare betraktelig.

Du trenger internettforbindelse og må konfigurere de aktuelle tilgangsopplysningene. Enkelte leverandører kan ta betalt eller sette bruksgrenser, avhengig av abonnementet du har valgt.

---

# 🤖 En liten dose virkelighet

Uansett hvor mye rollespillmesteren vår har forbedret seg, er den fortsatt en kunstig intelligens.

Og når det gjelder lokal kjøring, snakker vi om forholdsvis små modeller som må fungere på en vanlig hjemme-PC – ikke i et datasenter med nok grafikkort til å varme opp en hel by.

Hvis selv gigantene i Silicon Valley, med sine enorme infrastrukturer, fortsatt sliter med å skille virkelighet fra en særlig overbevisende hallusinasjon, kan du tenke deg hvor utfordrende det er å få en hjemmemodell til å lede en hel rollespillkampanje.

Den kan gjøre feil, misforstå en situasjon, glemme en detalj eller ta tvilsomme narrative valg.

Jobben min handler både om å forbedre ytelsen og om å bygge et system som reduserer slike feil, oppdager dem når det er mulig og hindrer dem i å ødelegge eventyret deres.

**Målet er ikke at den kunstige intelligensen skal skrive en ferdig historie for dere, men at den skal kunne skape en historie sammen med dere.**

Det er nettopp denne friheten som gjør RolemIAster spesielt, og samtidig gjør prosjektet fryktelig komplisert å utvikle.

---

# ❤️ Realistiske forventninger og fornøydgaranti

Hvis du har kommet så langt og forventer et ferdig AAA-spill uten feil, er vi ikke helt der ennå.

RolemIAster er et uavhengig, eksperimentelt prosjekt i stadig utvikling. Noen av teknologiene utvikler seg så raskt at det som var en revolusjonerende løsning i går, kan bli en arkeologisk relikvie i dag.

Hvis du synes spillet fortsatt er for umodent for deg, eller at utstyret ditt ikke gir den opplevelsen du forventet, har jeg full forståelse for om du ber om refusjon i tråd med Steams vilkår.

Jeg tar gjerne imot deg igjen når spillet har modnet mer, og selvfølgelig også de 40 eller 60 dollarene det kanskje vil koste når det er ferdig. 😉

Dagens pris er min måte å takke dere som har valgt å støtte prosjektet fra de tidligste fasene.

Til alle dere som fortsatt er her, sender inn feilrapporter, deler eventyrene deres, foreslår forbedringer og holder ut med de sporadiske eksistensielle krisene til den virtuelle spillmesteren vår:

**TAKK.**

Mange av forbedringene dere har glede av i dag, finnes nettopp fordi noen av dere tok seg tid til å forklare hva som ikke fungerte, eller hvordan det kunne fungere bedre.

**RolemIAster blir laget med dere i tankene, ikke uten å ta hensyn til dere.**

Og nå slutter vi å snakke om grafikkort, språkmodeller og annen teknologisk trolldom.

Det finnes verdener å utforske, fangehull å plyndre og forferdelige valg å ta, med helt uforutsigbare konsekvenser.

*Må terningene være på deres side, og må spillmesteren deres la være å finne på en drage midt i vertshuset!* 🐉🎲

<!-- source_hash: 81929ee5 -->