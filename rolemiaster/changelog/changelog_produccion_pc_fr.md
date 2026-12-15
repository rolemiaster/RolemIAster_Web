****************************************************************************************************
15/12/2026 06:25 - RolemIAster : de Qwen 3.5 à Qwen 3.8 de la communauté - Beta_v064
****************************************************************************************************
- What's New (FR):
  Depuis la dernière mise à jour, j’ai **entièrement remanié le moteur de RolemIAster** et apporté **des centaines de petits changements**. Une scène peut être bien racontée, mais encore faut-il que le jeu fasse ce qu’il vient de décrire. C’est là que j’ai concentré mes efforts.
  
  Pour débusquer les problèmes, **j’ai fait jouer plusieurs modèles d’IA de pointe**. Ils ont pris des décisions, se sont retrouvés dans des situations délicates et m’ont donné largement de quoi travailler. En observant à quel moment une partie déraillait, j’ai pu remonter à la source de problèmes qu’on ne pouvait pas régler en changeant quelques phrases.
  
  - 🎲 **De Qwen 3.5 à Qwen 3.8 de la communauté.** J’ai mis à jour le modèle qui dirige les parties en local. Les tailles 2B, 4B et 9B sont toujours disponibles.
  - **Une aventure qui ne démarre pas ne reste pas à moitié créée.** Le jeu continue de répondre pendant qu’il prépare la première scène. S’il n’arrive pas à la lancer, il ne laisse pas une partie à moitié créée.
  - **En cas d’échec du chargement, vous retrouvez votre partie.** Si vous essayez d’ouvrir une autre partie et que quelque chose se passe mal, celle qui était ouverte reste là.
  - **Vous pouvez annuler l’attente de l’IA** sans fermer le jeu.
  - **La fiche conserve la répartition des compétences.** J’ai également corrigé des cas où un implant de rechange était comptabilisé comme si vous le portiez.
  - **Si la transaction n’aboutit pas, vous ne payez pas.** Les achats, les réparations et les implants ne devraient plus vous laisser sans argent et sans ce qui était convenu lorsque l’opération échoue.
  - **La narration ne déplace pas votre personnage par magie.** Si le maître de jeu envoie votre personnage dans un lieu inexistant, le jeu refuse ce déplacement.

****************************************************************************************************
10/05/2026 02:24 - Tests de jeu prolongés : actions liées à de vraies mécaniques - Beta_v063
****************************************************************************************************
- What's New (FR):
  - **🧩 Des actions aux conséquences plus réalistes**
    - J'ai corrigé des cas où l'aventure indiquait que vous aviez utilisé une compétence, un objet, un implant ou une ressource, mais où la fiche ne reflétait pas toujours correctement ce qui s'était passé.
    - Désormais, il devrait être plus clair quand une action consomme de la résistance, des munitions ou des consommables, quand elle affecte un ennemi et quand le personnage gagne du progrès grâce à ce qu'il vient de faire.
  - **🛒 Commerce et services plus fiables**
    - Acheter, installer des implants, utiliser des consommables et interagir avec des vendeurs devrait se sentir plus cohérent.
    - Si une scène indique qu'un service est disponible, le jeu devrait mieux répondre avec des options utiles et moins de moments de « bon, et maintenant où je clique ? ».
  - **🌍 Fantasy et cyberpunk avec une identité plus marquée**
    - J'ai réduit les mélanges rares entre les univers. Les mondes médiévaux devraient davantage évoquer l'ambiance médiévale, et les mondes cyberpunk devraient s'appuyer plus sur la technologie, les implants, les services urbains et l'équipement typique de leur style.
    - Cela concerne surtout les boutiques, les scènes, les ressources et les détails de l'environnement.
  - **🎲 Un démarrage de partie plus agréable**
    - L'écran situé entre la création du personnage et le début de l'histoire ne devrait plus afficher de blocs énormes d'informations internes.
    - Il ressemble désormais à un écran de chargement de rôle, il varie selon l'univers et peut afficher de brèves conseils du manuel pendant la préparation de la première scène.
    - Il peut également préparer une image liée au contexte sans vous faire attendre davantage : si elle est prête à temps, elle apparaît ; sinon, la partie commence quand même.
  - **🛡️ Défaite et inconscience mieux gérées**
    - J'ai corrigé ce qui se produit en arrivant à 0 PV selon la difficulté.
    - En facile et normal, le personnage s'évanouit et l'histoire continue avec un saut temporel contextuel. En difficile, si la résistance échoue, la partie affiche une mort contextuelle et un écran clair pour accepter et revenir au menu de sélection.
    - Cela évite que l'aventure se poursuive comme si de rien n'était alors que le personnage est déjà au sol. Qu'une défaite fasse mal, c'est bien ; que le jeu l'ignore, c'est moins bien.
  - **🧩 Parties avec plus de mémoire**
    - Au chargement d'une partie ou lors d'avancées de plusieurs tours, le jeu devrait mieux reprendre là où vous vous étiez arrêté à l'écran.
    - Il devrait également mieux se souvenir de l'intention réelle de vos décisions, réduisant les réponses qui semblent revenir en arrière ou interpréter une option de manière trop générique.
  - **✂️ Narration plus facile à lire**
    - J'ai ajusté les réponses d'exploration pour qu'elles ne redeviennent pas de murs de texte énormes.
    - La narration peut rester riche, mais elle devrait mieux respirer entre les paragraphes et être plus agréable à lire lors de longues parties.
  - **🧼 Moins de traces étranges à l'écran**
    - J'ai nettoyé les cas où des étiquettes, des formats bizarres, des options dupliquées ou des textes qui ne devaient pas atteindre le joueur pouvaient apparaître.
    - En général, l'interface devrait montrer plus d'aventure et moins de coutures.
  - **🔧 Plus de stabilité lors des sessions longues**
    - J'ai révisé les sessions prolongées en jouant avec la création de personnage, le commerce, les implants, le combat, les consommables, les munitions, le chargement de partie et la continuité.
    - L'objectif de ce bloc est clair : moins d'interruptions, moins d'incohérences et plus de sensation que ce que vous faites dans l'histoire a du poids au sein de la partie.

****************************************************************************************************
27/04/2026 18:22 - Mondes partagés, onboarding et combat plus cohérents - Beta_v062
****************************************************************************************************
- What's New (FR):
  - **🌍 Mondes partagés beaucoup plus sensés**
    - J'ai amélioré la continuité lorsque plusieurs personnages partagent le même monde. Le jeu réutilise désormais mieux les lieux déjà valides et laisse moins de place à l'invention de « la même zone, mais avec un autre nom et un autre chapeau ».
    - J'ai également corrigé les informations de localisation dans le sélecteur et sur la fiche, afin que chaque personnage affiche sa localisation réelle et non celle d'un voisin.
  - **👥 PNJ plus cohérents et moins sujets au dédoublement**
    - J'ai renforcé la logique afin qu'un PNJ déjà existant réapparaisse en tant que lui-même lorsque cela est approprié, au lieu de se réinventer avec un autre nom, un autre visage ou une nouvelle carte sortie du néant.
    - De plus, une inimitié provoquée par un personnage ne devrait plus contaminer tous les autres par magie. Si Kaelen est en colère contre vous, l'idée est qu'il soit en colère contre vous... pas contre l'espèce humaine entière.
  - **🎬 Entrées de partie et exploration avec moins de théâtre étrange**
    - J'ai corrigé plusieurs cas où la narration insinuait que quelqu'un était devant vous, mais que le système ne le soutenait pas en arrière-plan. Il y a désormais moins de marchands fantômes, moins d'interlocuteurs évaporés et moins de scènes qui ressemblent à une pièce expérimentale sans budget.
    - J'ai également réduit les cas où l'IA plaçait des cadeaux, des stocks ou des objets narratifs là où ils n'avaient pas leur place, en particulier lors des arrivées et des premières scènes.
  - **⚔️ Combat et décisions avec moins de faux pas**
    - J'ai renforcé la continuité entre l'exploration et le combat afin que l'entrée en combat dépende mieux des PNJ réellement présents et non d'une fumée narrative.
    - J'ai également corrigé plusieurs blocages où la scène restait active, mais où l'interface tombait sur des décisions médiocres ou génériques. Moins de « Continuer » pour le plaisir, plus d'options avec une intention réelle.
  - **🧬 Création de personnage et ambiances plus fiables**
    - La création aléatoire de personnage est de nouveau plus stable et respecte mieux le format biographique attendu par le jeu.
    - J'ai ajusté plusieurs incohérences d'ambiance et de ressources afin que le cyberpunk, la fantasy et leurs dérivés ne se mélangent pas comme si une taverne médiévale et un bloc opératoire clandestin avaient décidé de louer le même local.

****************************************************************************************************
23/04/2026 03:01 - Corrections de gameplay - Beta_v061
****************************************************************************************************
- What's New (FR):
  - **📖 Exploration au rythme amélioré**
    - J'ai empêché les tours d'exploration d'hériter de règles provenant d'autres moments du jeu. Cela réduit les réponses trop longues, les répétitions étranges et les scènes qui semblaient s'éterniser alors que tout avait déjà été dit.
    - J'ai également ajusté le ton pour que la narration conserve sa consistance, sans pour autant écrire un roman à chaque interaction.
  - **🎯 Boutons plus cohérents avec le contexte**
    - J'ai corrigé plusieurs cas où l'IA laissait l'interface se reposer sur des boutons génériques.
    - Le jeu récupère désormais mieux ces chemins pour les transformer en véritables décisions ; il devrait donc y avoir moins de moments du type « tout ça est très joli, mais sur quoi suis-je censé cliquer ? ».
  - **🦾 Le cyberpunk retrouve son âme et ses mécaniques**
    - J'ai corrigé le mélange d'ambiances qui pouvait insérer des éléments médiévaux lors de la création de personnages dans des mondes cyberpunk.
    - J'ai également corrigé l'Humanité pour qu'elle soit à nouveau calculée et affichée correctement, même dans les mondes avec un nom propre. Si un personnage possède des implants, le jeu ne devrait plus le traiter comme si son problème principal était de manquer de mana.
  - **💰 Commerce plus fiable**
    - J'ai fait en sorte qu'un marchand décrit comme tel soit à nouveau correctement reconnu comme vendeur par le système, évitant ainsi des blocages absurdes lors de l'ouverture d'une boutique.
    - De plus, lors de la vente d'objets à un marchand générique, le prix est de nouveau correct et ne ressemble plus à une offre qui donne envie de rengainer son épée et de partir en silence.
  - **🎬 Débuts de partie plus cohérents**
    - J'ai renforcé la cohérence des scènes initiales lorsque le jeu présente physiquement quelqu'un face au personnage, afin de réduire les cas où la narration suggérait une présence claire sans que le système ne l'appuie correctement en arrière-plan.

