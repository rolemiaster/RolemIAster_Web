# 📢 Kehittäjän viesti (Early Access)

Tervetuloa RolemIAsteriin!

Ennen kuin sukellat seuraavaan suureen seikkailuusi, haluan varastaa minuutin ja kertoa muutaman asian. Lupaan olla lyhytsanainen… vaikka roolipelin kehittäjänä tiedätkin, että sivutehtävät tuppaavat mutkistumaan. 🎲

RolemIAster on edelleen **Early Access -vaiheessa**.

Tämän projektin takana olen yhä vain minä, näppäimistöni, huolestuttavan suuret määrät kahvia ja tekoäly, jolla tuntuu toisinaan olevan omat suunnitelmansa maailmanvalloituksen varalle.

Peli on kehittynyt valtavasti ensimmäisistä versioistaan. Monia sen mekaniikkoja on tarkistettu, toisia rakennettu uudelleen perustuksia myöten ja osa on lähetetty suoraan huonojen ideoiden hautausmaalle.

Työtä on vielä tehtävänä, mutta jokainen päivitys vie meitä lähemmäs peliä, jonka olen aina halunnut rakentaa ja jonka määrittelyssä moni teistä on auttanut.

---

# 🚀 TERVETULOA QWEN 3.8:N PARIIN! UUSI AIVOT, UUSI MOOTTORI JA PALJON KIRISTETTYJÄ MUTTEREITA

## 🧠 Älykkäämpi pelinjohtaja

Olen päivittänyt paikallisen tekoälymallin **Qwen 3.8:aan**, mikä on jälleen askel eteenpäin edellisestä Qwen 3.5 -sukupolvesta.

Mutta pelkän mallin vaihtaminen ja sen odottaminen, että kaikki toimii paremmin, olisi aivan liian helppoa. Valitettavasti yöunieni kustannuksella voin kertoa, ettei homma toimi niin.

Olen tarkistanut myös sitä, miten peli viestii tekoälyn kanssa, miten se välittää sille säännöt, tulkitsee sen vastaukset ja tarkistaa, että kerrottu sopii pelin tapahtumiin.

Tavoitteena on, että pelinjohtajamme osaa paremmin esimerkiksi:

- 📖 Pitää kerronnan johdonmukaisena ja muistaa aiemmat tapahtumat.
- 🌍 Kunnioittaa kunkin maailman miljöötä, erityispiirteitä ja sääntöjä.
- 🎭 Tulkita hahmoja ja kehittää luontevampia tilanteita.
- ⚔️ Soveltaa taistelumekaniikkoja, kykyjä ja loitsuja oikein.
- 🎒 Hallita tavaraluetteloita, varusteita, esineitä ja taloutta.
- 🎲 Kunnioittaa päätöksiäsi ottamatta hahmosi ohjaksia omiin käsiinsä.

Lyhyesti sanottuna: sen pitäisi keskittyä seikkailun vetämiseen eikä keksiä sääntökirjaa uusiksi aina huvittaessaan.

## ⚙️ Tekoälymoottorin uudistus

Olen päivittänyt myös teknologisen ytimen, jonka avulla tekoälyä voi käyttää suoraan omalla tietokoneellasi.

Päivitys tuo parannuksia päättelymoottoriin, muistinhallintaan, kontekstin käsittelyyn ja vastausten luomiseen.

Tärkeimpiä uudistuksia ovat:

- **llama.cpp:n ytimen** ja paikallisen suorituksen komponenttien päivitys.
- Käytettävissä olevan **näytönohjaimen muistin (VRAM)** tehokkaampi hyödyntäminen.
- Tekoälyn saamien **ohjeiden käsittelyn optimointi**.
- **Konteksti-ikkunan hallinnan parannukset** – konteksti-ikkuna tarkoittaa tietomäärää, jota tekoäly pystyy käsittelemään kerralla.
- **Spekulatiivinen generointi (MTP)** yhteensopivissa kokoonpanoissa. Tämä teknologia nopeuttaa vastausten muodostusta ennakoimalla ja tarkistamalla useita vastausosia.
- **Puutteellisten vastausten estoihin tehdyt parannukset**. Samalla vältetään se, että moottori hylkäisi turhaan vastauksia, jotka se pystyisi tuottamaan.

Yksi tärkeimmistä tavoitteistani on edelleen lyhentää odotusaikoja, erityisesti niillä, joiden näytönohjaimen muisti on vähäisempi.

Sillä myönnetään: on eri asia, että hahmosi joutuu odottamaan kolme päivää sepän valmistamaa miekkaa, kuin että sinäkin joudut odottamaan. 🔨

## 📚 Vähemmän byrokratiaa pelinjohtajalle, enemmän seikkailua sinulle

Yksi RolemIAsterin suurimmista haasteista on saada suhteellisen pieni tekoälymalli hallitsemaan kokonaisen roolipelin monimutkaisuutta.

Ei riitä, että sitä pyytää kirjoittamaan kauniin tarinan. Sen on ymmärrettävä maailma, hahmot ja niiden väliset suhteet, säännöt, tavaraluettelo, tekojesi seuraukset ja paljon muuta.

Siksi olen käyttänyt huomattavasti aikaa pelin sisäisten ohjeiden tarkistamiseen, ristiriitojen poistamiseen ja tekoälyn sekä itse pelimoottorin vastuiden selkeyttämiseen.

**Ajatus on yksinkertainen: tekoäly hoitaa luovuuden, ja moottori huolehtii asioista, jotka se pystyy laskemaan ja tarkistamaan täsmällisemmin.**

Mitä vähemmän tekoälyllä on tilaisuuksia mokata mekaniikoissa, sitä paremmin se voi keskittyä siihen, mikä meitä todella kiinnostaa: hyvän seikkailun luomiseen.

---

# 🖥️ Mitä tekoälymallia minun kannattaisi käyttää?

RolemIAsterissä on saatavilla erikokoisia paikallisia malleja, jotta voit valita laitteistosi mukaan sopivan vaihtoehdon.

- **🟢 Qwen 3.8 — 2B:** Kevyin vaihtoehto. Se käyttää vähemmän resursseja ja toimii nopeammin, mutta sen päättely- ja ymmärryskyky on rajallisempi.
- **🟡 Qwen 3.8 — 4B:** Välimalli niille, jotka etsivät tasapainoa suorituskyvyn ja laadun välillä.
- **🔵 Qwen 3.8 — 9B:** Suositeltu vaihtoehto, jos laitteistosi pystyy siihen. Se tulkitsee paremmin monimutkaisia tilanteita, seuraa ohjeita ja kehittää kerrontaa.

**Suurin malli ei aina ole paras valinta laitteistollesi.**

Jos valitset mallin, joka ylittää näytönohjaimesi suorituskyvyn, osa työstä on tehtävä järjestelmän muita resursseja käyttäen. Tämä voi pidentää vastausaikoja huomattavasti.

Pienempi malli, joka toimii sujuvasti, voi tarjota paljon miellyttävämmän pelikokemuksen kuin suuri malli, joka matelee eteenpäin.

## ⚠️ Tärkeää tietoa laitteistosta

### 🏠 Paikallinen tila — Ei kyselymaksuja ja parempi yksityisyys

Tekoäly suoritetaan omalla tietokoneellasi.

Suorituskyky riippuu pääasiassa näytönohjaimestasi, käytettävissä olevasta VRAM-muistista, valitusta mallista ja käsiteltävän kontekstin määrästä.

Steamin kauppasivulla ilmoitetut vaatimukset ovat edelleen suositeltu lähtökohta. Moottoriin tehdyt parannukset ja pienempien mallien saatavuus pyrkivät kuitenkin laajentamaan mahdollisuuksia pelata myös vaatimattomammilla tietokoneilla.

RolemIAster tukee useita kiihdytystekniikoita:

- **NVIDIA:** CUDA-kiihdytys.
- **AMD ja Intel:** Vulkan-kiihdytys yhteensopivissa kokoonpanoissa.

Kaikki optimointitekniikat eivät ole käytettävissä kaikilla näytönohjaimilla, eivätkä ne tarjoa samoja tuloksia.

Huomaa myös, että muut avoinna olevat ohjelmat saattavat viedä näytönohjaimen muistia, jota peli tarvitsee toimiakseen oikein.

### ☁️ Pilvitila — Ulkoinen tekoäly

Jos haluat käyttää ulkoisia tekoälypalveluita, kuten Google Geminiä, OpenAI:ta, DeepSeekiä, Groqia tai OpenRouteria, voit määrittää ne suoraan pelin tekoälyasetuksissa.

**Kaikki tekoälyn asetukset ovat nyt käytettävissä kaikille pelaajille!** Erikoiskomentoja tai käynnistysparametreja ei enää tarvita.

Tässä tilassa tekoäly suoritetaan palveluntarjoajan palvelimilla, mikä vähentää paikalliselle laitteistolle asetettuja vaatimuksia huomattavasti.

Tarvitset Internet-yhteyden ja asianmukaiset tunnistetiedot. Jotkin palveluntarjoajat voivat periä maksuja tai asettaa käyttörajoituksia valitsemasi palvelun mukaan.

---

# 🤖 Pieni annos todellisuutta

Vaikka pelinjohtajamme on kehittynyt paljon, se on silti tekoäly.

Paikallisessa käytössä kyse on suhteellisen pienistä malleista, joiden on toimittava kotitietokoneella – ei datakeskuksessa, jossa on niin paljon näytönohjaimia, että niillä voisi lämmittää kokonaisen kaupungin.

Jos Piilaakson jättiläisilläkin on valtavine infrastruktuureineen edelleen vaikeuksia erottaa todellisuutta erityisen vakuuttavasta hallusinaatiosta, voit kuvitella, miten haastavaa on saada kotikäyttöön tarkoitettu malli vetämään kokonaista roolipelikampanjaa.

Se voi tehdä virheitä, tulkita tilanteen väärin, unohtaa yksityiskohtia tai tehdä kyseenalaisia kerronnallisia päätöksiä.

Minun tehtäväni on sekä parantaa sen suorituskykyä että rakentaa järjestelmä, joka vähentää näitä virheitä, havaitsee ne mahdollisuuksien mukaan ja estää niitä pilaamasta seikkailuasi.

**Tavoitteena ei ole, että tekoäly kirjoittaa sinulle valmiin tarinan, vaan että se pystyy luomaan tarinan yhdessä kanssasi.**

Juuri tämä vapaus tekee RolemIAsteristä erityisen ja samalla siitä niin pirullisen vaikean kehittää.

---

# ❤️ Odotusten hallinta ja tyytyväisyystakuu

Jos päädyit tänne odottaen täysin valmista ja virheetöntä AAA-suurpeliä, emme ole vielä siinä pisteessä.

RolemIAster on itsenäinen, kokeellinen ja jatkuvasti kehittyvä projekti. Jotkin sen teknologioista kehittyvät niin nopeasti, että eilinen mullistava ratkaisu voi tänään olla jo arkeologinen muinaisjäänne.

Jos peli tuntuu sinusta vielä liian keskeneräiseltä tai tietokoneesi ei tarjoa odottamaasi pelikokemusta, ymmärrän täysin, jos pyydät hyvitystä Steamin ehtojen mukaisesti.

Odotan sinua mielelläni takaisin, kun peli on kypsempi. Silloin voit tietenkin maksaa siitä 40 tai 60 dollaria, joita valmis peli saattaa maksaa. 😉

Nykyinen hinta on tapani kiittää niitä, jotka ovat päättäneet luottaa tähän projektiin jo sen varhaisissa vaiheissa.

Kaikille teille, jotka olette yhä mukana, lähetätte virheraportteja, jaatte seikkailujanne, ehdotatte parannuksia ja kestätte virtuaalisen pelinjohtajamme satunnaiset eksistentiaaliset kriisit:

**KIITOS.**

Monet nykyisistä parannuksista ovat olemassa juuri siksi, että joku teistä viitsi kertoa minulle, mikä ei toiminut tai miten jokin voisi toimia paremmin.

**RolemIAsteriä rakennetaan teitä varten, ei teistä välittämättä.**

Mutta nyt riittää puhe näytönohjaimista, kielimalleista ja muusta teknologisesta noituudesta.

Maailmoja odottaa tutkittavana, luolastoja ryöstettävänä ja kauheita päätöksiä tehtävänä – niiden seurauksia ei voi mitenkään ennustaa.

*Olkoon noppa aina puolellasi, älköönkä pelinjohtajasi keksikö lohikäärmettä improvisoiden keskelle kapakkaa!* 🐉🎲

<!-- source_hash: 81929ee5 -->