****************************************************************************************************
15/12/2026 06:25 - RolemIAster: Qwen 3.5'ten topluluk Qwen 3.8'e - Beta_v064
****************************************************************************************************
- What's New (TR):
  Son güncellemeden bu yana **RolemIAster motorunu baştan aşağı yeniledim** ve **yüzlerce küçük değişiklik yaptım**. Bir sahnenin kulağa hoş gelmesi başka, oyunun az önce anlattıklarını gerçekten yapması başka. En çok uğraştığım konu da buydu.
  
  Hataları bulmak için **son teknoloji ürünü birkaç yapay zekâ modelini oturtup oyun oynattım**. Kararlar aldılar, başlarını belaya soktular ve bana fazlasıyla iş çıkardılar. Bir oyunun nerede raydan çıktığını görmek, birkaç cümleyi değiştirerek çözülemeyen hataların kökenine inmeme yardımcı oldu.
  
  - 🎲 **Qwen 3.5'ten topluluk Qwen 3.8'e.** Yerel oyunları yöneten modeli güncelledim. 2B, 4B ve 9B boyutları kullanılmaya devam ediyor.
  - **Başlamayan bir macera yarım kalmış sayılmaz.** İlk sahne hazırlanırken oyun yanıt vermeye devam ediyor. Sahne başlatılamazsa yarım yamalak bir kayıt oluşturulmuyor.
  - **Yükleme başarısız olursa kaldığın yerden devam edersin.** Başka bir oyunu açmaya çalışırken bir şeyler ters giderse açık olan oyunun olduğu gibi kalır.
  - **Oyunu kapatmadan yapay zekânın yanıtını beklemeyi iptal edebilirsin.**
  - **Karakter sayfası beceri dağılımını koruyor.** Ayrıca yedek bir implantın takılıymış gibi sayıldığı bazı durumları da düzelttim.
  - **Anlaşma sonuçlanmazsa ücret alınmaz.** Alışveriş, tamir ve implant işlemleri başarısız olduğunda artık paranı ve üzerinde anlaşılanları kaybetmemen gerekiyor.
  - **Anlatım, karakterini sihirli bir şekilde hareket ettirmez.** Oyun yöneticisi karakterini var olmayan bir yere gönderirse oyun bu hareketi reddeder.

****************************************************************************************************
10/05/2026 02:24 - Test de juego ampliado: acciones conectadas a mecánicas reales - Beta_v063
****************************************************************************************************
- What's New (TR):
  - **🧩 Acciones con consecuencias más reales**
    - He corregido casos en los que la aventura contaba que habías usado una habilidad, un objeto, un implante o un recurso, pero luego la ficha no siempre reflejaba bien lo ocurrido.
    - A partir de ahora debería notarse mejor cuándo una acción consume aguante, munición o consumibles, cuándo afecta a un enemigo y cuándo el personaje gana progreso por lo que acaba de hacer.
  - **🛒 Comercio y servicios más fiables**
    - Comprar, instalar implantes, usar consumibles y tratar con vendedores debería sentirse más consistente.
    - Si la escena dice que hay un servicio disponible, el juego debería responder mejor con opciones útiles y menos momentos de "vale, ¿y ahora dónde pulso?".
  - **🌍 Fantasía y cyberpunk con identidad más clara**
    - He reducido mezclas raras entre ambientaciones. Los mundos medievales deberían hablar más como mundos medievales, y los mundos cyberpunk deberían apoyarse más en tecnología, implantes, servicios urbanos y equipo propio de su estilo.
    - Esto afecta sobre todo a tiendas, escenas, recursos y detalles del entorno.
  - **🎲 Inicio de partida más agradable**
    - La pantalla entre crear personaje y empezar la historia ya no debería enseñar bloques enormes de información interna.
    - Ahora tiene aspecto de pantalla de carga de rol, cambia según la ambientación y puede mostrar consejos breves del manual mientras prepara la primera escena.
    - También puede preparar una imagen relacionada con el contexto sin hacerte esperar más: si llega a tiempo, aparece; si no, la partida empieza igualmente.
  - **🛡️ Derrota e inconsciencia mejor resueltas**
    - He corregido qué ocurre al llegar a 0 PV según la dificultad.
    - En fácil y normal, el personaje cae inconsciente y la historia continúa con un salto temporal contextual. En difícil, si falla la resistencia, la partida muestra una muerte contextual y una pantalla clara para aceptar y volver a selección.
    - Esto evita que la aventura siga como si nada cuando el personaje ya estaba en el suelo. Que una derrota duela está bien; que el juego la ignore, no tanto.
  - **🧠 Partidas con más memoria**
    - Al cargar una partida o avanzar varios turnos, el juego debería continuar mejor desde lo último que viste en pantalla.
    - También debería recordar mejor la intención real de tus decisiones, reduciendo respuestas que parecen volver atrás o interpretar una opción de forma demasiado genérica.
  - **✂️ Narración más cómoda de leer**
    - He ajustado las respuestas de exploración para que no vuelvan a convertirse en paredes enormes de texto.
    - La narración puede seguir siendo rica, pero debería respirar mejor entre párrafos y ser más amable de leer durante partidas largas.
  - **🧼 Menos restos raros en pantalla**
    - He limpiado casos en los que podían aparecer etiquetas, formatos extraños, opciones duplicadas o textos que no deberían llegar al jugador.
    - En general, la interfaz debería mostrar más aventura y menos costuras.
  - **🔧 Más estabilidad en sesiones largas**
    - He revisado sesiones prolongadas jugando con creación de personaje, comercio, implantes, combate, consumibles, munición, carga de partida y continuidad.
    - El objetivo de este bloque es claro: menos interrupciones, menos incoherencias y más sensación de que lo que haces en la historia tiene peso dentro de la partida.

****************************************************************************************************
27/04/2026 18:22 - Paylaşılan Dünyalar, Daha Tutarlı Başlangıçlar ve Savaş - Beta_v062
****************************************************************************************************
- What's New (TR):
  - **🌍 Oldukça Daha Mantıklı Paylaşılan Dünyalar**
    - Birden fazla karakter aynı dünyayı paylaştığında devamlılığı iyileştirdim. Oyun artık geçerli yerleri daha iyi yeniden kullanıyor ve "aynı bölge, farklı isim ve şapkayla" icat etmeye daha az yer bırakıyor.
    - Ayrıca seçicideki ve profildeki konum bilgilerini düzelttim, böylece her karakter komşusundan ödünç alınan değil, kendi gerçek konumunu gösteriyor.
  - **👥 Daha Tutarlı ve Daha Az Parçalanan NPC'ler**
    - Mevcut bir NPC'nin zamanı geldiğinde, başka bir isim, yüz veya sisin içinden çıkan yeni bir kartla yeniden icat edilmek yerine, kendisi olarak yeniden görünmesi için mantığı güçlendirdim.
    - Ayrıca, bir karakter tarafından tetiklenen bir düşmanlığın artık sihirli bir şekilde diğerlerinin hepsini kirletmemesi gerekiyor. Kaelen sana kızarsa, tüm insan türüne kızması değil, sana kızması amaçlanıyor.
  - **🎬 Daha Az Tuhaf Tiyatro İçeren Başlangıçlar ve Keşifler**
    - Birinin önünüzde olduğunu ima eden ancak sistemin bunu desteklemediği birkaç durumu düzelttim. Artık hayalet satıcılar, buharlaşan diyalog partnerleri ve bütçesiz deneysel bir oyun gibi görünen sahneler daha az.
    - Ayrıca, özellikle başlangıçlarda ve ilk sahnelerde, yapay zekanın hediyeleri, stokları veya anlatısal öğeleri yanlış yerlere yerleştirdiği durumları da azalttım.
  - **⚔️ Daha Az Tökezleyen Savaş ve Kararlar**
    - Keşif ve savaş arasındaki devamlılığı güçlendirdim, böylece dövüşe giriş, anlatısal dumandan ziyade gerçekten mevcut NPC'lere daha iyi dayanıyor.
    - Ayrıca, sahnenin canlı kaldığı ancak arayüzün kötü veya genel kararlara düştüğü birkaç takılmayı düzelttim. Nedensiz yere "Devam et" yerine, gerçek niyeti olan daha fazla seçenek.
  - **🧬 Daha Güvenilir Karakter Oluşturma ve Ortamlar**
    - Rastgele karakter oluşturma artık daha kararlı ve oyunun beklediği biyografik formata daha iyi uyuyor.
    - Siberpunk, fantezi ve bunların türevlerinin, ortaçağ bir han ile gizli bir ameliyathanenin aynı mekanı kiralamaya karar vermiş gibi karışmaması için ortam ve kaynak tutarsızlıklarını düzelttim.

****************************************************************************************************
23/04/2026 03:01 - Oynanış düzeltmeleri - Beta_v061
****************************************************************************************************
- What's New (TR):
  - **📖 Daha iyi tempolu keşif**
    - Keşif turlarının oyunun diğer bölümlerinden kuralları beraberinde getirmesini engelledim. Bu, şişirilmiş yanıtları, tuhaf tekrarları ve her şey söylendiği halde sanki bir tur daha atmaya çalışıyormuş gibi görünen sahneleri azaltıyor.
    - Ayrıca, anlatımın yine dolgun olmasını sağlarken her etkileşimde bir roman yazıyormuş gibi hissettirmemesi için tonu da ayarladım.
  - **🎯 Olan bitenle daha tutarlı düğmeler**
    - Yapay zekanın arayüzü genel düğmelerle baş başa bıraktığı birkaç durumu düzelttim.
    - Oyun artık bu yolları daha iyi geri kazanıyor ve onları gerçek kararlara dönüştürüyor, bu yüzden “her şey çok güzel ama nereye tıklayacağım” dediğiniz anlar azalacaktır.
  - **🦾 Cyberpunk tekrar cyberpunk gibi duyuluyor ve çalışıyor**
    - Cyberpunk dünyalarında karakter oluştururken orta çağ ögelerinin sızmasına neden olan ortam karışıklığını düzelttim.
    - Ayrıca, özel isimli dünyalarda bile İnsanlık değerinin düzgün bir şekilde hesaplanıp gösterilmesini sağladım. Bir karakter implant kullanıyorsa, oyun artık ona en büyük sorunu mana bitmesiymiş gibi davranmamalı.
  - **💰 Daha güvenilir ticaret**
    - Bir tüccar olarak tanımlanan karakterlerin sistem tarafından doğru bir şekilde satıcı olarak tanınmasını sağladım, böylece ticaret ekranını açarken yaşanan saçma kilitlenmeleri önledim.
    - Ayrıca, genel tüccara eşya satarken fiyatlar artık olması gerektiği gibi; kılıcı kınına sokup sessizce uzaklaşmanıza neden olacak o tuhaf teklifler artık yok.
  - **🎬 Daha tutarlı oyun başlangıçları**
    - Oyun, birini karakterin önünde fiziksel olarak sunduğunda, anlatımın net bir varlığı ima ettiği ancak sistemin bunu alttan düzgün bir şekilde desteklemediği durumları azaltmak için başlangıç sahnelerinin tutarlılığını güçlendirdim.

