# 📢 Wiadomość od dewelopera (Wczesny dostęp)

Witajcie w RolemIAster!

Zanim zanurzycie się w kolejną wielką przygodę, chciałbym ukraść wam minutę i opowiedzieć o kilku rzeczach. Obiecuję, że się streszczę… choć, jak wiecie, przygody poboczne mają tendencję do komplikowania się, zwłaszcza gdy jest się twórcą gry RPG. 🎲

RolemIAster nadal znajduje się we **Wczesnym dostępie (Early Access)**.

Za tym projektem wciąż stoję tylko ja, w towarzystwie klawiatury, niepokojących ilości kawy i sztucznej inteligencji, która czasem wygląda, jakby miała własne plany podboju świata.

Gra przeszła ogromną ewolucję od swoich pierwszych wersji. Wiele mechanik zostało poprawionych, inne zbudowano od podstaw, a niektóre wysłano prosto na cmentarzysko złych pomysłów.

Wciąż jest sporo do zrobienia, ale każda aktualizacja przybliża nas do gry, którą zawsze chciałem stworzyć i której kształt pomogliście mi określić.

---

# 🚀 WITAJCIE W QWEN 3.8! NOWY MÓZG, NOWY SILNIK I DOKRĘCONE ŚRUBKI

## 🧠 Inteligentniejszy mistrz gry

Zaktualizowałem lokalne generowanie za pomocą sztucznej inteligencji do **Qwen 3.8**, wykonując kolejny krok naprzód względem poprzedniej generacji Qwen 3.5.

Ale sama zmiana modelu i oczekiwanie, że wszystko będzie działać lepiej, byłaby zbyt łatwa. Niestety dla mojego snu tak to nie działa.

Poprawiłem również sposób, w jaki gra komunikuje się ze sztuczną inteligencją, przekazuje jej zasady, interpretuje jej odpowiedzi i sprawdza, czy opowiadane przez nią wydarzenia mają sens w ramach rozgrywki.

Celem jest, aby nasz mistrz gry lepiej radził sobie z takimi zadaniami, jak:

- 📖 Zachowywanie spójności fabularnej i pamiętanie wcześniejszych wydarzeń.
- 🌍 Respektowanie klimatu, specyfiki i zasad każdego świata.
- 🎭 Odgrywanie postaci i tworzenie bardziej naturalnych sytuacji.
- ⚔️ Prawidłowe stosowanie mechanik walki, umiejętności i zaklęć.
- 🎒 Zarządzanie ekwipunkiem, wyposażeniem, przedmiotami i ekonomią.
- 🎲 Respektowanie twoich decyzji bez przejmowania kontroli nad twoją postacią.

Krótko mówiąc, ma prowadzić przygodę, a nie wymyślać zasady na nowo, kiedy tylko przyjdzie mu na to ochota.

## ⚙️ Modernizacja silnika sztucznej inteligencji

Zaktualizowałem również technologiczne serce, które umożliwia uruchamianie sztucznej inteligencji bezpośrednio na waszych komputerach.

Ta aktualizacja wprowadza ulepszenia silnika wnioskowania, zarządzania pamięcią, przetwarzania kontekstu i generowania odpowiedzi.

Najważniejsze nowości:

- **Aktualizacja rdzenia llama.cpp** i jego komponentów do lokalnego uruchamiania.
- **Lepsze wykorzystanie dostępnej pamięci karty graficznej (VRAM)**.
- **Optymalizacja przetwarzania instrukcji** przekazywanych sztucznej inteligencji.
- **Ulepszenia zarządzania oknem kontekstu**, czyli ilością informacji, które AI może przetwarzać jednocześnie.
- **Generowanie spekulacyjne (MTP)** w zgodnych konfiguracjach — technologia pozwalająca przewidywać i weryfikować kilka fragmentów odpowiedzi, aby przyspieszyć jej generowanie.
- **Ulepszenia zabezpieczeń przed niekompletnymi odpowiedziami**, a także zapobieganie niepotrzebnemu odrzucaniu przez silnik odpowiedzi, które może wygenerować.

Jednym z moich głównych celów jest nadal skrócenie czasu oczekiwania, szczególnie dla osób korzystających z kart graficznych z mniejszą ilością pamięci.

Bo nie oszukujmy się: czym innym jest sytuacja, w której twoja postać musi czekać trzy dni, aż kowal skończy wykuwać jej miecz, a czym innym to, że ty też musisz tyle czekać. 🔨

## 📚 Mniej biurokracji dla mistrza gry, więcej przygody dla ciebie

Jednym z największych wyzwań RolemIAster jest sprawienie, by stosunkowo niewielka sztuczna inteligencja potrafiła zarządzać złożonością kompletnej gry RPG.

Nie wystarczy poprosić ją o napisanie ładnej historii. Musi rozumieć świat, postacie, ich relacje, zasady, ekwipunek, konsekwencje twoich działań i wiele więcej.

Dlatego poświęciłem mnóstwo pracy na przegląd wewnętrznych instrukcji gry, usunięcie sprzeczności i lepszy podział obowiązków między sztuczną inteligencję a sam silnik gry.

**Filozofia jest prosta: niech AI zajmuje się kreatywnością, a silnik tym, co może obliczyć i sprawdzić z większą precyzją.**

Im mniej okazji damy AI do pomyłek w kwestiach mechanicznych, tym więcej możliwości będzie miała, by skupić się na tym, co naprawdę nas interesuje: tworzeniu dobrej przygody.

---

# 🖥️ Którego modelu sztucznej inteligencji powinienem użyć?

RolemIAster oferuje lokalne modele w różnych rozmiarach, aby dostosować się do możliwości waszego sprzętu.

- **🟢 Qwen 3.8 — 2B:** Najlżejsza opcja. Stawia na niskie zużycie zasobów i szybkość, kosztem mniejszych możliwości rozumowania i rozumienia.
- **🟡 Qwen 3.8 — 4B:** Opcja pośrednia dla osób szukających równowagi między wydajnością a jakością.
- **🔵 Qwen 3.8 — 9B:** Polecana opcja, jeśli pozwala na to wasz sprzęt. Zapewnia większe możliwości interpretowania złożonych sytuacji, stosowania się do instrukcji i rozwijania fabuły.

**Największy model nie zawsze będzie najlepszym wyborem dla waszego sprzętu.**

Jeśli wybierzecie model przekraczający możliwości waszej karty graficznej, część pracy trzeba będzie wykonać przy użyciu innych zasobów systemu, co może znacząco wydłużyć czas odpowiedzi.

Mniejszy model działający płynnie może zapewnić znacznie przyjemniejsze wrażenia niż duży model, który ledwo zipie.

## ⚠️ Ważne informacje o sprzęcie

### 🏠 Tryb lokalny — Bez opłat za zapytania i z większą prywatnością

Sztuczna inteligencja działa na waszym komputerze.

Wydajność zależy przede wszystkim od karty graficznej, dostępnej pamięci VRAM, wybranego modelu oraz ilości kontekstu, który musi zostać przetworzony.

Wymagania podane w sklepie Steam pozostają zalecanym punktem odniesienia. Ulepszenia wprowadzone w silniku oraz dostępność mniejszych modeli mają jednak zwiększyć możliwości korzystania z gry na słabszych komputerach.

RolemIAster obsługuje różne technologie przyspieszania:

- **NVIDIA:** przyspieszanie za pomocą CUDA.
- **AMD i Intel:** przyspieszanie za pomocą Vulkan w zgodnych konfiguracjach.

Nie wszystkie technologie optymalizacji są dostępne na każdej karcie graficznej ani nie zapewniają takich samych rezultatów.

Pamiętaj też, że inne uruchomione programy mogą zużywać pamięć karty graficznej potrzebną grze do prawidłowego działania.

### ☁️ Tryb Cloud — Zewnętrzna sztuczna inteligencja

Jeśli wolisz korzystać z zewnętrznych usług sztucznej inteligencji, takich jak Google Gemini, OpenAI, DeepSeek, Groq lub OpenRouter, możesz skonfigurować je bezpośrednio w panelu ustawień AI w grze.

**Wszystkie opcje konfiguracji sztucznej inteligencji są teraz odblokowane dla wszystkich graczy!** Nie trzeba już używać specjalnych poleceń ani parametrów uruchamiania.

W tym trybie przetwarzanie przez sztuczną inteligencję odbywa się na serwerach dostawcy, co znacznie zmniejsza wymagania wobec lokalnego sprzętu.

Potrzebne będzie połączenie z Internetem oraz skonfigurowanie odpowiednich danych uwierzytelniających. Niektórzy dostawcy mogą naliczać opłaty lub nakładać limity użycia w zależności od wykupionej usługi.

---

# 🤖 Odrobina realizmu

Nawet jeśli nasz mistrz gry bardzo się poprawił, wciąż pozostaje sztuczną inteligencją.

A w przypadku lokalnego uruchamiania mówimy o stosunkowo niewielkich modelach, które muszą działać na domowym komputerze, a nie w centrum danych z tyloma kartami graficznymi, że można by nimi ogrzać całe miasto.

Skoro nawet giganci z Doliny Krzemowej, dysponujący ogromną infrastrukturą, wciąż mają problemy z odróżnieniem rzeczywistości od wyjątkowo przekonującej halucynacji, wyobraź sobie, jak trudne jest sprawienie, by domowy model prowadził kompletną kampanię RPG.

Może się pomylić, błędnie zinterpretować sytuację, zapomnieć jakiś szczegół albo podjąć wątpliwą decyzję fabularną.

Moja praca polega zarówno na poprawianiu jego wydajności, jak i tworzeniu systemu, który ograniczy te błędy, w miarę możliwości je wykryje i nie pozwoli im zrujnować waszej przygody.

**Celem nie jest to, by sztuczna inteligencja napisała za was z góry ustaloną historię, lecz by potrafiła tworzyć ją razem z wami.**

Ta swoboda jest właśnie tym, co wyróżnia RolemIAster, a jednocześnie sprawia, że rozwijanie tego projektu jest piekielnie trudne.

---

# ❤️ Oczekiwania i gwarancja satysfakcji

Jeśli dotarliście aż tutaj, spodziewając się w pełni ukończonej, pozbawionej błędów gry AAA, to jeszcze nie ten etap.

RolemIAster to niezależny, eksperymentalny projekt, który nieustannie się rozwija. Niektóre z jego technologii zmieniają się tak szybko, że rozwiązanie rewolucyjne jeszcze wczoraj dziś może już być archeologiczną skamieliną.

Jeśli uznacie, że gra jest jeszcze dla was zbyt niedopracowana albo że wasz sprzęt nie zapewnia oczekiwanych wrażeń, w pełni zrozumiem, jeśli poprosicie o zwrot zgodnie z zasadami Steam.

Będzie mi miło was powitać ponownie, gdy gra będzie bardziej dopracowana, a wtedy oczywiście zapłacicie 40 albo 60 dolarów, które może kosztować po ukończeniu. 😉

Obecna cena to mój sposób na podziękowanie osobom, które postanowiły zaufać temu projektowi na jego wczesnym etapie.

Wszystkim, którzy wciąż tu są, przesyłają raporty o błędach, dzielą się swoimi przygodami, proponują ulepszenia i znoszą sporadyczne kryzysy egzystencjalne naszego wirtualnego mistrza gry:

**DZIĘKUJĘ.**

Wiele z ulepszeń, z których korzystacie dzisiaj, powstało właśnie dlatego, że ktoś z was zadał sobie trud, by wyjaśnić mi, co działało źle lub jak można to poprawić.

**RolemIAster powstaje z myślą o was, a nie za waszymi plecami.**

A teraz dość już o kartach graficznych, modelach językowych i całej tej technologicznej magii.

Czekają na nas światy do odkrycia, lochy do splądrowania i fatalne decyzje o zupełnie nieprzewidywalnych konsekwencjach.

*Niech kostki będą po waszej stronie, a wasz mistrz gry niech nie wpadnie na pomysł, by znikąd wyczarować smoka w środku karczmy!* 🐉🎲

<!-- source_hash: 81929ee5 -->