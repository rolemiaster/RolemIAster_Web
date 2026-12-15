# 📢 Zpráva od vývojáře (Předběžný přístup)

Vítejte v RolemIAsteru!

Než se vrhnete do dalšího velkého dobrodružství, rád bych vám na minutku ukradl pozornost a řekl vám pár věcí. Slibuji, že budu stručný… i když jako vývojář hry na hrdiny už víte, že vedlejší úkoly se mají tendenci komplikovat. 🎲

RolemIAster je stále v **Předběžném přístupu (Early Access)**.

Za tímto projektem stojím pořád jen já, ve společnosti své klávesnice, znepokojivého množství kávy a umělé inteligence, která občas vypadá, jako by měla vlastní plány na ovládnutí světa.

Hra se od svých prvních verzí výrazně posunula. Mnoho jejích mechanik prošlo revizí, jiné byly přestavěny od základů a některé byly rovnou poslány na hřbitov špatných nápadů.

Ještě je před námi spousta práce, ale každá aktualizace nás přibližuje ke hře, kterou jsem vždycky chtěl vytvořit a jejíž podobu mi mnozí z vás pomohli utvářet.

---

# 🚀 VÍTEJTE V QWEN 3.8! NOVÝ MOZEK, NOVÝ MOTOR A SPOUSTA DOTAŽENÝCH ŠROUBKŮ

## 🧠 Chytřejší vypravěč

Aktualizoval jsem místní generování umělé inteligence na **Qwen 3.8**, což představuje další krok vpřed oproti předchozí generaci Qwen 3.5.

Jenže vyměnit model a čekat, že všechno bude fungovat lépe, by bylo příliš snadné. A bohužel pro můj spánek to takhle nefunguje.

Zrevidoval jsem také způsob, jakým hra komunikuje s umělou inteligencí, jak jí předává pravidla, jak vyhodnocuje její odpovědi a jak ověřuje, zda to, co vypráví, dává v rámci hry smysl.

Cílem je, aby náš vypravěč lépe zvládal například:

- 📖 Udržovat příběhovou konzistenci a pamatovat si předchozí události.
- 🌍 Respektovat prostředí, specifika a pravidla jednotlivých světů.
- 🎭 Ztvárňovat postavy a rozvíjet přirozenější situace.
- ⚔️ Správně uplatňovat bojové mechaniky, schopnosti a kouzla.
- 🎒 Spravovat inventáře, vybavení, předměty a ekonomiku.
- 🎲 Respektovat vaše rozhodnutí a nepřebírat kontrolu nad vaší postavou.

Stručně řečeno, aby se věnoval vedení dobrodružství a nevymýšlel si pravidla pokaždé, když se mu zachce.

## ⚙️ Modernizace motoru umělé inteligence

Aktualizoval jsem také technologické jádro, které umožňuje spouštět umělou inteligenci přímo ve vašem počítači.

Tato aktualizace přináší vylepšení inferenčního enginu, správy paměti, zpracování kontextu a generování odpovědí.

Mezi hlavní novinky patří:

- **Aktualizace jádra llama.cpp** a jeho komponent pro místní spouštění.
- **Lepší využití dostupné grafické paměti (VRAM)**.
- **Optimalizace zpracování pokynů**, které umělá inteligence dostává.
- **Vylepšení správy kontextového okna**, tedy množství informací, které může umělá inteligence zpracovávat současně.
- **Spekulativní generování (MTP)** v kompatibilních konfiguracích. Tato technologie umožňuje předvídat a ověřovat několik částí odpovědi, a tím urychlit její generování.
- **Vylepšení ochrany před neúplnými odpověďmi** a omezení případů, kdy engine zbytečně zahodí odpověď, kterou by dokázal vygenerovat.

Jedním z mých hlavních cílů je i nadále zkracovat dobu čekání, zejména pro ty z vás, kteří máte grafické karty s menší pamětí.

Protože buďme upřímní: něco jiného je, když vaše postava musí tři dny čekat, než jí kovář dokončí meč, a něco úplně jiného je, když musíte čekat také vy. 🔨

## 📚 Méně byrokracie pro vypravěče, více dobrodružství pro vás

Jednou z největších výzev RolemIAsteru je zajistit, aby relativně malá umělá inteligence zvládla komplexitu celé hry na hrdiny.

Nestačí ji požádat, aby napsala hezký příběh. Musí rozumět světu, postavám, jejich vztahům, pravidlům, inventáři, důsledkům vašich činů a mnoha dalším věcem.

Proto jsem věnoval značné úsilí revizi interních pokynů hry, odstraňování rozporů a lepšímu rozdělení odpovědnosti mezi umělou inteligenci a samotný herní engine.

**Filozofie je jednoduchá: nechat umělou inteligenci starat se o kreativitu a motor o to, co dokáže přesněji vypočítat a ověřit.**

Čím méně příležitostí dáme umělé inteligenci k chybám v mechanických otázkách, tím více se bude moci věnovat tomu, co nás skutečně zajímá: vytváření skvělého dobrodružství.

---

# 🖥️ Jaký model umělé inteligence bych měl používat?

RolemIAster nabízí místní modely různých velikostí, které se přizpůsobí možnostem vašeho počítače.

- **🟢 Qwen 3.8 — 2B:** Nejlehčí varianta. Upřednostňuje nízkou spotřebu prostředků a rychlost, ale za cenu nižší schopnosti uvažovat a porozumět.
- **🟡 Qwen 3.8 — 4B:** Střední varianta pro ty, kteří hledají rovnováhu mezi výkonem a kvalitou.
- **🔵 Qwen 3.8 — 9B:** Doporučená varianta, pokud ji váš hardware zvládne. Nabízí lepší schopnost vyhodnocovat složité situace, řídit se pokyny a rozvíjet příběh.

**Největší model není vždy pro váš počítač tou nejlepší volbou.**

Pokud vyberete model, který překračuje možnosti vaší grafické karty, část práce bude muset probíhat s využitím dalších systémových prostředků, což může výrazně prodloužit dobu odezvy.

Menší model, který běží plynule, může nabídnout mnohem příjemnější zážitek než velký model, který se sotva plouží.

## ⚠️ Důležité informace o hardwaru

### 🏠 Místní režim — Bez poplatků za jednotlivé dotazy a s větším soukromím

Umělá inteligence běží přímo ve vašem počítači.

Výkon závisí především na vaší grafické kartě, dostupné paměti VRAM, vybraném modelu a množství kontextu, které musí zpracovat.

Požadavky uvedené na stránce hry ve službě Steam zůstávají doporučeným vodítkem. Vylepšení enginu a dostupnost menších modelů však mají rozšířit možnosti hraní i na skromnějších počítačích.

RolemIAster podporuje různé technologie akcelerace:

- **NVIDIA:** akcelerace pomocí CUDA.
- **AMD a Intel:** akcelerace pomocí Vulkanu v kompatibilních konfiguracích.

Ne všechny optimalizační technologie jsou dostupné pro každou grafickou kartu a jejich výsledky se mohou lišit.

Mějte také na paměti, že jiné spuštěné programy mohou spotřebovávat grafickou paměť, kterou hra potřebuje ke správnému fungování.

### ☁️ Cloudový režim — Externí umělá inteligence

Pokud raději používáte externí služby umělé inteligence, například Google Gemini, OpenAI, DeepSeek, Groq nebo OpenRouter, můžete je nastavit přímo v panelu nastavení umělé inteligence ve hře.

**Všechny možnosti nastavení umělé inteligence jsou nyní odemčené pro všechny hráče!** Už není potřeba používat speciální příkazy ani parametry při spuštění.

V tomto režimu probíhá zpracování umělé inteligence na serverech poskytovatele, což výrazně snižuje nároky na místní hardware.

Budete potřebovat připojení k internetu a příslušné přihlašovací údaje. Někteří poskytovatelé mohou podle zvoleného tarifu účtovat poplatky nebo uplatňovat limity využití.

---

# 🤖 Trocha reality

Ať už se náš vypravěč zlepšil sebevíc, pořád je to umělá inteligence.

A v případě místního spouštění mluvíme o relativně malých modelech, které musí běžet na běžném domácím počítači, nikoli v datovém centru s tolika grafickými kartami, že by dokázaly vytopit celé město.

Jestliže i technologičtí giganti ze Silicon Valley s obrovskou infrastrukturou stále mají potíže rozlišit skutečnost od obzvlášť přesvědčivé halucinace, představte si, jak náročné je přimět domácí model, aby vedl celou kampaň hry na hrdiny.

Může se splést, špatně pochopit situaci, zapomenout na nějaký detail nebo učinit diskutabilní příběhové rozhodnutí.

Mým úkolem je nejen zlepšovat jeho výkon, ale také vytvářet systém, který tyto chyby omezuje, pokud možno je odhaluje a brání tomu, aby vám zkazily dobrodružství.

**Cílem není, aby za vás umělá inteligence napsala předem daný příběh, ale aby s vámi dokázala příběh vytvářet.**

Právě tato svoboda dělá RolemIAster výjimečným a zároveň z něj činí ďábelsky složitý projekt na vývoj.

---

# ❤️ Očekávání a záruka spokojenosti

Pokud jste až sem dočetli v očekávání hotového AAA trháku bez jediné chyby, ještě jsme tak daleko nedošli.

RolemIAster je nezávislý, experimentální projekt, který se neustále vyvíjí. Některé jeho technologie postupují tak rychle, že to, co bylo včera revolučním řešením, se dnes může stát archeologickým artefaktem.

Pokud máte pocit, že je hra pro vás stále příliš nedodělaná nebo že vám váš počítač neposkytuje očekávaný zážitek, naprosto pochopím, když požádáte o vrácení peněz v souladu s podmínkami služby Steam.

Budu rád, když se vrátíte, až bude hra vyzrálejší, a samozřejmě tehdy zaplatíte těch 40 nebo 60 dolarů, které může po dokončení stát. 😉

Současná cena je mým způsobem, jak poděkovat těm, kteří se rozhodli tomuto projektu důvěřovat už od jeho prvních fází.

Všem, kteří tu stále jste, posíláte hlášení o chybách, sdílíte svá dobrodružství, navrhujete vylepšení a snášíte občasné existenciální krize našeho virtuálního vypravěče:

**DĚKUJI.**

Mnohá vylepšení, která dnes můžete využívat, vznikla právě proto, že si někdo z vás dal tu práci a vysvětlil mi, co nefungovalo nebo jak by to mohlo fungovat lépe.

**RolemIAster se vytváří na míru vám, ne bez vás.**

A teď už dost řečí o grafických kartách, jazykových modelech a další technologické magii.

Čekají na nás světy k prozkoumání, kobky k vyplenění a hrozná rozhodnutí s naprosto nepředvídatelnými následky.

*Ať vám kostky přejí a ať se váš vypravěč nerozhodne uprostřed krčmy jen tak improvizovat s drakem!* 🐉🎲

<!-- source_hash: 81929ee5 -->