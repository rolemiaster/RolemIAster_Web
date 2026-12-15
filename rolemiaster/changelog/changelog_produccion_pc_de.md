****************************************************************************************************
15/12/2026 06:25 - RolemIAster: von Qwen 3.5 zu Qwen 3.8 aus der Community - Beta_v064
****************************************************************************************************
- What's New (DE):
  Seit dem letzten Update habe ich **die Engine von RolemIAster von Grund auf überarbeitet** und **Hunderte kleiner Änderungen** vorgenommen. Eine Szene kann sich gut anhören – aber etwas anderes ist es, wenn das Spiel auch tut, was es gerade erzählt hat. Genau dort habe ich am meisten Hand angelegt.
  
  Um die Fehler zu finden, **habe ich mehrere hochmoderne KI-Modelle spielen lassen**. Sie trafen Entscheidungen, gerieten in Schwierigkeiten und bescherten mir reichlich Arbeit. Zu sehen, an welcher Stelle ein Spieldurchlauf aus dem Ruder lief, half mir, die Ursache von Fehlern zu finden, die sich nicht durch das Ändern ein paar Sätze beheben ließen.
  
  - 🎲 **Von Qwen 3.5 zu Qwen 3.8 aus der Community.** Ich habe das Modell aktualisiert, das lokal die Spielrunden leitet. Die Größen 2B, 4B und 9B bleiben erhalten.
  - **Ein Abenteuer, das nicht startet, bleibt nicht halbfertig zurück.** Das Spiel reagiert weiter, während es die erste Szene vorbereitet. Wenn es nicht gelingt, sie zu starten, bleibt kein halb erstellter Spieldurchlauf zurück.
  - **Wenn das Laden fehlschlägt, machst du dort weiter, wo du warst.** Wenn du versuchst, einen anderen Spieldurchlauf zu laden und etwas schiefgeht, bleibt der bisher geöffnete erhalten.
  - **Du kannst die Wartezeit auf die KI abbrechen**, ohne das Spiel zu schließen.
  - **Dein Charakterbogen behält die Verteilung der Fähigkeiten bei.** Außerdem habe ich Fälle behoben, in denen ein Ersatzimplantat so gezählt wurde, als hättest du es eingesetzt.
  - **Wenn der Handel nicht zustande kommt, wird dir nichts berechnet.** Käufe, Reparaturen und Implantate sollten dich nicht länger um dein Geld und das Vereinbarte bringen, wenn die Transaktion fehlschlägt.
  - **Die Erzählung bewegt deinen Charakter nicht wie von Zauberhand.** Wenn die Spielleitung deine Figur an einen Ort schickt, den es nicht gibt, lehnt das Spiel diese Bewegung ab.

****************************************************************************************************
10/05/2026 02:24 - Lange Playtests: Aktionen, die mit echten Mechaniken verbunden sind - Beta_v063
****************************************************************************************************
- What's New (DE):
  - **🧩 Aktionen mit realistischeren Konsequenzen**
    - Ich habe Fälle behoben, in denen die Geschichte berichtete, dass du eine Fähigkeit, ein Objekt, einen Implantat oder eine Ressource verwendet hast, die Spielkarte dies jedoch nicht immer korrekt widerspiegelte.
    - Ab jetzt sollte besser ersichtlich sein, wann eine Aktion Ausdauer, Munition oder Verbrauchsmaterial verbraucht, wann sie einen Gegner beeinflusst und wann der Charakter Fortschritt durch das gerade Getane gewinnt.
  - **🛒 Zuverlässigerer Handel und Dienstleistungen**
    - Kaufen, Implantate installieren, Verbrauchsmaterial nutzen und mit Verkäufern interagieren sollte sich konsistenter anfühlen.
    - Wenn eine Szene angibt, dass ein Dienst verfügbar ist, sollte das Spiel besser mit nützlichen Optionen reagieren und weniger Momente des "Okay, wo drücke ich jetzt?" aufweisen.
  - **🌍 Fantasy und Cyberpunk mit klarerer Identität**
    - Ich habe seltsame Vermischungen zwischen Settings reduziert. Mittelalterliche Welten sollten sich mehr wie mittelalterliche Welten anfühlen, und Cyberpunk-Welten sollten sich stärker auf Technologie, Implantate, städtische Dienstleistungen und Ausrüstung stützen, die zu ihrem Stil passt.
    - Dies betrifft vor allem Geschäfte, Szenen, Ressourcen und Umgebungsdetails.
  - **🎲 Angenehmere Spielstart-Erfahrung**
    - Der Bildschirm zwischen der Charaktererstellung und dem Beginn der Geschichte sollte keine riesigen Blöcke interner Informationen mehr anzeigen.
    - Er sieht nun aus wie ein Rollenspiel-Ladebildschirm, passt sich dem Setting an und kann während der Vorbereitung der ersten Szene kurze Handbuchtipps anzeigen.
    - Er kann auch ein bildhaftes Element im Kontext vorbereiten, ohne dich länger warten zu lassen: Wenn es rechtzeitig fertig ist, erscheint es; wenn nicht, beginnt das Spiel trotzdem.
  - **🛡️ Verbesserte Behandlung von Niederlagen und Bewusstlosigkeit**
    - Ich habe korrigiert, was bei 0 Leben je nach Schwierigkeitsgrad passiert.
    - Bei einfacher und normaler Schwierigkeit wird der Charakter bewusstlos, und die Geschichte setzt mit einem kontextuellen Zeitsprung fort. Bei schwieriger Schwierigkeit zeigt das Spiel bei fehlgeschlagener Widerstandsprüfung einen kontextuellen Tod und eine klare Benutzeroberfläche zum Akzeptieren und Neustarten.
    - Dies verhindert, dass die Geschichte weitergeht, als wäre nichts passiert, obwohl der Charakter bereits am Boden lag. Dass eine Niederlage wehtut, ist gut; dass das Spiel sie ignoriert, weniger.
  - **🧩 Partien mit besserem Gedächtnis**
    - Beim Laden einer Partie oder beim Vorantasten mehrerer Runden sollte das Spiel besser von dort weitermachen, wo du zuletzt auf dem Bildschirm gesehen hast.
    - Es sollte auch die eigentliche Absicht deiner Entscheidungen besser merken und Antworten reduzieren, die sich zurückwenden oder eine Option zu allgemein interpretieren.
  - **✂️ Bequemer zu lesende Erzählung**
    - Ich habe die Erkundungsantworten angepasst, damit sie nicht wieder zu riesigen Textwänden werden.
    - Die Erzählung kann weiterhin reichhaltig sein, sollte aber zwischen Absätzen besser atmen und bei langen Partien angenehmer zu lesen sein.
  - **🧼 Weniger seltsame Reste auf dem Bildschirm**
    - Ich habe Fälle bereinigt, in denen Etiketten, seltsame Formate, doppelte Optionen oder Texte erscheinen konnten, die nicht zum Spieler gelangen sollten.
    - Insgesamt sollte die Benutzeroberfläche mehr Abenteuer und weniger Nähte zeigen.
  - **🔧 Mehr Stabilität in langen Sitzungen**
    - Ich habe lange Sitzungen überprüft, indem ich Charaktererstellung, Handel, Implantate, Kampf, Verbrauchsmaterial, Munition, Partieladen und Kontinuität gespielt habe.
    - Das Ziel dieses Blocks ist klar: weniger Unterbrechungen, weniger Inkonsistenzen und mehr das Gefühl, dass das, was du in der Geschichte tust, Gewicht innerhalb der Partie hat.

****************************************************************************************************
27/04/2026 18:22 - Geteilte Welten, kohärenteres Onboarding und Kampfsystem - Beta_v062
****************************************************************************************************
- What's New (DE):
  - **🌍 Geteilte Welten deutlich sinnvoller**
    - Ich habe die Kontinuität verbessert, wenn mehrere Charaktere dieselbe Welt teilen. Das Spiel verwendet nun bereits gültige Orte besser wieder und lässt weniger Raum für die Erfindung von „derselben Zone, aber mit anderem Namen und anderem Hut“.
    - Außerdem habe ich die Standortinformationen in der Auswahl und im Profil korrigiert, sodass jeder Charakter seinen tatsächlichen Standort anzeigt und nicht den des Nachbarn.
  - **👥 Kohärentere und weniger zwiespältige NPCs**
    - Ich habe die Logik verstärkt, damit ein bereits existierender NPC wieder als er selbst erscheint, wenn es an der Zeit ist, anstatt sich mit einem anderen Namen, einem anderen Gesicht oder einer neuen, aus dem Nebel aufgetauchten Karte neu zu erfinden.
    - Darüber hinaus sollte eine durch einen Charakter verursachte Feindschaft nicht mehr magisch alle anderen kontaminieren. Wenn Kaelen sauer auf dich ist, soll er sauer auf dich sein... nicht auf die gesamte menschliche Spezies.
  - **🎬 Weniger seltsame theatralische Startsequenzen und Erkundung**
    - Ich habe verschiedene Fälle korrigiert, in denen die Erzählung andeutete, dass jemand vor dir stand, das System dies aber nicht unterstützte. Es gibt nun weniger Geisterverkäufer, weniger verdampfte Gesprächspartner und weniger Szenen, die wie ein experimentelles Theaterstück ohne Budget wirken.
    - Ich habe auch Fälle reduziert, in denen die KI Geschenke, Vorräte oder erzählerische Gegenstände an ungünstigen Stellen platzierte, insbesondere bei Ankünften und in den ersten Szenen.
  - **⚔️ Weniger stolpernde Kämpfe und Entscheidungen**
    - Ich habe die Kontinuität zwischen Erkundung und Kampf verstärkt, damit der Kampf besser von tatsächlich vorhandenen NPCs und nicht von erzählerischem Rauch abhängt.
    - Ich habe auch verschiedene Blockaden behoben, bei denen die Szene noch lief, die Benutzeroberfläche aber in schlechte oder generische Entscheidungen verfiel. Weniger „Weiter“ um des Weiterseins willen, mehr Optionen mit echter Absicht.
  - **🧬 Zuverlässigere Charaktererstellung und Umgebungen**
    - Die zufällige Charaktererstellung ist wieder stabiler und respektiert das vom Spiel erwartete biografische Format besser.
    - Ich habe verschiedene Inkonsistenzen bei Umgebungen und Ressourcen angepasst, damit Cyberpunk, Fantasy und ihre Derivate nicht vermischt werden, als hätten eine mittelalterliche Taverne und ein illegaler Operationssaal beschlossen, denselben Ort zu mieten.

****************************************************************************************************
23/04/2026 03:01 - Gameplay-Korrekturen - Beta_v061
****************************************************************************************************
- What's New (DE):
  - **📖 Besser rhythmisierte Erkundung**
    - Ich habe verhindert, dass Erkundungsrunden Regeln aus anderen Spielmomenten übernehmen. Das reduziert aufgeblähte Antworten, seltsame Wiederholungen und Szenen, die sich früher unnötig in die Länge zogen, obwohl schon alles gesagt war.
    - Außerdem habe ich den Tonfall verfeinert, damit die Erzählung gehaltvoll bleibt, ohne bei jeder Interaktion gleich einen Roman zu schreiben.
  - **🎯 Konsistentere Schaltflächen**
    - Ich habe mehrere Fälle korrigiert, in denen die KI die Benutzeroberfläche dazu brachte, generische Schaltflächen anzuzeigen.
    - Das Spiel erkennt diese Routen jetzt besser und wandelt sie in echte Entscheidungen um, sodass es weniger Momente geben sollte, in denen man sich fragt: „Sehr schön, aber wo zum Teufel muss ich klicken?“
  - **🦾 Cyberpunk klingt und funktioniert wieder wie Cyberpunk**
    - Ich habe die Mischung der Spielwelt korrigiert, die bei der Charaktererstellung in Cyberpunk-Welten manchmal mittelalterliche Elemente einbrachte.
    - Zudem habe ich die Menschlichkeit so angepasst, dass sie wieder korrekt berechnet und angezeigt wird, auch in Welten mit Eigennamen. Wenn ein Charakter Implantate trägt, sollte das Spiel ihn nicht mehr so behandeln, als wäre sein größtes Problem, kein Mana mehr zu haben.
  - **💰 Zuverlässigerer Handel**
    - Händler, die auch als solche beschrieben werden, werden vom System wieder korrekt als Verkäufer erkannt, wodurch absurde Blockaden beim Öffnen eines Handelsmenüs vermieden werden.
    - Wenn man Gegenstände an generische Händler verkauft, ist der Preis zudem wieder korrekt und kein Angebot mehr, bei dem man am liebsten das Schwert einstecken und schweigend gehen würde.
  - **🎬 Konsistentere Spielstarts**
    - Ich habe die Kohärenz der Anfangsszenen gestärkt, wenn das Spiel eine Person physisch vor dem Charakter erscheinen lässt. Dadurch gibt es weniger Fälle, in denen die Erzählung eine klare Präsenz suggerierte, das System diese aber nicht korrekt unterstützte.

