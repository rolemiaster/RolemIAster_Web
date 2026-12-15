# 📢 Message du développeur (Accès anticipé)

Bienvenue dans RolemIAster !

Avant que vous ne vous lanciez dans votre prochaine grande aventure, j’aimerais vous prendre une minute pour vous parler de quelques petites choses. Promis, je serai bref… même si, comme vous le savez, les quêtes secondaires ont tendance à se compliquer quand on développe un jeu de rôle. 🎲

RolemIAster est toujours en **Accès anticipé (Early Access)**.

Derrière ce projet, je suis toujours seul, accompagné de mon clavier, de quantités inquiétantes de café et d’une intelligence artificielle qui semble parfois avoir ses propres projets de domination mondiale.

Le jeu a énormément évolué depuis ses premières versions. Bon nombre de ses mécaniques ont été revues, d’autres reconstruites de fond en comble, et certaines ont tout bonnement été envoyées au cimetière des mauvaises idées.

Il reste encore du travail, mais chaque mise à jour nous rapproche du jeu que j’ai toujours voulu créer et que vous m’avez aidé à définir.

---

# 🚀 BIENVENUE DANS QWEN 3.8 ! NOUVEAU CERVEAU, NOUVEAU MOTEUR ET BEAUCOUP DE BOULONS RESSERRÉS

## 🧠 Un maître du jeu plus intelligent

J’ai mis à jour la génération d’intelligence artificielle locale vers **Qwen 3.8**, une nouvelle avancée par rapport à la génération précédente, Qwen 3.5.

Mais changer de modèle et espérer que tout fonctionne mieux serait trop facile. Et, malheureusement pour mes heures de sommeil, ça ne marche pas comme ça.

J’ai également revu la façon dont le jeu communique avec l’intelligence artificielle : comment il lui transmet les règles, interprète ses réponses et vérifie que ce qu’elle raconte a du sens dans le cadre de la partie.

L’objectif est de rendre notre maître du jeu plus compétent pour :

- 📖 Préserver la cohérence narrative et se souvenir des événements précédents.
- 🌍 Respecter le cadre, les particularités et les règles de chaque univers.
- 🎭 Interpréter les personnages et développer des situations plus naturelles.
- ⚔️ Appliquer correctement les mécaniques de combat, les compétences et les sorts.
- 🎒 Gérer les inventaires, l’équipement, les objets et l’économie.
- 🎲 Respecter vos décisions sans prendre le contrôle de votre personnage.

En bref, qu’il se consacre à diriger l’aventure au lieu de réinventer le règlement chaque fois que ça lui chante.

## ⚙️ Modernisation du moteur d’intelligence artificielle

J’ai également mis à jour le cœur technologique qui permet d’exécuter l’intelligence artificielle directement sur votre ordinateur.

Cette mise à jour apporte des améliorations au moteur d’inférence, à la gestion de la mémoire, au traitement du contexte et à la génération des réponses.

Parmi les principales nouveautés :

- **Mise à jour du cœur de llama.cpp** et de ses composants d’exécution locale.
- **Meilleure utilisation de la mémoire graphique (VRAM)** disponible.
- **Optimisation du traitement des instructions** reçues par l’intelligence artificielle.
- **Amélioration de la gestion de la fenêtre de contexte**, c’est-à-dire la quantité d’informations que l’IA peut traiter simultanément.
- **Génération spéculative (MTP)** dans les configurations compatibles : cette technologie permet d’anticiper et de vérifier plusieurs fragments d’une réponse afin d’accélérer sa génération.
- **Amélioration des protections contre les réponses incomplètes**, tout en évitant que le moteur écarte inutilement des réponses qu’il pourrait générer.

L’un de mes principaux objectifs reste de réduire les temps d’attente, surtout pour ceux d’entre vous qui possédez des cartes graphiques avec moins de mémoire.

Parce que, soyons honnêtes, c’est une chose d’attendre trois jours que le forgeron termine l’épée de votre personnage, et c’en est une autre de devoir attendre vous aussi. 🔨

## 📚 Moins de paperasse pour le maître du jeu, plus d’aventure pour vous

L’un des plus grands défis de RolemIAster consiste à permettre à une intelligence artificielle relativement petite de gérer toute la complexité d’un jeu de rôle complet.

Il ne suffit pas de lui demander d’écrire une jolie histoire. Elle doit comprendre l’univers, les personnages, leurs relations, les règles, l’inventaire, les conséquences de vos actions, et bien plus encore.

C’est pourquoi j’ai consacré beaucoup de travail à revoir les instructions internes du jeu, à éliminer les contradictions et à mieux répartir les responsabilités entre l’intelligence artificielle et le moteur lui-même.

**La philosophie est simple : laisser l’IA s’occuper de la créativité et le moteur de ce qu’il peut calculer et vérifier avec plus de précision.**

Moins nous donnons à l’IA l’occasion de se tromper sur des questions mécaniques, plus elle peut se consacrer à ce qui nous intéresse vraiment : construire une bonne aventure.

---

# 🖥️ Quel modèle d’intelligence artificielle choisir ?

RolemIAster propose plusieurs tailles de modèles locaux pour s’adapter aux capacités de votre équipement.

- **🟢 Qwen 3.8 — 2B :** L’option la plus légère. Elle privilégie une faible consommation de ressources et la rapidité, au prix d’une capacité de raisonnement et de compréhension moindre.
- **🟡 Qwen 3.8 — 4B :** Une option intermédiaire pour celles et ceux qui recherchent un équilibre entre performances et qualité.
- **🔵 Qwen 3.8 — 9B :** L’option recommandée si votre matériel le permet. Elle offre de meilleures capacités pour interpréter les situations complexes, suivre les instructions et développer la narration.

**Le modèle le plus volumineux n’est pas toujours le meilleur choix pour votre équipement.**

Si vous sélectionnez un modèle qui dépasse les capacités de votre carte graphique, une partie du travail devra être effectuée à l’aide d’autres ressources système, ce qui peut considérablement augmenter les temps de réponse.

Un modèle plus petit qui tourne sans difficulté peut offrir une expérience bien plus agréable qu’un gros modèle qui peine à avancer.

## ⚠️ Informations importantes sur le matériel

### 🏠 Mode local — Sans frais par requête et avec une meilleure confidentialité

L’intelligence artificielle s’exécute sur votre propre ordinateur.

Les performances dépendront principalement de votre carte graphique, de la mémoire VRAM disponible, du modèle sélectionné et de la quantité de contexte à traiter.

La configuration requise indiquée sur la boutique Steam reste la référence recommandée. Toutefois, les améliorations apportées au moteur et la disponibilité de modèles plus petits visent à permettre de profiter du jeu sur des équipements plus modestes.

RolemIAster propose différentes technologies d’accélération :

- **NVIDIA :** accélération via CUDA.
- **AMD et Intel :** accélération via Vulkan dans les configurations compatibles.

Toutes les technologies d’optimisation ne sont pas disponibles sur toutes les cartes graphiques, et elles n’offrent pas les mêmes résultats.

N’oubliez pas non plus que d’autres programmes ouverts peuvent utiliser de la mémoire graphique dont le jeu a besoin pour fonctionner correctement.

### ☁️ Mode Cloud — Intelligence artificielle externe

Si vous préférez utiliser des services d’intelligence artificielle externes, comme Google Gemini, OpenAI, DeepSeek, Groq ou OpenRouter, vous pouvez les configurer directement depuis le panneau de configuration de l’IA du jeu.

**Toutes les options de configuration de l’intelligence artificielle sont désormais débloquées pour tous les joueurs !** Il n’est plus nécessaire d’utiliser des commandes spéciales ni des paramètres de lancement.

Dans ce mode, le traitement de l’intelligence artificielle est effectué sur les serveurs du fournisseur, ce qui réduit considérablement les exigences matérielles locales.

Vous aurez besoin d’une connexion Internet et devrez configurer les identifiants correspondants. Certains fournisseurs peuvent appliquer des frais ou des limites d’utilisation selon le service souscrit.

---

# 🤖 Une petite dose de réalité

Même si notre maître du jeu s’est beaucoup amélioré, il reste une intelligence artificielle.

Et, dans le cas de l’exécution locale, nous parlons de modèles relativement petits, qui doivent fonctionner sur un ordinateur domestique, et non dans un centre de données équipé de suffisamment de cartes graphiques pour chauffer une ville entière.

Si même les géants de la Silicon Valley, avec leurs infrastructures colossales, ont toujours du mal à distinguer la réalité d’une hallucination particulièrement convaincante, imaginez le défi que représente le fait de faire diriger une campagne complète de jeu de rôle par un modèle domestique.

Il peut se tromper, mal interpréter une situation, oublier un détail ou prendre des décisions narratives discutables.

Mon travail consiste autant à améliorer ses performances qu’à construire un système qui limite ces erreurs, les détecte lorsque c’est possible et évite qu’elles ne gâchent votre aventure.

**L’objectif n’est pas que l’intelligence artificielle écrive pour vous une histoire prédéfinie, mais qu’elle soit capable de construire une histoire avec vous.**

Cette liberté est précisément ce qui rend RolemIAster si spécial et, en même temps, ce qui en fait un projet diaboliquement compliqué à développer.

---

# ❤️ Gérer ses attentes et garantie de satisfaction

Si vous êtes arrivé jusqu’ici en vous attendant à trouver une superproduction AAA entièrement terminée et sans erreur, nous n’en sommes pas encore là.

RolemIAster est un projet indépendant, expérimental et en constante évolution. Certaines technologies progressent si vite qu’une solution révolutionnaire hier peut devenir une relique archéologique aujourd’hui.

Si vous estimez que le jeu est encore trop immature pour vous ou que votre équipement ne vous offre pas l’expérience attendue, je comprendrai parfaitement que vous demandiez un remboursement conformément aux conditions de Steam.

Je serai ravi de vous retrouver quand le jeu sera plus abouti et, bien sûr, que vous payiez alors les 40 ou 60 dollars qu’il pourrait coûter une fois terminé. 😉

Le prix actuel est ma façon de remercier celles et ceux qui ont choisi de faire confiance à ce projet dès ses débuts.

À tous ceux qui sont encore là, à envoyer des rapports de bugs, à partager leurs aventures, à proposer des améliorations et à supporter les crises existentielles occasionnelles de notre maître du jeu virtuel :

**MERCI.**

Bon nombre des améliorations dont vous profitez aujourd’hui existent justement parce que certains d’entre vous ont pris le temps de m’expliquer ce qui ne fonctionnait pas ou comment cela pourrait mieux fonctionner.

**RolemIAster est conçu sur mesure pour vous, et non sans tenir compte de vous.**

Et maintenant, arrêtons de parler de cartes graphiques, de modèles de langage et autres sorcelleries technologiques.

Des mondes attendent d’être explorés, des donjons d’être pillés et des décisions terribles d’être prises, avec des conséquences absolument imprévisibles.

*Que les dés soient avec vous, et que votre maître du jeu ne décide pas d’improviser un dragon en plein milieu de la taverne !* 🐉🎲

<!-- source_hash: 81929ee5 -->