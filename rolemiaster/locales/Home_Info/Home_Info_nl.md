# 📢 Bericht van de ontwikkelaar (Early Access)

Welkom bij RolemIAster!

Voordat je je stort op je volgende grote avontuur, wil ik even een minuutje van je tijd om je een paar dingen te vertellen. Ik beloof het kort te houden… al weet je als ontwikkelaar van een rollenspel dat zijmissies nogal eens uit de hand kunnen lopen. 🎲

RolemIAster is nog steeds in **Early Access (vroegtijdige toegang)**.

Achter dit project sta ik nog altijd alleen, met mijn toetsenbord, een zorgwekkende hoeveelheid koffie en een kunstmatige intelligentie die soms haar eigen plannen lijkt te hebben om de wereld te veroveren.

De game is sinds de eerste versies enorm geëvolueerd. Veel spelmechanieken zijn herzien, andere van de grond af aan opnieuw opgebouwd en sommige rechtstreeks naar het kerkhof voor slechte ideeën gestuurd.

Er is nog werk aan de winkel, maar elke update brengt ons dichter bij de game die ik altijd al wilde maken en die velen van jullie me hebben helpen vormgeven.

---

# 🚀 WELKOM BIJ QWEN 3.8! EEN NIEUW BREIN, EEN NIEUWE MOTOR EN HEEL WAT AANGEDRAAIDE MOEREN

## 🧠 Een slimmere spelleider

Ik heb de lokale AI-generatie bijgewerkt naar **Qwen 3.8**, een nieuwe stap vooruit ten opzichte van de vorige generatie, Qwen 3.5.

Maar het model veranderen en verwachten dat alles beter werkt, zou wel erg makkelijk zijn. En helaas voor mijn nachtrust werkt het niet zo.

Ik heb ook herzien hoe de game met de kunstmatige intelligentie communiceert, hoe de regels aan haar worden doorgegeven, hoe haar antwoorden worden geïnterpreteerd en hoe wordt gecontroleerd of wat ze vertelt klopt binnen het spel.

Het doel is dat onze spelleider beter wordt in zaken als:

- 📖 De verhaallijn consistent houden en eerdere gebeurtenissen onthouden.
- 🌍 De sfeer, bijzonderheden en regels van elke wereld respecteren.
- 🎭 Personages vertolken en natuurlijkere situaties ontwikkelen.
- ⚔️ De spelregels voor gevechten, vaardigheden en spreuken correct toepassen.
- 🎒 Inventarissen, uitrusting, voorwerpen en economie beheren.
- 🎲 Je beslissingen respecteren zonder de controle over je personage over te nemen.

Kortom: dat de spelleider zich bezighoudt met het leiden van het avontuur, in plaats van telkens wanneer het hem uitkomt de spelregels opnieuw uit te vinden.

## ⚙️ Vernieuwing van de AI-engine

Ook heb ik het technologische hart bijgewerkt waarmee de kunstmatige intelligentie rechtstreeks op jullie computer kan draaien.

Deze update bevat verbeteringen aan de inferentie-engine, het geheugenbeheer, de contextverwerking en het genereren van antwoorden.

De belangrijkste vernieuwingen:

- **Update van de kern van llama.cpp** en de onderdelen voor lokale uitvoering.
- **Betere benutting van het beschikbare grafische geheugen (VRAM)**.
- **Optimalisatie van de verwerking van instructies** die de kunstmatige intelligentie ontvangt.
- **Verbeteringen in het beheer van het contextvenster**: de hoeveelheid informatie die de AI tegelijkertijd kan verwerken.
- **Speculatieve generatie (MTP)** in ondersteunde configuraties. Deze technologie voorspelt en controleert meerdere fragmenten van een antwoord om de generatie ervan te versnellen.
- **Verbeterde bescherming tegen onvolledige antwoorden**, terwijl ook wordt voorkomen dat de engine antwoorden die hij wel kan genereren onnodig weggooit.

Een van mijn belangrijkste doelen blijft het verkorten van de wachttijden, vooral voor spelers met grafische kaarten met minder geheugen.

Want laten we eerlijk zijn: het is één ding als je personage drie dagen moet wachten tot de smid zijn zwaard af heeft, maar iets heel anders als jij dat ook moet doen. 🔨

## 📚 Minder papierwerk voor de spelleider, meer avontuur voor jou

Een van de grootste uitdagingen van RolemIAster is om een relatief kleine kunstmatige intelligentie een compleet rollenspel te laten beheren.

Je kunt haar niet simpelweg vragen een mooi verhaal te schrijven. Ze moet de wereld, de personages, hun relaties, de regels, de inventaris, de gevolgen van je acties en nog veel meer begrijpen.

Daarom heb ik veel werk gestoken in het herzien van de interne instructies van de game, het verwijderen van tegenstrijdigheden en het verbeteren van de taakverdeling tussen de kunstmatige intelligentie en de game-engine zelf.

**De filosofie is eenvoudig: laat de AI voor de creativiteit zorgen en de engine voor alles wat die nauwkeuriger kan berekenen en controleren.**

Hoe minder kansen we de AI geven om mechanische zaken verkeerd te doen, hoe meer ruimte ze heeft om zich bezig te houden met wat ons echt interesseert: een goed avontuur creëren.

---

# 🖥️ Welk AI-model kan ik het beste gebruiken?

RolemIAster biedt lokale modellen van verschillende groottes, zodat je een model kunt kiezen dat bij de mogelijkheden van je computer past.

- **🟢 Qwen 3.8 — 2B:** De lichtste optie. Verbruikt weinig systeembronnen en is snel, maar kan minder goed redeneren en begrijpen.
- **🟡 Qwen 3.8 — 4B:** Een tussenoptie voor wie een balans zoekt tussen prestaties en kwaliteit.
- **🔵 Qwen 3.8 — 9B:** De aanbevolen optie als je hardware het aankan. Dit model kan complexe situaties beter interpreteren, instructies opvolgen en het verhaal ontwikkelen.

**Het grootste model is niet altijd de beste keuze voor jouw computer.**

Als je een model kiest dat de capaciteit van je grafische kaart overschrijdt, moet een deel van het werk door andere systeembronnen worden uitgevoerd. Daardoor kan de reactietijd aanzienlijk oplopen.

Een kleiner model dat soepel draait, kan een veel prettigere ervaring bieden dan een groot model dat op zijn tandvlees loopt.

## ⚠️ Belangrijke informatie over hardware

### 🏠 Lokale modus — Geen kosten per verzoek en meer privacy

De kunstmatige intelligentie draait op je eigen computer.

De prestaties zijn vooral afhankelijk van je grafische kaart, de beschikbare VRAM, het gekozen model en de hoeveelheid context die verwerkt moet worden.

De systeemeisen in de Steam-winkel blijven de aanbevolen richtlijn. De verbeteringen aan de engine en de beschikbaarheid van kleinere modellen moeten het echter mogelijk maken om de game ook op minder krachtige computers te spelen.

RolemIAster ondersteunt verschillende versnellingstechnologieën:

- **NVIDIA:** versnelling via CUDA.
- **AMD en Intel:** versnelling via Vulkan in ondersteunde configuraties.

Niet alle optimalisatietechnologieën zijn beschikbaar voor elke grafische kaart en ook de resultaten kunnen verschillen.

Houd er ook rekening mee dat andere geopende programma’s mogelijk grafisch geheugen gebruiken dat de game nodig heeft om goed te werken.

### ☁️ Cloudmodus — Externe kunstmatige intelligentie

Als je liever externe AI-diensten gebruikt, zoals Google Gemini, OpenAI, DeepSeek, Groq of OpenRouter, kun je die rechtstreeks instellen via het AI-configuratiescherm in de game.

**Alle instellingen voor kunstmatige intelligentie zijn nu voor alle spelers ontgrendeld!** Je hoeft geen speciale opdrachten of opstartparameters meer te gebruiken.

In deze modus wordt de kunstmatige intelligentie verwerkt op de servers van de aanbieder, waardoor de eisen aan je lokale hardware aanzienlijk lager zijn.

Je hebt een internetverbinding nodig en moet de bijbehorende inloggegevens instellen. Afhankelijk van het gekozen abonnement kunnen sommige aanbieders kosten of gebruikslimieten hanteren.

---

# 🤖 Een kleine dosis realisme

Hoeveel beter onze spelleider ook is geworden, het blijft kunstmatige intelligentie.

En bij lokale uitvoering gaat het om relatief kleine modellen die op een gewone thuiscomputer moeten draaien, niet in een datacentrum met genoeg grafische kaarten om een hele stad te verwarmen.

Zelfs de techgiganten in Silicon Valley, met hun enorme infrastructuur, hebben nog moeite om werkelijkheid te onderscheiden van een bijzonder overtuigende hallucinatie. Stel je dus eens voor wat ervoor nodig is om een lokaal model een volledige rollenspelcampagne te laten leiden.

Het kan fouten maken, een situatie verkeerd interpreteren, een detail vergeten of twijfelachtige narratieve beslissingen nemen.

Het is mijn taak om zowel de prestaties te verbeteren als een systeem te bouwen dat zulke fouten beperkt, ze waar mogelijk opspoort en voorkomt dat ze jullie avontuur verpesten.

**Het doel is niet dat de kunstmatige intelligentie een vooraf bedacht verhaal voor jullie schrijft, maar dat ze samen met jullie een verhaal kan maken.**

Juist die vrijheid maakt RolemIAster bijzonder en tegelijk zo duivels ingewikkeld om te ontwikkelen.

---

# ❤️ Verwachtingen en tevredenheidsgarantie

Als je tot hier hebt gelezen in de verwachting dat je een volledig afgewerkte AAA-game zonder fouten zou krijgen, dan zijn we daar nog niet.

RolemIAster is een onafhankelijk, experimenteel project dat voortdurend in ontwikkeling is. Sommige technologieën ontwikkelen zich zo snel dat iets wat gisteren nog een revolutionaire oplossing was, vandaag al een archeologisch relikwie kan zijn.

Als je vindt dat de game voor jou nog te onaf is, of dat je computer niet de ervaring biedt die je verwachtte, begrijp ik volledig dat je volgens de voorwaarden van Steam een terugbetaling aanvraagt.

Ik verwelkom je graag terug wanneer de game verder is ontwikkeld en je dan natuurlijk de 40 of 60 dollar betaalt die de game na voltooiing zou kunnen kosten. 😉

De huidige prijs is mijn manier om iedereen te bedanken die al in een vroeg stadium vertrouwen in dit project heeft gesteld.

Aan iedereen die er nog steeds bij is, bugrapporten verstuurt, avonturen deelt, verbeteringen voorstelt en de af en toe opkomende existentiële crises van onze virtuele spelleider verdraagt:

**BEDANKT.**

Veel van de verbeteringen waar jullie nu van genieten, zijn er juist omdat iemand de moeite heeft genomen me uit te leggen wat er misging of hoe het beter kon.

**RolemIAster wordt speciaal voor jullie ontwikkeld, niet buiten jullie om.**

En nu is het tijd om op te houden over grafische kaarten, taalmodellen en al die andere technologische tovenarij.

Er zijn werelden om te verkennen, kerkers om te plunderen en vreselijke beslissingen om te nemen met volstrekt onvoorspelbare gevolgen.

*Mogen de dobbelstenen in jullie voordeel rollen en moge jullie spelleider niet halverwege de herberg besluiten een draak te improviseren!* 🐉🎲

<!-- source_hash: 81929ee5 -->