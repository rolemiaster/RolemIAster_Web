****************************************************************************************************
15/12/2026 06:25 - RolemIAster: od Qwen 3.5 ke komunitnímu Qwen 3.8 - Beta_v064
****************************************************************************************************
- What's New (CS):
  Od poslední aktualizace jsem **kompletně přepracoval engine RolemIAsteru** a provedl **stovky drobných změn**. Jedna věc je, aby scéna zněla dobře; druhá, aby hra skutečně udělala to, co právě popsala. Právě na tom jsem zapracoval nejvíc.
  
  Abych našel chyby, **nechal jsem několik nejnovějších modelů AI hrát**. Rozhodovaly se, dostávaly se do potíží a zanechaly mi spoustu práce. Když jsem viděl, v jakém okamžiku se hra pokazila, mohl jsem se dostat ke kořenům chyb, které nešlo opravit pouhou úpravou pár vět.
  
  - 🎲 **Od Qwen 3.5 ke komunitnímu Qwen 3.8.** Aktualizoval jsem model, který řídí místní hry. Velikosti 2B, 4B a 9B zůstávají.
  - **Dobrodružství, které se nespustí, nezůstane napůl rozehrané.** Hra dál reaguje, zatímco připravuje první scénu. Pokud se ji nepodaří spustit, nezůstane po ní napůl vytvořená hra.
  - **Když se načítání nezdaří, pokračuješ tam, kde jsi skončil.** Pokud se pokusíš otevřít jinou hru a něco se pokazí, ta dosud otevřená zůstane k dispozici.
  - **Můžeš zrušit čekání na AI** bez zavření hry.
  - **Karta postavy zachovává rozdělení dovedností.** Opravil jsem také případy, kdy se náhradní implantát počítal, jako bys ho měl nasazený.
  - **Když se dohoda neuzavře, nic ti nenaúčtují.** Nákupy, opravy a implantáty by tě už neměly připravit o peníze i o to, na čem jste se dohodli, když transakce selže.
  - **Vyprávění nehýbe tvou postavou jako kouzlem.** Pokud tě vypravěč pošle na místo, které neexistuje, hra tento pohyb odmítne.

****************************************************************************************************
10/05/2026 02:24 - Testy hráčů: propojené akce s reálnými mechanikami - Beta_v063
****************************************************************************************************
- What's New (CS):
  - **🧩 Akce s reálnějšími důsledky**
    - Opravil jsem případy, kdy příběh uváděl, že jste použili schopnost, předmět, implantát nebo zdroj, ale následně list nezobrazoval události správně.
    - Od teď by se mělo lépe poznat, kdy akce spotřebovává vytrvalost, munici nebo spotřební materiál, kdy ovlivňuje nepřítele a kdy postava získává pokrok za to, co právě udělala.
  - **🛒 Spolehlivější obchody a služby**
    - Koupě, instalace implantátů, používání spotřebního materiálu a jednání s prodavači by mělo působit konzistentněji.
    - Pokud scénář uvádí, že je k dispozici služba, hra by měla lépe reagovat užitečnými možnostmi a méně situacemi typu "dobře, a teď kde stisknu?".
  - **🌍 Jasněji definovaná fantasy a cyberpunk atmosféra**
    - Snížil jsem zvláštní smíšení různých ambient. Světová nastavení ve stylu fantasy by měla více připomínat středověké světy, zatímco cyberpunk světy by se měly více opírat o technologii, implantáty, městské služby a vybavení typické pro jejich styl.
    - To se týká především obchodů, scénářů, zdrojů a detailů prostředí.
  - **🎲 Příjemnější začátek hry**
    - Obrazovka mezi vytvořením postavy a začátkem příběhu již by neměla zobrazovat obrovské bloky vnitřních informací.
    - Nyní má vzhled role-playing obrazovky načítání, mění se podle ambientu a může zobrazit stručné rady z manuálu během přípravy první scény.
    - Může také připravit obrázek související s kontextem bez nutnosti dlouhé čekání: pokud stihne, objeví se; pokud ne, hra se stejně začne.
  - **🛡️ Lepší řešení porážky a bezvědomí**
    - Opravil jsem, co se děje při dosažení 0 životů podle obtížnosti.
    - V obtížnosti lehké a střední postava padne do bezvědomí a příběh pokračuje s kontextuálním časovým skokem. V obtížnosti těžké, pokud selže odolnost, hra zobrazí kontextuální smrt a jasnou obrazovku pro potvrzení a návrat k výběru.
    - To zabraňuje situaci, kdy by příběh pokračoval jako nic, když je postava již na zemi. Že porážka bolí, je v pořádku; že hra tuto porážku ignoruje, to už ne.
  - **🧩 Hry s větší pamětí**
    - Při načítání hry nebo přechodu několika tahů by hra měla lépe pokračovat od toho, co jste naposledy viděli na obrazovce.
    - Také by měla lépe pamatovat skutečný záměr vašich rozhodnutí, čímž sníží odpovědi, které působí, že se vrací zpět, nebo interpretuje možnost příliš obecně.
  - **✂️ Příběh snazší k čtení**
    - Upravil jsem odpovědi na průzkum, aby se již znovu nestaly obrovskými stěnami textu.
    - Příběh může stále bohatý, ale měl by lépe dýchat mezi odstavci a být čitelnější během dlouhých her.
  - **🧼 Méně zvláštních zbytků na obrazovce**
    - Vyčistil jsem případy, kdy se mohly objevovat štítky, zvláštní formáty, duplikované možnosti nebo texty, které by neměly dorazit k hráči.
    - Obecně by rozhraní mělo zobrazovat více příběhu a méně švů.
  - **🔧 Více stability v dlouhých relacích**
    - Prohlídl jsem si prodloužené relace hraní s tvorbou postavy, obchodem, implantáty, bojem, spotřebním materiálem, municí, načítáním hry a pokračováním.
    - Cílem tohoto bloku je jasný: méně přerušení, méně nekoherencí a více pocitu, že to, co děláte ve příběhu, má váhu uvnitř hry.

****************************************************************************************************
27/04/2026 18:22 - Sdílené světy, nástup a boj soudržnější - Beta_v062
****************************************************************************************************
- What's New (CS):
  - **🌍 Sdílené světy mnohem rozumnější**
    - Vylepšil jsem kontinuitu, když více postav sdílí stejný svět. Hra nyní lépe znovu používá již platná místa a ponechává méně prostoru pro vymýšlení „stejné oblasti, ale s jiným názvem a jiným kloboukem“.
    - Opravil jsem také informace o poloze v selektoru a na kartě, aby každá postava zobrazovala svou skutečnou polohu, nikoli půjčenou od souseda.
  - **👥 Soudržnější NPC a méně náchylní k rozštěpení osobnosti**
    - Posílil jsem logiku, aby se již existující NPC vrátil jako sám sebou, když má, místo aby se vymýšlel s jiným jménem, jinou tváří nebo novou kartou vyšlou z mlhy.
    - Navíc nepřátelství vyvolané postavou by již nemělo magicky kontaminovat všechny ostatní. Pokud se na vás Kaelen naštve, je záměr, aby se naštval na vás... ne na celý lidský rod.
  - **🎬 Nástupy do hry a průzkum s menším podivným divadlem**
    - Opravil jsem několik případů, kdy vyprávění naznačovalo, že před vámi někdo stojí, ale systém to zespodu nepodporoval. Nyní je méně přízračných prodejců, méně mizících mluvčích a méně scén, které vypadají jako nízkorozpočtová experimentální hra.
    - Také jsem snížil počet případů, kdy AI vkládala dárky, zásoby nebo narativní předměty tam, kam neměla, zejména při příchodech a v prvních scénách.
  - **⚔️ Boj a rozhodnutí s menším počtem zakopnutí**
    - Posílil jsem kontinuitu mezi průzkumem a bojem, takže vstup do boje lépe závisí na skutečně přítomných NPC a ne na narativním kouři.
    - Opravil jsem také několik záseků, kde scéna běžela dál, ale rozhraní upadlo do špatných nebo obecných rozhodnutí. Méně „Pokračovat“ jen tak, více možností se skutečným záměrem.
  - **🧬 Spolehlivější tvorba postav a prostředí**
    - Náhodná tvorba postav je opět stabilnější a lépe respektuje biografický formát, který hra očekává.
    - Upravil jsem několik nesrovnalostí v prostředí a zdrojích, aby se kyberpunk, fantasy a jejich odvozeniny nemíchaly, jako by se středověká krčma a ilegální operační sál rozhodly pronajmout si stejný prostor.

****************************************************************************************************
23/04/2026 03:01 - Opravy hratelnosti - Beta_v061
****************************************************************************************************
- What's New (CS):
  - **📖 Průzkum s lepším tempem**
    - Zamezil jsem tomu, aby průzkumné tahy přebíraly pravidla z jiných částí hry. To snižuje nadbytečné odpovědi, podivná opakování a scény, které dříve působily dojmem, že chtějí pokračovat dál, i když už bylo vše řečeno.
    - Také jsem vyladil tón tak, aby si vyprávění zachovalo svou hloubku, ale přitom se nesnažilo v každé interakci napsat celý román.
  - **🎯 Tlačítka, která lépe odpovídají situaci**
    - Opravil jsem několik případů, kdy AI nechala rozhraní využívat generická tlačítka.
    - Hra nyní lépe rozpozná tyto cesty a přetvoří je ve skutečná rozhodnutí, takže by mělo být méně momentů, kdy si říkáte: „všechno hezké, ale na co mám sakra kliknout“.
  - **🦾 Kyberpunk opět zní a funguje jako kyberpunk**
    - Opravil jsem mixování prostředí, které mohlo při tvorbě postav ve světech kyberpunku zahrnout středověké prvky.
    - Také jsem opravil ukazatel Lidskosti, aby se opět správně vypočítával a zobrazoval, a to i ve světech s vlastním jménem. Pokud má postava implantáty, hra by se k ní už neměla chovat, jako by jejím největším problémem byl nedostatek many.
  - **💰 Spolehlivější obchodování**
    - Zajistil jsem, aby obchodník, který je takto vykreslen v příběhu, byl systémem správně rozpoznán jako prodejce, čímž se předchází absurdním blokacím při otevření obchodu.
    - Navíc při prodeji předmětů generickému obchodníkovi je cena opět správná a nejedná se o nabídku, která vás nutí raději tasit meč a v tichosti odejít.
  - **🎬 Konzistentnější začátky hry**
    - Posílil jsem koherenci úvodních scén, kdy hra někoho fyzicky představí před postavou, abych omezil případy, kdy příběh naznačoval jasnou přítomnost, ale systém ji pod kapotou nedokázal dostatečně podpořit.

