# 📢 Besked fra udvikleren (Early Access)

Velkommen til RolemIAster!

Inden du kaster dig ud i dit næste store eventyr, vil jeg gerne stjæle et øjeblik af din tid til at fortælle dig et par ting. Jeg lover at gøre det kort … men når man nu er udvikler af et rollespil, ved du jo, at sidemissioner har det med at blive mere komplicerede. 🎲

RolemIAster er stadig i **Early Access (tidlig adgang)**.

Bag dette projekt står jeg stadig alene, ledsaget af mit tastatur, bekymrende mængder kaffe og en kunstig intelligens, der indimellem ser ud til at have sine egne planer om at overtage verden.

Spillet har udviklet sig enormt siden de første versioner. Mange af dets mekanikker er blevet gennemgået, andre bygget op fra bunden, og nogle er ganske enkelt blevet sendt på kirkegården for dårlige idéer.

Der er stadig arbejde at gøre, men hver opdatering bringer os tættere på det spil, jeg altid har ønsket at skabe, og som mange af jer har hjulpet mig med at forme.

---

# 🚀 VELKOMMEN TIL QWEN 3.8! NY HJERNE, NY MOTOR OG MASSER AF STRAMMEDE BOLTE

## 🧠 En klogere rollespils-gamemaster

Jeg har opdateret den lokale AI-generering til **Qwen 3.8**, et nyt spring fremad i forhold til den forrige Qwen 3.5-generation.

Men det ville være alt for nemt bare at skifte model og forvente, at alt fungerer bedre. Og desværre for min nattesøvn fungerer det ikke sådan.

Jeg har også gennemgået, hvordan spillet kommunikerer med den kunstige intelligens, hvordan det formidler reglerne til den, hvordan det fortolker dens svar, og hvordan det kontrollerer, at det, den fortæller, giver mening i spillet.

Målet er, at vores rollespils-gamemaster bliver bedre til blandt andet at:

- 📖 Bevare den narrative sammenhæng og huske tidligere begivenheder.
- 🌍 Respektere hvert verdens univers, særpræg og regler.
- 🎭 Fortolke karakterer og skabe mere naturlige situationer.
- ⚔️ Anvende kampmekanikker, evner og besværgelser korrekt.
- 🎒 Håndtere inventar, udstyr, genstande og økonomi.
- 🎲 Respektere dine beslutninger uden at tage kontrollen over din karakter.

Kort sagt skal den lede eventyret og ikke genopfinde regelsættet, hver gang den får lyst.

## ⚙️ Fornyelse af AI-motoren

Jeg har også opdateret den teknologiske kerne, der gør det muligt at køre den kunstige intelligens direkte på jeres computer.

Denne opdatering indeholder forbedringer af inferensmotoren, hukommelseshåndteringen, kontekstbehandlingen og genereringen af svar.

Blandt de vigtigste nyheder:

- **Opdatering af llama.cpp-kernen** og dens komponenter til lokal afvikling.
- **Bedre udnyttelse af den tilgængelige grafikhukommelse (VRAM)**.
- **Optimering af behandlingen af instruktionerne**, som den kunstige intelligens modtager.
- **Forbedringer af håndteringen af kontekstvinduet**, det vil sige mængden af information, AI'en kan håndtere på samme tid.
- **Spekulativ generering (MTP)** i kompatible konfigurationer – en teknologi, der gør det muligt at forudsige og verificere flere dele af et svar for at fremskynde genereringen.
- **Forbedret beskyttelse mod ufuldstændige svar**, samtidig med at motoren undgår unødigt at kassere svar, den faktisk godt kunne generere.

Et af mine vigtigste mål er stadig at reducere ventetiden, især for dem af jer, der har grafikkort med mindre hukommelse.

For lad os være ærlige: Det er én ting, at din karakter må vente tre dage på, at smeden bliver færdig med sit sværd. Noget helt andet er, hvis du også skal gøre det. 🔨

## 📚 Mindre bureaukrati for gamemasteren, mere eventyr til dig

En af RolemIAsters største udfordringer er at få en forholdsvis lille kunstig intelligens til at håndtere kompleksiteten i et helt rollespil.

Det er ikke nok at bede den om at skrive en flot historie. Den skal forstå verdenen, karaktererne, deres relationer, reglerne, inventaret, konsekvenserne af dine handlinger og meget mere.

Derfor har jeg brugt en betydelig mængde arbejde på at gennemgå spillets interne instruktioner, fjerne modsigelser og forbedre fordelingen af ansvar mellem den kunstige intelligens og selve spilmotoren.

**Filosofien er enkel: AI'en skal stå for kreativiteten, og motoren skal tage sig af det, den kan beregne og kontrollere mere præcist.**

Jo færre muligheder vi giver AI'en for at begå fejl med mekaniske detaljer, desto mere kan den koncentrere sig om det, vi virkelig er interesserede i: at skabe et godt eventyr.

---

# 🖥️ Hvilken AI-model bør jeg bruge?

RolemIAster tilbyder lokale modeller i forskellige størrelser, så de kan tilpasses din computers ydeevne.

- **🟢 Qwen 3.8 — 2B:** Det letteste alternativ. Prioriterer lavt ressourceforbrug og hastighed på bekostning af ræsonnement og forståelse.
- **🟡 Qwen 3.8 — 4B:** En mellemvej for dem, der ønsker en balance mellem ydeevne og kvalitet.
- **🔵 Qwen 3.8 — 9B:** Det anbefalede valg, hvis din hardware kan håndtere det. Giver bedre mulighed for at fortolke komplekse situationer, følge instruktioner og udvikle fortællingen.

**Den største model er ikke altid det bedste valg til din computer.**

Hvis du vælger en model, der overstiger dit grafikkorts kapacitet, skal en del af arbejdet udføres ved hjælp af andre systemressourcer, hvilket kan øge svartiden betydeligt.

En mindre model, der kører problemfrit, kan give en langt bedre oplevelse end en stor model, der kun lige kan følge med.

## ⚠️ Vigtige oplysninger om hardware

### 🏠 Lokal tilstand — Ingen omkostninger pr. forespørgsel og større privatliv

Den kunstige intelligens kører på din egen computer.

Ydeevnen afhænger primært af dit grafikkort, den tilgængelige VRAM, den valgte model og mængden af kontekst, der skal behandles.

Systemkravene angivet på Steam-siden er stadig den anbefalede rettesnor. Forbedringerne af motoren og tilgængeligheden af mindre modeller skal dog gøre det muligt for flere at spille på mere beskedne computere.

RolemIAster understøtter forskellige accelerationsteknologier:

- **NVIDIA:** acceleration via CUDA.
- **AMD og Intel:** acceleration via Vulkan i kompatible konfigurationer.

Ikke alle optimeringsteknologier er tilgængelige på alle grafikkort, og resultaterne er heller ikke ens.

Husk også, at andre åbne programmer kan bruge grafikhukommelse, som spillet har brug for for at fungere korrekt.

### ☁️ Cloud-tilstand — Ekstern kunstig intelligens

Hvis du foretrækker at bruge eksterne AI-tjenester som Google Gemini, OpenAI, DeepSeek, Groq eller OpenRouter, kan du konfigurere dem direkte fra spillets AI-indstillingspanel.

**Alle indstillinger for kunstig intelligens er nu låst op for alle spillere!** Det er ikke længere nødvendigt at bruge særlige kommandoer eller startparametre.

I denne tilstand foregår AI-behandlingen på udbyderens servere, hvilket reducerer kravene til lokal hardware betydeligt.

Du skal have internetadgang og konfigurere de relevante adgangsoplysninger. Nogle udbydere kan opkræve betaling eller have forbrugsgrænser afhængigt af den valgte tjeneste.

---

# 🤖 En lille dosis virkelighed

Selvom vores rollespils-gamemaster er blevet meget bedre, er den stadig en kunstig intelligens.

Og når det gælder lokal afvikling, taler vi om forholdsvis små modeller, der skal køre på en almindelig hjemmecomputer – ikke i et datacenter med så mange grafikkort, at de kunne opvarme en hel by.

Hvis selv Silicon Valleys giganter med deres enorme infrastrukturer stadig har problemer med at skelne virkelighed fra en særligt overbevisende hallucination, kan du forestille dig, hvor stor en udfordring det er at få en hjemmemodel til at lede en hel rollespilskampagne.

Den kan tage fejl, misforstå en situation, glemme en detalje eller træffe tvivlsomme narrative beslutninger.

Mit arbejde består både i at forbedre dens ydeevne og i at opbygge et system, der begrænser disse fejl, opdager dem, når det er muligt, og forhindrer dem i at ødelægge jeres eventyr.

**Målet er ikke, at den kunstige intelligens skal skrive en forudbestemt historie for jer, men at den skal kunne skabe en historie sammen med jer.**

Det er netop denne frihed, der gør RolemIAster særligt, og samtidig gør det til et djævelsk kompliceret projekt at udvikle.

---

# ❤️ Forventningsafstemning og tilfredshedsgaranti

Hvis du er nået hertil i forventning om et færdigt AAA-spil uden fejl, er vi ikke helt dér endnu.

RolemIAster er et uafhængigt, eksperimenterende projekt i konstant udvikling. Nogle af de teknologier, det bygger på, udvikler sig så hurtigt, at det, der var en revolutionerende løsning i går, kan være et arkæologisk levn i dag.

Hvis du synes, at spillet stadig er for ufærdigt til dig, eller at din computer ikke leverer den oplevelse, du havde forventet, har jeg fuld forståelse for, hvis du anmoder om en refundering i henhold til Steams vilkår.

Jeg vil med glæde byde dig velkommen tilbage, når spillet er mere modent, og selvfølgelig lade dig betale de 40 eller 60 dollars, det måske kommer til at koste, når det er færdigt. 😉

Den nuværende pris er min måde at takke dem på, der har valgt at støtte projektet fra de tidlige stadier.

Til alle jer, der stadig er her, sender fejlrapporter, deler jeres eventyr, foreslår forbedringer og holder ud under vores virtuelle gamemasters lejlighedsvise eksistentielle kriser:

**TAK.**

Mange af de forbedringer, I nyder godt af i dag, findes netop, fordi en af jer tog sig tid til at forklare mig, hvad der ikke fungerede, eller hvordan det kunne fungere bedre.

**RolemIAster bliver skabt til jer – ikke hen over hovedet på jer.**

Og nu skal vi ikke tale mere om grafikkort, sprogmodeller og anden teknologisk heksekunst.

Der er verdener, der skal udforskes, fangekældre, der skal plyndres, og frygtelige beslutninger, der skal træffes med fuldstændig uforudsigelige konsekvenser.

*Må terningerne være med jer, og må jeres gamemaster ikke finde på at improvisere en drage midt i kroen!* 🐉🎲

<!-- source_hash: 81929ee5 -->