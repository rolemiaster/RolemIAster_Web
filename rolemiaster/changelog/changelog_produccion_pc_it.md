****************************************************************************************************
15/12/2026 06:25 - RolemIAster: da Qwen 3.5 a Qwen 3.8 della community - Beta_v064
****************************************************************************************************
- What's New (IT):
  Dall’ultimo aggiornamento ho **rinnovato da cima a fondo il motore di RolemIAster** e apportato **centinaia di piccole modifiche**. Una cosa è che una scena suoni bene; un’altra è che il gioco faccia ciò che ha appena raccontato. È lì che ho messo mano più di tutto.
  
  Per trovare i problemi, **ho messo diversi modelli di IA all’avanguardia a giocare**. Hanno preso decisioni, si sono cacciati nei guai e mi hanno lasciato un bel po’ di lavoro. Vedere in quale momento una partita deragliava mi ha permesso di risalire alla causa di problemi che non si risolvevano cambiando qualche frase.
  
  - 🎲 **Da Qwen 3.5 a Qwen 3.8 della community.** Ho aggiornato il modello che gestisce le partite in locale. Sono disponibili le stesse dimensioni: 2B, 4B e 9B.
  - **Se un’avventura non parte, non resta a metà.** Il gioco continua a rispondere mentre prepara la prima scena. Se non riesce ad avviarla, non lascia una partita creata a metà.
  - **Se il caricamento fallisce, riprendi da dove eri.** Se provi ad aprire un’altra partita e qualcosa va storto, quella che avevi aperta resta lì.
  - **Puoi annullare l’attesa dell’IA** senza chiudere il gioco.
  - **La scheda mantiene la distribuzione delle abilità.** Ho anche corretto alcuni casi in cui un impianto di riserva veniva conteggiato come se lo avessi installato.
  - **Se l’accordo non va a buon fine, non ti verrà addebitato nulla.** Acquisti, riparazioni e impianti non dovrebbero più lasciarti senza soldi né quanto pattuito quando l’operazione fallisce.
  - **La narrazione non sposta magicamente il tuo personaggio.** Se il direttore di gioco manda il tuo personaggio in un luogo che non esiste, il gioco rifiuta lo spostamento.

****************************************************************************************************
10/05/2026 02:24 - Playtest largos: azioni collegate a meccaniche reali - Beta_v063
****************************************************************************************************
- What's New (IT):
  - **🧩 Azioni con conseguenze più realistiche**
    - Ho corretto casi in cui l'avventura raccontava di aver usato una abilità, un oggetto, un impianto o una risorsa, ma poi il foglio non rifletteva sempre bene ciò che era accaduto.
    - Da ora in poi dovrebbe essere più evidente quando un'azione consuma resistenza, munizioni o consumabili, quando colpisce un nemico e quando il personaggio guadagna progresso per ciò che ha appena fatto.
  - **🛒 Commercio e servizi più affidabili**
    - Comprare, installare impianti, usare consumabili e trattare con venditori dovrebbe sentirsi più coerente.
    - Se la scena dice che c'è un servizio disponibile, il gioco dovrebbe rispondere meglio con opzioni utili e meno momenti di "ok, e ora dove premo?".
  - **🌍 Fantasy e cyberpunk con identità più chiara**
    - Ho ridotto le strane mescolanze tra ambientazioni. I mondi medievali dovrebbero parlare più come mondi medievali, e i mondi cyberpunk dovrebbero basarsi di più su tecnologia, impianti, servizi urbani e equipaggiamento tipico del loro stile.
    - Questo riguarda soprattutto negozi, scene, risorse e dettagli dell'ambiente.
  - **🎲 Inizio partita più gradevole**
    - Lo schermo tra la creazione del personaggio e l'inizio della storia non dovrebbe più mostrare enormi blocchi di informazioni interne.
    - Ora ha l'aspetto di uno schermo di caricamento a tema, cambia in base all'ambientazione e può mostrare brevi consigli del manuale mentre prepara la prima scena.
    - Può anche preparare un'immagine legata al contesto senza farti aspettare di più: se arriva in tempo, appare; se no, la partita inizia comunque.
  - **🛡️ Sconfitta e incoscienza meglio gestite**
    - Ho corretto cosa succede quando si arriva a 0 PV in base alla difficoltà.
    - In facile e normale, il personaggio cade incosciente e la storia continua con un salto temporale contestuale. In difficile, se fallisce la resistenza, la partita mostra una morte contestuale e uno schermo chiaro per accettare e tornare alla selezione.
    - Questo evita che l'avventura continui come se nulla fosse quando il personaggio era già a terra. Che una sconfitta faccia male va bene; che il gioco la ignori, meno tanto.
  - **🧠 Partite con più memoria**
    - Al caricare una partita o avanzare più turni, il gioco dovrebbe continuare meglio da dove si è lasciati sullo schermo.
    - Dovrebbe anche ricordare meglio l'intenzione reale delle tue decisioni, riducendo risposte che sembrano tornare indietro o interpretare un'opzione in modo troppo generico.
  - **✂️ Narrazione più comoda da leggere**
    - Ho regolato le risposte di esplorazione per evitare che diventino di nuovo enormi muri di testo.
    - La narrazione può rimanere ricca, ma dovrebbe respirare meglio tra i paragrafi e essere più piacevole da leggere durante partite lunghe.
  - **🧼 Meno residui strani a schermo**
    - Ho pulito casi in cui potevano apparire etichette, formati strani, opzioni duplicate o testi che non dovrebbero arrivare al giocatore.
    - In generale, l'interfaccia dovrebbe mostrare più avventura e meno cuciture.
  - **🔧 Più stabilità nelle sessioni lunghe**
    - Ho rivisto sessioni prolungate giocando con creazione del personaggio, commercio, impianti, combattimento, consumabili, munizioni, caricamento della partita e continuità.
    - L'obiettivo di questo blocco è chiaro: meno interruzioni, meno incoerenze e più sensazione di ciò che fai nella storia ha peso all'interno della partita.

****************************************************************************************************
27/04/2026 18:22 - Mondi condivisi, onboarding e combattimento più coerenti - Beta_v062
****************************************************************************************************
- What's New (IT):
  - **🌍 Mondi condivisi molto più sensati**
    - Ho migliorato la continuità quando più personaggi condividono lo stesso mondo. Ora il gioco riutilizza meglio luoghi già validi e lascia meno spazio all'invenzione di "stessa zona, ma con un altro nome e un altro cappello".
    - Ho anche corretto le informazioni sulla posizione nel selettore e nella scheda, in modo che ogni personaggio mostri la sua reale localizzazione e non una prestata dal vicino.
  - **👥 PNG più coerenti e meno inclini al doppio gioco**
    - Ho rafforzato la logica in modo che un PNG già esistente riappaia come se stesso quando necessario, invece di reinventarsi con un altro nome, un'altra faccia o una nuova carta uscita dalla nebbia.
    - Inoltre, un'inimicizia provocata da un personaggio non dovrebbe più contaminare magicamente tutti gli altri. Se Kaelen si arrabbia con te, l'idea è che si arrabbi con te... non con l'intera specie umana.
  - **🎬 Ingressi di gioco ed esplorazione con meno teatro strano**
    - Ho corretto diversi casi in cui la narrazione insinuava che qualcuno fosse davanti a te, ma il sistema non lo supportava sottostantemente. Ora ci sono meno venditori fantasma, meno interlocutori evaporati e meno scene che sembrano un'opera sperimentale a basso budget.
    - Ho anche ridotto i casi in cui l'IA inseriva regali, scorte o oggetti narrativi dove non c'entravano, specialmente negli arrivi e nelle prime scene.
  - **⚔️ Combattimento e decisioni con meno inciampi**
    - Ho rafforzato la continuità tra esplorazione e combattimento in modo che l'entrata in battaglia dipenda meglio da PNG realmente presenti e non da fumo narrativo.
    - Ho anche corretto diversi blocchi in cui la scena rimaneva attiva, ma l'interfaccia cadeva in decisioni povere o generiche. Meno "Continua" perché sì, più opzioni con un intento reale.
  - **🧬 Creazione del personaggio e ambientazioni più affidabili**
    - La creazione casuale del personaggio è di nuovo più stabile e rispetta meglio il formato biografico che il gioco si aspetta.
    - Ho corretto diverse incoerenze di ambientazione e risorse in modo che cyberpunk, fantasy e i loro derivati non si mescolino come se una taverna medievale e un ospedale clandestino avessero deciso di affittare lo stesso locale.

****************************************************************************************************
23/04/2026 03:01 - Correzioni di gameplay - Beta_v061
****************************************************************************************************
- What's New (IT):
  - **📖 Esplorazione con un ritmo migliore**
    - Ho fatto in modo che i turni di esplorazione non trascendessero regole di altri momenti di gioco. Ciò riduce risposte gonfiate, ripetizioni insolite e scene che prima sembravano determinate a fare un altro giro quando ormai era tutto detto.
    - Ho anche affinato il tono in modo che la narrazione mantenga il suo spessore, senza però trasformarsi nella scrittura di un romanzo per ogni interazione.
  - **🎯 Pulsanti più coerenti con ciò che sta accadendo**
    - Ho corretto diversi casi in cui l'IA lasciava l'interfaccia con pulsanti generici.
    - Ora il gioco recupera meglio questi percorsi e li trasforma in decisioni reali, quindi dovrebbero esserci meno momenti di "bello tutto, ma dove diavolo clicco".
  - **🦾 Cyberpunk suona e funziona di nuovo come cyberpunk**
    - Ho corretto il mix di ambientazione che poteva inserire elementi medievali nella creazione di personaggi in mondi cyberpunk.
    - Ho anche sistemato l'Umanità in modo che venga ricalcolata e visualizzata correttamente, anche in mondi con nomi propri. Se un personaggio porta impianti, il gioco non dovrebbe più trattarlo come se il suo problema più grande fosse rimanere senza mana.
  - **💰 Commercio più affidabile**
    - Ho fatto in modo che un mercante narrato come tale venga nuovamente riconosciuto correttamente come venditore dal sistema, evitando blocchi assurdi all'apertura di un commercio.
    - Inoltre, vendendo oggetti al mercante generico, il prezzo torna ad essere corretto e non un'offerta di quelle che invitano a riporre la spada e andarsene in silenzio.
  - **🎬 Avvii di partita più coerenti**
    - Ho rafforzato la coerenza delle scene iniziali quando il gioco presenta qualcuno fisicamente di fronte al personaggio, per ridurre i casi in cui la narrazione suggeriva una presenza chiara ma il sistema non la supportava adeguatamente.

