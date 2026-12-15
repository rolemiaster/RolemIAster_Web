****************************************************************************************************
15/12/2026 06:25 - RolemIAster: yhteisön Qwen 3.5:stä Qwen 3.8:aan - Beta_v064
****************************************************************************************************
- What's New (FI):
  Edellisen päivityksen jälkeen **uudistin RolemIAsterin pelimoottorin perusteellisesti** ja tein **satoja pieniä muutoksia**. On eri asia, kuulostaako kohtaus hyvältä vai tekeekö peli sen, mitä se juuri kertoi. Juuri siihen olen keskittynyt eniten.
  
  Virheiden löytämiseksi **laitoin useita uusimman sukupolven tekoälymalleja pelaamaan**. Ne tekivät päätöksiä, joutuivat pulaan ja antoivat minulle runsaasti korjattavaa. Kun näin, missä kohtaa pelikerta meni pieleen, pääsin käsiksi sellaisten virheiden juurisyihin, joita ei saanut korjattua vaihtamalla muutamaa lausetta.
  
  - 🎲 **Yhteisön Qwen 3.5:stä Qwen 3.8:aan.** Päivitin paikallisia pelikertoja ohjaavan mallin. Koot 2B, 4B ja 9B ovat edelleen saatavilla.
  - **Seikkailu, joka ei käynnisty, ei jää puolitiehen.** Peli vastaa edelleen, kun se valmistelee ensimmäistä kohtausta. Jos se ei pysty käynnistämään seikkailua, peliä ei jätetä puoliksi luoduksi.
  - **Jos lataus epäonnistuu, voit jatkaa siitä, mihin jäit.** Jos yrität avata toisen pelin ja jokin menee pieleen, aiemmin avoinna ollut peli pysyy auki.
  - **Voit peruuttaa tekoälyn odottamisen** sulkematta peliä.
  - **Hahmolomake säilyttää kykyjen jaon.** Korjasin myös tilanteita, joissa varaosaimplantti laskettiin käytössä olevaksi implantiksi.
  - **Jos kaupat jäävät tekemättä, sinua ei veloiteta.** Ostosten, korjausten ja implanttien ei enää pitäisi viedä rahojasi ja jättää sinua ilman sovittua, jos tapahtuma epäonnistuu.
  - **Kerronta ei siirrä hahmoasi maagisesti.** Jos pelinjohtaja lähettää hahmosi paikkaan, jota ei ole olemassa, peli hylkää siirron.

****************************************************************************************************
10/05/2026 02:24 - Pitkätestit: todellisiin mekaniikoihin kytketyt toimet - Beta_v063
****************************************************************************************************
- What's New (FI):
  - **🧩 Todellisemmat seuraukset toimille**
    - Olen korjannut tilanteita, joissa tarina kertoi käyttäneesi taitoa, esinettä, implanttia tai resurssia, mutta pelilappu ei aina heijastanut tapahtunutta tarkasti.
    - Tämän jälkeen toimien kuluttamaa kestävyyttä, ammusmääriä tai kulutettavia esineitä, vihollisia koskevia vaikutuksia sekä hahmon saavuttamaa edistymistä tulisi havaita paremmin.
  - **🛒 Luotettavampi kauppa ja palvelut**
    - Ostaminen, implanttien asentaminen, kulutettavien esineiden käyttö ja myyjien kohtaaminen tuntuisivat johdonmukaisemmilta.
    - Jos tilanteessa mainitaan olevan palvelu saatavilla, peli tulisi vastata paremmin hyödyllisillä vaihtoehdoilla ja vähemmän hetkillä, joita kysellään: "No, missä nyt painan?".
  - **🌍 Selkeämpi identiteetti fantasia- ja cyberpunk-aiheisissa**
    - Olen vähentänyt harvinaisia sekoituksia ympäristötyylejä välillä. Keski-aiheiset maailmat puhuisivat enemmän keski-aiheisten maailmojen kielellä, ja cyberpunk-maailmat nojautuisivat enemmän teknologiaan, implantteihin, kaupunkipalveluihin ja tyylinsä mukaiseen varusteeseen.
    - Tämä vaikuttaa erityisesti kauppoihin, tilanteisiin, resursseihin ja ympäristön yksityiskohtiin.
  - **🎲 Miellyttävämpi pelin alku**
    - Hahmon luomisen ja tarinan aloittamisen välillä olevalla ruudulla ei enää pitäisi näkyä valtavia sisäisiä tietopaketteja.
    - Se näyttää nyt roolipelin latausruudulta, muuttuu ympäristötyylin mukaan ja voi näyttää lyhyitä oppeja käsikirjasta valmistauduttuaan ensimmäiseen tilanteeseen.
    - Se voi myös valmistella kontekstiin liittyvää kuvaa ilman, että joudut odottamaan: jos se ehtii ajoissa, se ilmestyy; jos ei, peli alkaa silti.
  - **🛡️ Paremmat ratkaisut tappioon ja tajunnan menetykseen**
    - Olen korjannut sitä, mitä tapahtuu, kun elopisteet (PV) laskevat nollaan vaikeustasosta riippuen.
    - Helppoa ja normaalia vaikeutta hahmo menee tajuttomuuteen ja tarina jatkuu kontekstuaalisella aikasaltilla. Vaikeassa vaikeustasossa, jos vastustuskyky epäonnistuu, peli näyttää kontekstuaalisen kuoleman ja selkeän ruudun hyväksymistä ja uudelleenvalintaa varten.
    - Tämä estää tarinan jatkumisen kuin mitään ei olisi tapahtunut, vaikka hahmo olisi jo maassa. Tappion tunteminen on hyvä; pelin ohittaminen ei ole.
  - **🧩 Muistisavuisemmat pelit**
    - Pelin lataaminen tai useiden vuorojen eteneminen tulisi jatkua paremmin siitä, mitä näit viimeksi ruudulla.
    - Se tulisi myös muistaa paremmin päätösi todellisia aikeita, vähentämällä vastauksia, jotka näyttävät palaavan taaksepäin tai tulkitsevat vaihtoehdon liian yleisesti.
  - **✂️ Lue helpompi tarinankertoja**
    - Olen säätänyt tutkimusvastauksia, jotta ne eivät muuttuisi uudelleen valtaviksi tekstiseiniksi.
    - Tarinankertoja voi olla rikasta, mutta se tulisi hengittää paremmin kappaleiden välillä ja olla helpompi lukea pitkissä peleissä.
  - **🧼 Vähemmän harvinaisia jäämiä ruudulla**
    - Olen siivonut tilanteita, joissa voitiin näkyä etikettejä, outoja muotoiluja, toistuvia vaihtoehtoja tai tekstejä, jotka eivät tulisi pelaajalle.
    - Yleisesti ottaen käyttöliittymä tulisi näyttää enemmän tarinaa ja vähemmän saumoja.
  - **🔧 Stabiilimpi pitkiä istuntoja**
    - Olen tarkistanut pitkät istunnot pelaamalla hahmon luomista, kauppaa, implantteja, taistelua, kulutettavia esineitä, ammusmääriä, pelin latausta ja jatkuvuutta varten.
    - Tämän osion tavoite on selvä: vähemmän keskeytyksiä, vähemmän ristiriitoja ja enemmän tunnetta siitä, että tekemäsi asiat tarinassa painavat pelissä.

****************************************************************************************************
27/04/2026 18:22 - Yhteisemmät maailmat, johdonmukaisempi perehdytys ja taistelu - Beta_v062
****************************************************************************************************
- What's New (FI):
  - **🌍 Selvästi järkevämpiä yhteisiä maailmoja**
    - Olen parantanut jatkuvuutta, kun useampi hahmo jakaa saman maailman. Nyt peli hyödyntää paremmin jo olemassa olevia paikkoja ja jättää vähemmän tilaa mielikuvituksellisille "samalle alueelle eri nimellä ja eri hatulla".
    - Olen myös korjannut sijaintitietoja valitsimessa ja hahmokortissa, jotta jokainen hahmo näyttää todellisen sijaintinsa eikä naapurin lainaamaansa.
  - **👥 Johdonmukaisemmat NPC:t ja vähemmän kaksoisolentoja**
    - Olen vahvistanut logiikkaa niin, että jo olemassa oleva NPC ilmestyy takaisin omana itsenään silloin kun sen pitäisi, sen sijaan että se keksittäisiin uudelleen eri nimellä, eri kasvoilla tai sumusta ilmestyneenä uutena korttina.
    - Lisäksi hahmon aiheuttaman vihamielisyyden ei pitäisi enää maagisesti levitä kaikkiin muihin. Jos Kaelen suuttuu sinulle, ideana on, että hän suuttuu sinulle... ei koko ihmislajille.
  - **🎬 Vähemmän outoa teatteria aloituksissa ja tutkimusmatkoilla**
    - Olen korjannut useita tapauksia, joissa kerronta antoi ymmärtää jonkun olevan edessäsi, mutta järjestelmä ei tukenut sitä. Nyt on vähemmän kummitusmyyjiä, vähemmän haihtuneita keskustelukumppaneita ja vähemmän kohtauksia, jotka muistuttavat budjetiltaan köyhää kokeellista näytelmää.
    - Olen myös vähentänyt tapauksia, joissa tekoäly ujutti lahjoja, varastoa tai tarinallisia esineitä vääriin paikkoihin, erityisesti saapumis- ja alkukohtauksissa.
  - **⚔️ Vähemmän kompasteluja taistelussa ja päätöksissä**
    - Olen vahvistanut jatkuvuutta tutkimisen ja taistelun välillä, jotta taisteluun siirtyminen riippuu paremmin todella läsnä olevista NPC:istä eikä tarinallisesta savusta.
    - Olen myös korjannut useita jumituksia, joissa kohtaus jatkui, mutta käyttöliittymä päätyi huonoihin tai yleisiin päätöksiin. Vähemmän "Jatka" ilman syytä, enemmän todellisia ja tarkoituksellisia valintoja.
  - **🧬 Luotettavampi hahmonluonti ja ympäristöt**
    - Hahmon satunnainen luonti on taas vakaampi ja kunnioittaa paremmin pelin odottamaa elämäkertamuotoa.
    - Olen korjannut useita ympäristö- ja resurssien epäjohdonmukaisuuksia, jotta cyberpunk, fantasia ja niiden johdannaiset eivät sekoitu kuin keskiaikainen taverna ja salainen leikkaussali olisivat vuokranneet saman tilan.

****************************************************************************************************
23/04/2026 03:01 - Pelattavuuskorjauksia - Beta_v061
****************************************************************************************************
- What's New (FI):
  - **📖 Sujuvampi tutkimusmatkailu**
    - Estin tutkimusmatkailun vuoroja kantamasta mukanaan sääntöjä pelin muista vaiheista. Tämä vähentää turhaa täytettä, outoja toistoja ja kohtauksia, jotka tuntuivat aiemmin jatkuvan tarpeettomasti, vaikka kaikki olennainen oli jo sanottu.
    - Hioin myös sävyä siten, että kerronta säilyttää syvyytensä ilman, että jokainen vuorovaikutus muuttuu romaanin mittaiseksi.
  - **🎯 Tilanteeseen sopivammat painikkeet**
    - Korjasin useita tapauksia, joissa tekoäly jätti käyttöliittymän tarjoamaan vain geneerisiä painikkeita.
    - Peli tunnistaa nyt nämä polut paremmin ja muuttaa ne todellisiksi valinnoiksi, joten "kaunista tekstiä, mutta mitä tässä pitäisi klikata?" -tyyppisiä tilanteita pitäisi esiintyä vähemmän.
  - **🦾 Cyberpunk kuulostaa ja toimii taas cyberpunkilta**
    - Korjasin ympäristöjen sekoittumisen, joka saattoi tuoda keskiaikaisia elementtejä hahmonluontiin cyberpunk-maailmoissa.
    - Korjasin myös ihmisyyden laskennan ja näyttämisen, jotta se toimii oikein myös nimetyissä maailmoissa. Jos hahmolla on implantteja, peli ei enää kohtele häntä ikään kuin hänen suurin ongelmansa olisi manan loppuminen.
  - **💰 Luotettavampi kaupankäynti**
    - Varmistin, että kauppiaaksi kuvailtu hahmo tunnistetaan järjestelmässä oikein myyjäksi, mikä estää turhat lukkotilanteet kaupankäyntiä avattaessa.
    - Lisäksi esineitä geneeriselle kauppiaalle myytäessä hinta on jälleen oikea, eikä enää sellainen tarjous, joka saa kääntymään kannoillaan.
  - **🎬 Johdonmukaisemmat pelin aloitukset**
    - Vahvistin alkuasetelmien johdonmukaisuutta silloin, kun peli esittelee hahmon edessä olevan henkilön, jotta vähennetään tilanteita, joissa kerronta vihjaa selkeästä läsnäolosta, mutta järjestelmä ei tue sitä riittävästi.

