# 📢 Nachricht des Entwicklers (Early Access)

Willkommen bei RolemIAster!

Bevor du dich in dein nächstes großes Abenteuer stürzt, möchte ich dir kurz ein paar Dinge erzählen. Ich verspreche, mich kurz zu fassen … auch wenn du als Entwickler eines Rollenspiels ja weißt, dass Nebenquests gern ausarten. 🎲

RolemIAster befindet sich weiterhin im **Early Access (Zugriff im Voraus)**.

Hinter diesem Projekt stehe nach wie vor nur ich, begleitet von meiner Tastatur, bedenklichen Mengen Kaffee und einer künstlichen Intelligenz, die gelegentlich ihre eigenen Pläne zur Weltherrschaft zu haben scheint.

Das Spiel hat sich seit seinen ersten Versionen enorm weiterentwickelt. Viele seiner Mechaniken wurden überarbeitet, andere von Grund auf neu aufgebaut und einige direkt auf den Friedhof schlechter Ideen verfrachtet.

Es gibt noch viel zu tun, aber mit jedem Update kommen wir dem Spiel näher, das ich schon immer entwickeln wollte und dessen Gestaltung viele von euch mitgeprägt haben.

---

# 🚀 WILLKOMMEN BEI QWEN 3.8! NEUES GEHIRN, NEUER MOTOR UND VIELE NACHGEZOGENE SCHRAUBEN

## 🧠 Ein intelligenterer Spielleiter

Ich habe die lokale KI-Generierung auf **Qwen 3.8** aktualisiert und damit einen weiteren Sprung gegenüber der vorherigen Generation Qwen 3.5 gemacht.

Doch einfach das Modell auszutauschen und darauf zu hoffen, dass alles besser funktioniert, wäre viel zu einfach. Und leider funktioniert es nicht so — zum Leidwesen meines Schlafrhythmus.

Ich habe auch überarbeitet, wie das Spiel mit der künstlichen Intelligenz kommuniziert, wie es ihr die Regeln vermittelt, ihre Antworten interpretiert und überprüft, ob das Erzählte innerhalb des Spiels Sinn ergibt.

Unser Spielleiter soll dadurch bei folgenden Aufgaben kompetenter werden:

- 📖 Die erzählerische Kohärenz wahren und sich an frühere Ereignisse erinnern.
- 🌍 Das Setting, die Besonderheiten und die Regeln jeder Welt respektieren.
- 🎭 Figuren darstellen und natürlichere Situationen entwickeln.
- ⚔️ Kampfmechaniken, Fertigkeiten und Zauber korrekt anwenden.
- 🎒 Inventar, Ausrüstung, Gegenstände und Wirtschaft verwalten.
- 🎲 Deine Entscheidungen respektieren, ohne die Kontrolle über deinen Charakter an sich zu reißen.

Kurz gesagt: Er soll das Abenteuer leiten, statt jedes Mal nach Lust und Laune das Regelwerk neu zu erfinden.

## ⚙️ Erneuerung der KI-Engine

Außerdem habe ich das technologische Herzstück aktualisiert, mit dem sich die künstliche Intelligenz direkt auf eurem Computer ausführen lässt.

Dieses Update bringt Verbesserungen bei der Inferenz-Engine, der Speicherverwaltung, der Kontextverarbeitung und der Antwortgenerierung.

Zu den wichtigsten Neuerungen gehören:

- **Aktualisierung des llama.cpp-Kerns** und seiner Komponenten für die lokale Ausführung.
- **Bessere Nutzung des verfügbaren Grafikspeichers (VRAM)**.
- **Optimierte Verarbeitung der Anweisungen**, die die künstliche Intelligenz erhält.
- **Verbesserte Verwaltung des Kontextfensters** – also der Menge an Informationen, die die KI gleichzeitig verarbeiten kann.
- **Spekulative Generierung (MTP)** in kompatiblen Konfigurationen. Diese Technologie kann mehrere Antwortabschnitte vorwegnehmen und überprüfen, um die Generierung zu beschleunigen.
- **Verbesserungen bei den Schutzmechanismen gegen unvollständige Antworten**. Außerdem werden Antworten, die die Engine durchaus generieren könnte, nicht mehr unnötig verworfen.

Eines meiner wichtigsten Ziele bleibt, die Wartezeiten zu verkürzen – insbesondere für alle, deren Grafikkarten über weniger Speicher verfügen.

Denn seien wir ehrlich: Dass dein Charakter drei Tage warten muss, bis der Schmied sein Schwert fertiggestellt hat, ist eine Sache. Eine ganz andere ist es, wenn du selbst genauso lange warten musst. 🔨

## 📚 Weniger Bürokratie für den Spielleiter, mehr Abenteuer für dich

Eine der größten Herausforderungen bei RolemIAster ist es, eine vergleichsweise kleine künstliche Intelligenz dazu zu bringen, die Komplexität eines vollständigen Rollenspiels zu bewältigen.

Es reicht nicht, sie zu bitten, eine schöne Geschichte zu schreiben. Sie muss die Welt, die Figuren, ihre Beziehungen, die Regeln, das Inventar, die Folgen deiner Handlungen und vieles mehr verstehen.

Deshalb habe ich viel Arbeit darauf verwendet, die internen Anweisungen des Spiels zu überprüfen, Widersprüche zu beseitigen und die Zuständigkeiten zwischen der künstlichen Intelligenz und der Engine besser aufzuteilen.

**Die Philosophie ist einfach: Die KI kümmert sich um die Kreativität, die Engine um alles, was sie präziser berechnen und überprüfen kann.**

Je weniger Gelegenheiten wir der KI geben, sich bei mechanischen Fragen zu irren, desto mehr kann sie sich dem widmen, worauf es uns wirklich ankommt: ein gutes Abenteuer zu gestalten.

---

# 🖥️ Welches KI-Modell sollte ich verwenden?

RolemIAster bietet lokale Modelle in verschiedenen Größen, damit sie zu den Möglichkeiten eures Systems passen.

- **🟢 Qwen 3.8 — 2B:** Die leichteste Option. Sie benötigt weniger Ressourcen und ist schneller, bietet dafür aber geringere Fähigkeiten beim Schlussfolgern und Verstehen.
- **🟡 Qwen 3.8 — 4B:** Eine Mittelklasseoption für alle, die ein ausgewogenes Verhältnis zwischen Leistung und Qualität suchen.
- **🔵 Qwen 3.8 — 9B:** Die empfohlene Option, sofern eure Hardware sie unterstützt. Sie kann komplexe Situationen besser interpretieren, Anweisungen befolgen und die Erzählung weiterentwickeln.

**Das größte Modell ist nicht immer die beste Wahl für euer System.**

Wenn ihr ein Modell auswählt, das die Leistungsfähigkeit eurer Grafikkarte übersteigt, muss ein Teil der Arbeit mit anderen Systemressourcen erledigt werden. Das kann die Antwortzeiten erheblich verlängern.

Ein kleineres Modell, das flüssig läuft, kann ein deutlich angenehmeres Spielerlebnis bieten als ein großes, das sich nur mühsam voranquält.

## ⚠️ Wichtige Informationen zur Hardware

### 🏠 Lokaler Modus — Keine Kosten pro Anfrage und mehr Privatsphäre

Die künstliche Intelligenz wird auf eurem eigenen Computer ausgeführt.

Die Leistung hängt vor allem von eurer Grafikkarte, dem verfügbaren VRAM, dem ausgewählten Modell und der Menge an Kontext ab, die verarbeitet werden muss.

Die auf der Steam-Shopseite angegebenen Anforderungen gelten weiterhin als empfohlene Referenz. Die Verbesserungen an der Engine und die Verfügbarkeit kleinerer Modelle sollen jedoch dafür sorgen, dass das Spiel auch auf etwas bescheideneren Systemen genutzt werden kann.

RolemIAster unterstützt verschiedene Beschleunigungstechnologien:

- **NVIDIA:** Beschleunigung über CUDA.
- **AMD und Intel:** Beschleunigung über Vulkan in kompatiblen Konfigurationen.

Nicht alle Optimierungstechnologien sind auf allen Grafikkarten verfügbar und auch die Ergebnisse fallen unterschiedlich aus.

Beachtet außerdem, dass andere geöffnete Programme Grafikspeicher belegen können, den das Spiel für den ordnungsgemäßen Betrieb benötigt.

### ☁️ Cloud-Modus — Externe künstliche Intelligenz

Wenn ihr lieber externe KI-Dienste wie Google Gemini, OpenAI, DeepSeek, Groq oder OpenRouter verwenden möchtet, könnt ihr sie direkt über das KI-Einstellungsmenü im Spiel konfigurieren.

**Alle KI-Konfigurationsoptionen sind jetzt für alle Spieler freigeschaltet!** Es ist nicht mehr nötig, spezielle Befehle oder Startparameter zu verwenden.

In diesem Modus wird die künstliche Intelligenz auf den Servern des jeweiligen Anbieters verarbeitet. Dadurch sinken die Anforderungen an die lokale Hardware erheblich.

Ihr benötigt eine Internetverbindung und müsst die entsprechenden Zugangsdaten einrichten. Je nach gebuchtem Dienst können Anbieter Kosten oder Nutzungslimits festlegen.

---

# 🤖 Ein kleiner Schuss Realität

So sehr sich unser Spielleiter auch verbessert hat – er bleibt eine künstliche Intelligenz.

Und bei der lokalen Ausführung sprechen wir von relativ kleinen Modellen, die auf einem Heimcomputer laufen müssen, nicht in einem Rechenzentrum mit genug Grafikkarten, um eine ganze Stadt zu beheizen.

Wenn selbst die Giganten des Silicon Valley mit ihrer gewaltigen Infrastruktur noch Schwierigkeiten haben, die Realität von einer besonders überzeugenden Halluzination zu unterscheiden, könnt ihr euch vorstellen, wie schwierig es ist, ein lokales Modell eine ganze Rollenspielkampagne leiten zu lassen.

Es kann Fehler machen, eine Situation falsch verstehen, Details vergessen oder fragwürdige erzählerische Entscheidungen treffen.

Meine Aufgabe besteht sowohl darin, seine Leistung zu verbessern, als auch darin, ein System zu entwickeln, das solche Fehler reduziert, sie nach Möglichkeit erkennt und verhindert, dass sie euer Abenteuer ruinieren.

**Das Ziel ist nicht, dass die künstliche Intelligenz für euch eine vorgegebene Geschichte schreibt, sondern dass sie gemeinsam mit euch eine Geschichte erschaffen kann.**

Genau diese Freiheit macht RolemIAster so besonders und zugleich zu einem Projekt, dessen Entwicklung höllisch kompliziert ist.

---

# ❤️ Realistische Erwartungen und Zufriedenheitsgarantie

Wenn du bis hierhin gelesen hast und eine vollständig fertige AAA-Großproduktion ohne Fehler erwartest, sind wir noch nicht so weit.

RolemIAster ist ein unabhängiges, experimentelles Projekt, das ständig weiterentwickelt wird. Manche seiner Technologien entwickeln sich so schnell, dass eine gestern noch revolutionäre Lösung heute schon zum archäologischen Relikt werden kann.

Wenn du findest, dass das Spiel für dich noch zu unausgereift ist oder dein System nicht das Erlebnis bietet, das du dir erhofft hast, habe ich vollstes Verständnis dafür, wenn du gemäß den Steam-Rückerstattungsbedingungen eine Rückerstattung beantragst.

Ich freue mich, dich wieder willkommen zu heißen, wenn das Spiel ausgereifter ist – und natürlich auch darüber, wenn du dann die 40 oder 60 Dollar bezahlst, die es im fertigen Zustand kosten könnte. 😉

Der aktuelle Preis ist meine Art, mich bei allen zu bedanken, die sich schon in der Anfangsphase entschieden haben, diesem Projekt zu vertrauen.

An alle, die noch dabei sind, Fehlerberichte schicken, ihre Abenteuer teilen, Verbesserungsvorschläge machen und die gelegentlichen Sinnkrisen unseres virtuellen Spielleiters ertragen:

**DANKE.**

Viele der Verbesserungen, die ihr heute erlebt, gibt es nur, weil sich jemand von euch die Mühe gemacht hat, mir zu erklären, was nicht funktioniert oder wie es besser funktionieren könnte.

**RolemIAster wird für euch entwickelt – nicht an euch vorbei.**

Und jetzt lasst uns endlich aufhören, über Grafikkarten, Sprachmodelle und sonstige technologische Hexerei zu reden.

Es gibt Welten zu erkunden, Verliese zu plündern und schreckliche Entscheidungen mit vollkommen unvorhersehbaren Folgen zu treffen.

*Mögen die Würfel mit euch sein und möge euer Spielleiter nicht mitten in der Taverne spontan einen Drachen herbeizaubern!* 🐉🎲

<!-- source_hash: 81929ee5 -->