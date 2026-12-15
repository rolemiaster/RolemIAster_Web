# 📢 Geliştiriciden Mesaj (Erken Erişim)

RolemIAster’a hoş geldiniz!

Bir sonraki büyük maceranıza dalmadan önce, birkaç şey anlatmak için bir dakikanızı çalmak istiyorum. Kısa tutacağıma söz veriyorum… gerçi bir rol yapma oyununun geliştiricisi olarak, yan görevlerin nasıl karmaşıklaşma eğiliminde olduğunu bilirsiniz. 🎲

RolemIAster hâlâ **Erken Erişim (Early Access)** aşamasında.

Bu projenin arkasında hâlâ yalnızca ben varım; klavyem, endişe verici miktarda kahvem ve zaman zaman dünyayı ele geçirmek için kendi planları varmış gibi görünen bir yapay zekâyla birlikte.

Oyun ilk sürümlerinden bu yana muazzam ölçüde gelişti. Mekaniklerinin çoğu gözden geçirildi, bazıları temellerinden yeniden inşa edildi, bazılarıysa doğrudan kötü fikirler mezarlığına gönderildi.

Yapılacak hâlâ işler var ama her güncelleme bizi her zaman yapmak istediğim ve birçoğunuzun şekillendirmeme yardımcı olduğu oyuna biraz daha yaklaştırıyor.

---

# 🚀 QWEN 3.8’E HOŞ GELDİNİZ! YENİ BEYİN, YENİ MOTOR VE SIKIŞTIRILAN BİR SÜRÜ SOMUN

## 🧠 Daha akıllı bir oyun yöneticisi

Yerel yapay zekâ üretimini **Qwen 3.8**’e yükselttim; böylece önceki Qwen 3.5 nesline kıyasla yeni bir sıçrama yaptık.

Ama modeli değiştirip her şeyin daha iyi çalışmasını beklemek fazla kolay olurdu. Ne yazık ki uyku saatlerim açısından, işler böyle yürümüyor.

Oyunun yapay zekâyla iletişim kurma biçimini, kuralları ona nasıl aktardığını, yanıtlarını nasıl yorumladığını ve anlattıklarının oyun içinde anlamlı olup olmadığını nasıl denetlediğini de gözden geçirdim.

Amacımız, oyun yöneticimizin şu konularda daha yetkin olmasını sağlamak:

- 📖 Anlatı tutarlılığını korumak ve önceki olayları hatırlamak.
- 🌍 Her dünyanın atmosferine, kendine özgü özelliklerine ve kurallarına bağlı kalmak.
- 🎭 Karakterleri canlandırmak ve daha doğal durumlar geliştirmek.
- ⚔️ Savaş mekaniklerini, yetenekleri ve büyüleri doğru uygulamak.
- 🎒 Envanterleri, ekipmanları, eşyaları ve ekonomiyi yönetmek.
- 🎲 Karakterinizin kontrolünü ele almadan kararlarınıza saygı duymak.

Özetle, canı her istediğinde kuralları baştan icat etmek yerine macerayı yönetmeye odaklansın.

## ⚙️ Yapay zekâ motorunun yenilenmesi

Yapay zekâyı doğrudan bilgisayarınızda çalıştırmayı sağlayan teknolojik altyapıyı da güncelledim.

Bu güncelleme; çıkarım motorunda, bellek yönetiminde, bağlam işlemede ve yanıt üretiminde iyileştirmeler içeriyor.

Başlıca yenilikler:

- **llama.cpp çekirdeği** ve yerel çalıştırma bileşenleri güncellendi.
- Mevcut **grafik belleği (VRAM)** daha verimli kullanılıyor.
- Yapay zekânın aldığı **talimatların işlenmesi** optimize edildi.
- **Bağlam penceresinin yönetimi** iyileştirildi. Başka bir deyişle, yapay zekânın aynı anda işleyebildiği bilgi miktarı artırıldı.
- Uyumlu yapılandırmalarda **spekülatif üretim (MTP)** desteği eklendi. Bu teknoloji, yanıtın birden çok parçasını önceden tahmin edip doğrulayarak yanıt üretimini hızlandırıyor.
- **Eksik yanıtlara karşı korumalar** iyileştirildi; motorun üretebileceği yanıtları gereksiz yere reddetmesinin de önüne geçildi.

Özellikle daha az belleğe sahip grafik kartı kullananlar için bekleme sürelerini azaltmak, temel hedeflerimden biri olmaya devam ediyor.

Çünkü dürüst olalım: Karakterinizin demirci kılıcını bitirene kadar üç gün beklemesi bir şey, sizin de aynı süre beklemeniz bambaşka bir şey. 🔨

## 📚 Oyun yöneticisi için daha az bürokrasi, sizin için daha çok macera

RolemIAster’ın en büyük zorluklarından biri, görece küçük bir yapay zekânın eksiksiz bir rol yapma oyununun karmaşıklığını yönetebilmesini sağlamak.

Ondan güzel bir hikâye yazmasını istemek yeterli değil. Dünyayı, karakterleri, aralarındaki ilişkileri, kuralları, envanteri, eylemlerinizin sonuçlarını ve daha pek çok şeyi anlaması gerekiyor.

Bu yüzden oyunun dahili talimatlarını gözden geçirmek, çelişkileri ortadan kaldırmak ve yapay zekâ ile oyunun kendi motoru arasındaki sorumluluk dağılımını iyileştirmek için epey çalıştım.

**Felsefe basit: Yaratıcılığı yapay zekâya, daha hassas biçimde hesaplayıp denetleyebileceği şeyleri ise motora bırakmak.**

Yapay zekânın mekanik konularda hata yapma fırsatlarını ne kadar azaltırsak, gerçekten ilgilendiğimiz şeye, yani iyi bir macera yaratmaya o kadar fazla odaklanabilir.

---

# 🖥️ Hangi yapay zekâ modelini kullanmalıyım?

RolemIAster, bilgisayarınızın kapasitesine uyum sağlamak için farklı boyutlarda yerel modeller sunuyor.

- **🟢 Qwen 3.8 — 2B:** En hafif seçenek. Daha düşük kaynak tüketimine ve hıza öncelik verir; karşılığında akıl yürütme ve anlama kapasitesi daha düşüktür.
- **🟡 Qwen 3.8 — 4B:** Performans ile kalite arasında denge arayanlar için orta seviye bir seçenek.
- **🔵 Qwen 3.8 — 9B:** Donanımınız destekliyorsa önerilen seçenek. Karmaşık durumları yorumlama, talimatları takip etme ve anlatıyı geliştirme kapasitesi daha yüksektir.

**En büyük model her zaman bilgisayarınız için en iyi seçenek değildir.**

Grafik kartınızın kapasitesini aşan bir model seçerseniz, işlerin bir kısmının sistemin diğer kaynaklarıyla yapılması gerekir. Bu da yanıt sürelerini önemli ölçüde artırabilir.

Akıcı çalışan küçük bir model, güçlükle çalışan büyük bir modelden çok daha keyifli bir deneyim sunabilir.

## ⚠️ Donanım hakkında önemli bilgiler

### 🏠 Yerel mod — Sorgu başına ücret yok, daha fazla gizlilik

Yapay zekâ kendi bilgisayarınızda çalışır.

Performans; başlıca grafik kartınıza, kullanılabilir VRAM miktarına, seçilen modele ve işlenmesi gereken bağlamın uzunluğuna bağlıdır.

Steam mağazasında belirtilen sistem gereksinimleri önerilen referans olmaya devam ediyor. Bununla birlikte, motorda yapılan iyileştirmeler ve daha küçük modellerin kullanıma sunulması, oyunun daha mütevazı bilgisayarlarda da oynanabilmesi için daha fazla seçenek sunmayı amaçlıyor.

RolemIAster farklı hızlandırma teknolojilerini destekler:

- **NVIDIA:** CUDA ile hızlandırma.
- **AMD ve Intel:** Uyumlu yapılandırmalarda Vulkan ile hızlandırma.

Her optimizasyon teknolojisi her grafik kartında kullanılamaz ve hepsi aynı sonuçları vermez.

Açık olan diğer programların, oyunun düzgün çalışması için gereken grafik belleğini kullanıyor olabileceğini de unutmayın.

### ☁️ Bulut modu — Harici yapay zekâ

Google Gemini, OpenAI, DeepSeek, Groq veya OpenRouter gibi harici yapay zekâ hizmetlerini kullanmayı tercih ederseniz, bunları doğrudan oyunun yapay zekâ ayarları panelinden yapılandırabilirsiniz.

**Yapay zekâ ayarlarının tüm seçenekleri artık bütün oyuncuların kullanımına açık!** Artık özel komutlar ya da başlatma parametreleri kullanmanız gerekmiyor.

Bu modda, yapay zekâ işlemleri sağlayıcının sunucularında gerçekleştirilir ve böylece yerel donanım gereksinimleri önemli ölçüde azalır.

İnternet bağlantınızın olması ve gerekli kimlik bilgilerini yapılandırmanız gerekir. Bazı sağlayıcılar, kullandığınız hizmete göre ücret veya kullanım sınırları uygulayabilir.

---

# 🤖 Bir tutam gerçekçilik

Oyun yöneticimiz ne kadar gelişmiş olursa olsun, sonuçta hâlâ bir yapay zekâ.

Üstelik yerel çalıştırmada, bir şehrin tamamını ısıtacak kadar grafik kartına sahip veri merkezlerinde değil, ev bilgisayarlarında çalışması gereken görece küçük modellerden söz ediyoruz.

Kendi devasa altyapılarına sahip Silikon Vadisi devleri bile gerçekliği özellikle inandırıcı bir halüsinasyondan ayırmakta sorun yaşıyorsa, ev bilgisayarındaki bir modelin tam teşekküllü bir rol yapma oyununu yönetmesini sağlamanın ne kadar zor olduğunu bir düşünün.

Hata yapabilir, bir durumu yanlış yorumlayabilir, bir ayrıntıyı unutabilir veya tartışmaya açık anlatı kararları alabilir.

Benim işim hem performansını iyileştirmek hem de bu hataları azaltan, mümkün olduğunda tespit eden ve maceranızı mahvetmelerini önleyen bir sistem kurmak.

**Amaç, yapay zekânın sizin için önceden belirlenmiş bir hikâye yazması değil; sizinle birlikte bir hikâye kurabilmesidir.**

RolemIAster’ı özel kılan tam da bu özgürlük. Aynı zamanda onu geliştirmeyi böylesine şeytani derecede zorlaştıran da bu.

---

# ❤️ Beklentilerin yönetimi ve memnuniyet garantisi

Buraya kadar tamamen bitmiş, hatasız bir AAA yapım bekleyerek geldiyseniz, henüz o noktada değiliz.

RolemIAster bağımsız, deneysel ve sürekli gelişen bir proje. Bazı teknolojileri öyle bir hızla ilerliyor ki dün devrim niteliğinde olan bir çözüm bugün arkeolojik bir kalıntıya dönüşebiliyor.

Oyunun hâlâ sizin için fazla ham olduğunu ya da bilgisayarınızın beklediğiniz deneyimi sunmadığını düşünüyorsanız, Steam’in koşullarına uygun şekilde iade talep etmenizi gayet anlayışla karşılarım.

Oyun biraz daha olgunlaştığında sizi geri görmekten ve elbette o zaman tamamlanmış hâliyle 40 ya da 60 dolara mal olabilecek fiyatını ödemenizden memnuniyet duyarım. 😉

Mevcut fiyat, bu projeye ilk aşamalarından itibaren güvenmeyi seçenlere teşekkür etme biçimim.

Hâlâ burada olan, hata raporları gönderen, maceralarını paylaşan, iyileştirme önerileri sunan ve sanal oyun yöneticimizin ara sıra yaşadığı varoluşsal krizlere katlanan herkese:

**TEŞEKKÜRLER.**

Bugün yararlandığınız iyileştirmelerin çoğu, birilerinizin neyin yanlış çalıştığını ya da nasıl daha iyi çalışabileceğini anlatmak için zaman ayırması sayesinde var.

**RolemIAster size göre şekilleniyor; sizden bağımsız biçimde değil.**

Şimdi de ekran kartları, dil modelleri ve diğer teknolojik büyücülükler hakkında konuşmayı bırakalım.

Keşfedilecek dünyalar, yağmalanacak zindanlar ve sonuçları tamamen öngörülemez korkunç kararlar var.

*Zarlar yanınızda olsun ve oyun yöneticiniz meyhanenin ortasında aniden bir ejderha çıkarmaya kalkışmasın!* 🐉🎲

<!-- source_hash: 81929ee5 -->