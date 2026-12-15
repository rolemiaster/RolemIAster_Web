****************************************************************************************************
15/12/2026 06:25 - RolemIAster: dari Qwen 3.5 ke Qwen 3.8 komunitas - Beta_v064
****************************************************************************************************
- What's New (ID):
  Sejak pembaruan terakhir, saya **merombak total mesin RolemIAster** dan membuat **ratusan perubahan kecil**. Adegan yang terdengar bagus itu satu hal; memastikan game melakukan apa yang baru saja diceritakannya itu hal lain. Di situlah saya paling banyak berbenah.
  
  Untuk menemukan masalahnya, **saya mengajak beberapa model AI terbaru bermain**. Mereka membuat keputusan, terjerat masalah, dan memberi saya banyak pekerjaan. Melihat di titik mana permainan mulai kacau membantu saya menemukan akar masalah yang tidak bisa dibereskan hanya dengan mengubah beberapa kalimat.
  
  - 🎲 **Dari Qwen 3.5 ke Qwen 3.8 komunitas.** Saya memperbarui model yang menjalankan permainan secara lokal. Ukuran 2B, 4B, dan 9B tetap tersedia.
  - **Petualangan yang gagal dimulai tidak akan dibiarkan setengah jalan.** Game tetap merespons saat menyiapkan adegan pertama. Jika gagal memulainya, game tidak akan membuat permainan yang belum selesai.
  - **Jika pemuatan gagal, kamu tetap berada di tempat semula.** Jika kamu mencoba membuka permainan lain dan terjadi masalah, permainan yang sedang terbuka tetap ada.
  - **Kamu bisa membatalkan penantian AI** tanpa menutup game.
  - **Lembar karakter tetap mempertahankan pembagian kemampuan.** Saya juga memperbaiki beberapa kasus ketika implan cadangan terhitung seolah-olah sedang kamu kenakan.
  - **Jika transaksi tidak selesai, kamu tidak akan dikenai biaya.** Pembelian, perbaikan, dan implan seharusnya tidak lagi membuatmu kehilangan uang tanpa mendapatkan barang atau layanan yang disepakati saat transaksi gagal.
  - **Narasi tidak bisa memindahkan karaktermu begitu saja.** Jika direktur mengirim karaktermu ke tempat yang tidak ada, game akan menolak perpindahan itu.

****************************************************************************************************
10/05/2026 02:24 - Playtests largos: acciones conectadas a mecánicas reales - Beta_v063
****************************************************************************************************
- What's New (ID):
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
27/04/2026 18:22 - Dunia bersama, onboarding, dan pertempuran yang lebih koheren - Beta_v062
****************************************************************************************************
- What's New (ID):
  - **🌍 Dunia bersama yang jauh lebih masuk akal**
    - Saya telah meningkatkan kontinuitas ketika beberapa karakter berbagi dunia yang sama. Permainan sekarang memanfaatkan lokasi yang sudah valid dengan lebih baik dan menyisakan lebih sedikit ruang untuk "zona yang sama, tetapi dengan nama dan topi yang berbeda".
    - Saya juga telah memperbaiki informasi lokasi di pemilih dan di kartu karakter, sehingga setiap karakter menampilkan lokasi sebenarnya dan bukan pinjaman dari tetangga.
  - **👥 NPC yang lebih koheren dan tidak mudah terpecah belah**
    - Saya telah memperkuat logika sehingga NPC yang sudah ada akan muncul kembali sebagai dirinya sendiri ketika waktunya tepat, alih-alih diciptakan kembali dengan nama lain, wajah lain, atau kartu baru yang muncul dari kabut.
    - Selain itu, permusuhan yang disebabkan oleh satu karakter seharusnya tidak lagi secara ajaib mencemari semua orang. Jika Kaelen marah padamu, idenya adalah dia marah padamu... bukan pada seluruh umat manusia.
  - **🎬 Entri awal dan eksplorasi dengan lebih sedikit teater aneh**
    - Saya telah memperbaiki beberapa kasus di mana narasi menyiratkan bahwa seseorang ada di depan Anda, tetapi sistem tidak mendukungnya di bawahnya. Sekarang ada lebih sedikit pedagang hantu, lebih sedikit lawan bicara yang menguap, dan lebih sedikit adegan yang tampak seperti drama eksperimental tanpa anggaran.
    - Saya juga telah mengurangi kasus di mana AI menyusupkan hadiah, stok, atau item naratif di tempat yang tidak seharusnya, terutama saat kedatangan dan adegan awal.
  - **⚔️ Pertempuran dan keputusan dengan lebih sedikit hambatan**
    - Saya telah memperkuat kontinuitas antara eksplorasi dan pertempuran sehingga masuk ke dalam pertarungan lebih baik bergantung pada NPC yang benar-benar ada dan bukan asap naratif.
    - Saya juga telah memperbaiki beberapa kemacetan di mana adegan masih aktif, tetapi antarmuka menghasilkan keputusan yang buruk atau umum. Lebih sedikit "Lanjutkan" begitu saja, lebih banyak pilihan dengan niat sebenarnya.
  - **🧬 Pembuatan karakter dan pengaturan yang lebih andal**
    - Pembuatan karakter acak sekarang lebih stabil dan menghormati format biografis yang diharapkan permainan dengan lebih baik.
    - Saya telah menyesuaikan beberapa inkonsistensi pengaturan dan sumber daya sehingga cyberpunk, fantasi, dan turunannya tidak bercampur seolah-olah sebuah kedai minum abad pertengahan dan ruang operasi ilegal telah memutuskan untuk menyewa tempat yang sama.

****************************************************************************************************
23/04/2026 03:01 - Perbaikan gameplay - Beta_v061
****************************************************************************************************
- What's New (ID):
  - **📖 Eksplorasi dengan tempo yang lebih baik**
    - Saya telah mencegah giliran eksplorasi membawa aturan dari momen permainan lainnya. Hal ini mengurangi respons yang bertele-tele, pengulangan yang aneh, dan adegan yang sebelumnya terkesan berputar-putar padahal semuanya sudah tersampaikan.
    - Saya juga telah menyesuaikan nada agar narasi tetap memiliki bobot, namun tanpa harus menulis novel di setiap interaksi.
  - **🎯 Tombol yang lebih konsisten dengan apa yang terjadi**
    - Saya telah memperbaiki beberapa kasus di mana AI membiarkan antarmuka menggunakan tombol generik.
    - Sekarang permainan dapat menangkap rute tersebut dengan lebih baik dan mengubahnya menjadi keputusan nyata, sehingga seharusnya tidak ada lagi momen “bagus sekali, tapi harus klik di mana”.
  - **🦾 Cyberpunk kembali terdengar dan berfungsi seperti cyberpunk**
    - Saya telah memperbaiki pencampuran latar yang terkadang memasukkan elemen abad pertengahan saat membuat karakter di dunia cyberpunk.
    - Saya juga telah memperbaiki Kemanusiaan (Humanity) agar kembali dihitung dan ditampilkan sebagaimana mestinya, bahkan di dunia dengan nama khusus. Jika karakter memiliki implan, permainan seharusnya tidak lagi memperlakukannya seolah masalah terbesarnya adalah kehabisan mana.
  - **💰 Perdagangan yang lebih andal**
    - Saya telah memastikan pedagang yang dinarasikan sebagai pedagang kini dikenali dengan benar sebagai penjual oleh sistem, sehingga menghindari kebuntuan konyol saat membuka toko.
    - Selain itu, saat menjual barang ke pedagang generik, harganya kembali normal dan bukan tawaran yang membuat Anda ingin menyarungkan pedang dan pergi begitu saja.
  - **🎬 Awal permainan yang lebih konsisten**
    - Saya telah memperkuat konsistensi adegan pembuka saat permainan menghadirkan seseorang secara fisik di depan karakter, untuk mengurangi kasus di mana narasi mengisyaratkan kehadiran yang jelas namun sistem tidak mendukungnya dengan baik di latar belakang.

