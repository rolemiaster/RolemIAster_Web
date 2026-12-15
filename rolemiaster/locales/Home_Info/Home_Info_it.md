# 📢 Messaggio dello sviluppatore (Accesso anticipato)

Benvenuti in RolemIAster!

Prima che vi immergiate nella vostra prossima grande avventura, vorrei rubarvi un minuto per raccontarvi un paio di cose. Prometto di essere breve… anche se, da sviluppatore di un gioco di ruolo, sapete già che le missioni secondarie tendono a complicarsi. 🎲

RolemIAster è ancora in **Accesso anticipato (Early Access)**.

Dietro questo progetto ci sono ancora solo io, in compagnia della mia tastiera, di quantità preoccupanti di caffè e di un’intelligenza artificiale che a volte sembra avere i propri piani per conquistare il mondo.

Il gioco si è evoluto enormemente rispetto alle prime versioni. Molte delle sue meccaniche sono state riviste, altre ricostruite dalle fondamenta e alcune spedite direttamente nel cimitero delle idee sbagliate.

C’è ancora molto lavoro da fare, ma ogni aggiornamento ci avvicina al gioco che ho sempre voluto creare e che molti di voi mi hanno aiutato a definire.

---

# 🚀 BENVENUTI A QWEN 3.8! NUOVO CERVELLO, NUOVO MOTORE E TANTI BULLONI BEN STRETTI

## 🧠 Un master di gioco di ruolo più intelligente

Ho aggiornato la generazione di intelligenza artificiale locale a **Qwen 3.8**, compiendo un nuovo passo avanti rispetto alla generazione precedente, Qwen 3.5.

Ma cambiare modello e aspettarsi che tutto funzioni meglio sarebbe troppo facile. E, purtroppo per le mie ore di sonno, non funziona così.

Ho rivisto anche il modo in cui il gioco comunica con l’intelligenza artificiale, come le trasmette le regole, come interpreta le sue risposte e come verifica che ciò che racconta abbia senso all’interno della partita.

L’obiettivo è rendere il nostro master di gioco di ruolo più competente in aspetti come:

- 📖 Mantenere la coerenza narrativa e ricordare gli avvenimenti precedenti.
- 🌍 Rispettare l’ambientazione, le particolarità e le regole di ogni mondo.
- 🎭 Interpretare i personaggi e sviluppare situazioni più naturali.
- ⚔️ Applicare correttamente le meccaniche di combattimento, le abilità e gli incantesimi.
- 🎒 Gestire inventari, equipaggiamento, oggetti ed economia.
- 🎲 Rispettare le tue decisioni senza assumere il controllo del tuo personaggio.

In definitiva, vogliamo che si dedichi a dirigere l’avventura e non a reinventare il regolamento ogni volta che gli va.

## ⚙️ Rinnovamento del motore di intelligenza artificiale

Ho aggiornato anche il cuore tecnologico che permette di eseguire l’intelligenza artificiale direttamente sul vostro computer.

Questo aggiornamento introduce miglioramenti al motore di inferenza, alla gestione della memoria, all’elaborazione del contesto e alla generazione delle risposte.

Tra le principali novità:

- **Aggiornamento del nucleo di llama.cpp** e dei relativi componenti per l’esecuzione locale.
- **Migliore utilizzo della memoria grafica (VRAM)** disponibile.
- **Ottimizzazione dell’elaborazione delle istruzioni** ricevute dall’intelligenza artificiale.
- **Miglioramenti nella gestione della finestra di contesto**, ovvero la quantità di informazioni che l’IA può gestire contemporaneamente.
- **Generazione speculativa (MTP)** nelle configurazioni compatibili: una tecnologia che permette di anticipare e verificare diversi frammenti di una risposta per velocizzarne la generazione.
- **Miglioramenti alle protezioni contro le risposte incomplete**, evitando inoltre che il motore scarti inutilmente risposte che potrebbe effettivamente generare.

Uno dei miei obiettivi principali resta ridurre i tempi di attesa, soprattutto per chi dispone di schede grafiche con meno memoria.

Perché, diciamocelo, una cosa è che il tuo personaggio debba aspettare tre giorni che il fabbro finisca la sua spada; tutt’altra cosa è dover aspettare altrettanto anche tu. 🔨

## 📚 Meno burocrazia per il master, più avventura per te

Una delle sfide più grandi di RolemIAster è riuscire a far sì che un’intelligenza artificiale relativamente piccola possa gestire la complessità di un gioco di ruolo completo.

Non basta chiederle di scrivere una bella storia. Deve capire il mondo, i personaggi, le loro relazioni, le regole, l’inventario, le conseguenze delle tue azioni e molto altro ancora.

Per questo ho dedicato molto lavoro a rivedere le istruzioni interne del gioco, eliminare le contraddizioni e migliorare la distribuzione delle responsabilità tra l’intelligenza artificiale e il motore stesso.

**La filosofia è semplice: lasciare che l’IA si occupi della creatività e che il motore gestisca ciò che può calcolare e verificare con maggiore precisione.**

Meno occasioni daremo all’IA di commettere errori sulle questioni meccaniche, più potrà dedicarsi a ciò che ci interessa davvero: costruire una bella avventura.

---

# 🖥️ Quale modello di intelligenza artificiale dovrei usare?

RolemIAster offre modelli locali di diverse dimensioni per adattarsi alle capacità del vostro computer.

- **🟢 Qwen 3.8 — 2B:** l’alternativa più leggera. Privilegia consumi ridotti e velocità, a fronte di una minore capacità di ragionamento e comprensione.
- **🟡 Qwen 3.8 — 4B:** un’opzione intermedia per chi cerca un equilibrio tra prestazioni e qualità.
- **🔵 Qwen 3.8 — 9B:** l’opzione consigliata, se il vostro hardware lo consente. Offre una maggiore capacità di interpretare situazioni complesse, seguire istruzioni e sviluppare la narrazione.

**Il modello più grande non è sempre la scelta migliore per il vostro computer.**

Se selezionate un modello che supera le capacità della vostra scheda grafica, parte del lavoro dovrà essere svolta usando altre risorse del sistema, con un possibile aumento considerevole dei tempi di risposta.

Un modello più piccolo che gira senza intoppi può offrire un’esperienza molto più piacevole di uno grande che procede a passo di lumaca.

## ⚠️ Informazioni importanti sull’hardware

### 🏠 Modalità locale — Nessun costo per richiesta e maggiore privacy

L’intelligenza artificiale viene eseguita sul vostro computer.

Le prestazioni dipenderanno principalmente dalla scheda grafica, dalla VRAM disponibile, dal modello selezionato e dalla quantità di contesto da elaborare.

I requisiti indicati sulla pagina di Steam restano il riferimento consigliato. Tuttavia, i miglioramenti introdotti nel motore e la disponibilità di modelli più piccoli mirano ad ampliare le possibilità di godersi il gioco anche su computer più modesti.

RolemIAster supporta diverse tecnologie di accelerazione:

- **NVIDIA:** accelerazione tramite CUDA.
- **AMD e Intel:** accelerazione tramite Vulkan nelle configurazioni compatibili.

Non tutte le tecnologie di ottimizzazione sono disponibili su ogni scheda grafica, né offrono gli stessi risultati.

Tenete inoltre presente che altri programmi aperti potrebbero consumare memoria grafica necessaria al corretto funzionamento del gioco.

### ☁️ Modalità cloud — Intelligenza artificiale esterna

Se preferite usare servizi esterni di intelligenza artificiale, come Google Gemini, OpenAI, DeepSeek, Groq o OpenRouter, potete configurarli direttamente dal pannello di configurazione dell’IA nel gioco.

**Tutte le opzioni di configurazione dell’intelligenza artificiale sono ora sbloccate per tutti i giocatori!** Non è più necessario usare comandi speciali o parametri di avvio.

In questa modalità, l’elaborazione dell’intelligenza artificiale avviene sui server del provider, riducendo notevolmente i requisiti hardware locali.

Vi servirà una connessione a Internet e dovrete configurare le credenziali corrispondenti. Alcuni provider potrebbero applicare costi o limiti di utilizzo in base al servizio sottoscritto.

---

# 🤖 Una piccola dose di realtà

Per quanto il nostro master di gioco di ruolo sia migliorato, resta pur sempre un’intelligenza artificiale.

E, nel caso dell’esecuzione locale, parliamo di modelli relativamente piccoli, che devono funzionare su un normale computer di casa, non in un centro dati con abbastanza schede grafiche da riscaldare un’intera città.

Se persino i giganti della Silicon Valley, con le loro enormi infrastrutture, hanno ancora problemi a distinguere la realtà da un’allucinazione particolarmente convincente, immaginate quanto sia difficile riuscire a far dirigere un’intera campagna di gioco di ruolo a un modello domestico.

Può sbagliare, interpretare male una situazione, dimenticare qualche dettaglio o prendere decisioni narrative discutibili.

Il mio lavoro consiste sia nel migliorarne le prestazioni, sia nel costruire un sistema che riduca questi errori, li rilevi quando possibile ed eviti che rovinino la vostra avventura.

**L’obiettivo non è far scrivere all’intelligenza artificiale una storia predeterminata al posto vostro, ma permetterle di costruirne una insieme a voi.**

È proprio questa libertà a rendere speciale RolemIAster e, allo stesso tempo, a farne un progetto dannatamente complicato da sviluppare.

---

# ❤️ Aspettative e garanzia di soddisfazione

Se siete arrivati fin qui aspettandovi un blockbuster AAA completo e privo di errori, non siamo ancora a quel punto.

RolemIAster è un progetto indipendente, sperimentale e in continua evoluzione. Alcune delle sue tecnologie avanzano a una velocità tale che una soluzione rivoluzionaria fino a ieri può diventare oggi una reliquia archeologica.

Se ritenete che il gioco sia ancora troppo acerbo per voi, o che il vostro computer non offra l’esperienza che vi aspettavate, capirò perfettamente se vorrete richiedere un rimborso secondo le condizioni di Steam.

Sarò felice di riaccogliervi quando il gioco sarà più maturo e, naturalmente, che allora paghiate i 40 o 60 dollari che potrebbe costare una volta completato. 😉

Il prezzo attuale è il mio modo di ringraziare chi ha deciso di dare fiducia a questo progetto fin dalle prime fasi.

A tutti voi che siete ancora qui, a inviare segnalazioni di bug, condividere le vostre avventure, proporre miglioramenti e sopportare le occasionali crisi esistenziali del nostro master virtuale:

**GRAZIE.**

Molti dei miglioramenti di cui oggi potete godere esistono proprio perché qualcuno di voi si è preso la briga di spiegarmi cosa non funzionava o come avrebbe potuto funzionare meglio.

**RolemIAster si sta costruendo su misura per voi, non senza tenere conto di voi.**

E ora basta parlare di schede grafiche, modelli linguistici e altre stregonerie tecnologiche.

Ci sono mondi da esplorare, dungeon da saccheggiare e decisioni terribili da prendere, con conseguenze assolutamente imprevedibili.

*Che i dadi siano dalla vostra parte e che il vostro master non decida di improvvisare un drago in mezzo alla taverna!* 🐉🎲

<!-- source_hash: 81929ee5 -->