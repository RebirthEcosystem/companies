# Rebirth AI Drive

**Dosyanızı içeriğinden bulun. Değiştirmeden önce nerelerde kullanıldığını görün.**

Rebirth AI Drive, kişisel dosyalarınızı ve ekibinizin belgelerini yönettiğiniz Rebirth dosya uygulamasıdır. Bir ürün fotoğrafını yenilerken hangi mağazaların değişeceğini, geçen ay müşteriye hangi sürümün gittiğini ve o fotoğraftan hangi baskı dosyalarının üretildiğini görürsünüz. **Dosya Kâhyası** belgeleri okur, aralarındaki farkları gösterir ve düzenleme işlerini sizin belirlediğiniz sınırlar içinde yürütür.

21 Aralık 2026 · [Rebirth Business](../README.md) · Katman 4a · Temel uygulamalar

[Düzen](#düzen) · [Bağ](#bağ) · [Güven](#güven) · [Yardım](#yardım)

## Düzen

### Klasörlerinizi çalışma biçiminize göre düzenleyin

Kurumsal kurulum olmadan [Rebirth Hesabınızla](hesap.md) kişisel alanınızda başlayabilirsiniz. Kişisel alan bulut kotasıyla sınırlıdır. Kişisel kitaplığınız Rebirth ortamındaki ekip kitaplıklarından ayrı tutulur. Ekibinizle çalışırken proje, departman veya arşiv için ayrı kitaplıklar kurarsınız. Dosyanın bir iş kaydına bağlı olması gerekmez.

<img src="gorseller/drive-gezgin.svg" width="760" alt="M2 sandalye klasöründe iki ürün fotoğrafı ve ölçü belgesi bulunuyor. Yeşil modelin fotoğrafı üç yerde kullanılıyor.">

Pazarlama ekibi koleksiyonun klasörünü sürükleyip şirket kitaplığına bırakır. Galeride renkleri karşılaştırır, büyük simgelerle kapak görselini seçer, ayrıntılı listede dosyaları sıralar. Çoklu seçimle klasörleri taşır. Adı veya konumu değişen fotoğraf, ürün kartında görünmeye devam eder.

Son kullanılanlara, favorilere ve sizinle paylaşılanlara doğrudan ulaşırsınız. Başka bir kitaplığa eklediğiniz kısayol aynı dosyayı açar. Kısayolu görebilmek hedefi okuma hakkı vermez.

### Gelenler ve akıllı dosyalama

Henüz bir kayda bağlamadığınız yüklemeleri **Gelenler** içinde toplarsınız. Dosya Kâhyası izinli içeriği ve dosya adlarını inceleyerek belge türü, yeni ad, hedef klasör ve ilgili kayıt önerir. Örneğin bir taramadaki şirket adı, fatura tarihi ve belge numarasından anlaşılır bir dosya adı üretir. Özgün ad ve kaynak geçmişte korunur.

<img src="gorseller/drive-kahya.svg" width="800" alt="38 dosyadan 24’ü için eşleme önerisi var. 8 benzer dosya ve ayrıca incelenecek 6 kayıt ayrılmış.">

[Toplu karar ekranında](../platform/karar-ve-onay.md) önerilen konumu, dayanağı ve erişim değişikliğini inceleyip seçtiklerinizi uygularsınız. Kâhya yalnızca onaylanmış eşlemelerden öğrenir. Önceki onayınız sonraki faturayı bağlama yetkisi vermez. Açıkça yetkilendirdiğiniz kesin bir kural belirli bir kaynaktan gelen dosyaları otomatik yerleştirebilir.

### Aynı dosya mı, yeni sürüm mü?

<img src="gorseller/drive-benzer.svg" width="800" alt="Birebir aynı teklif, teslim tarihi değişen sürüm ve imzalı nüsha farklı işlemler gerektiriyor.">

Benzer belgeleri yan yana açın. İmzalı nüshayı ayrı koruyun, revizyonu geçmişe bağlayın veya iki kopyayı kendi kullanımlarıyla bırakın. Kâhya tahmini alan kazancını gösterir. Benzerlik tek başına silme ya da birleştirme başlatmaz.

Mükerrer incelemesi seçili şirketin izinli alanlarıyla sınırlıdır. Başka bir şirket veya müşteride aynı dosyanın varlığı sonuçlara, sayılara ya da tasarruf önerisine yansımaz. İçerikleri aynı olan kayıtların sahipliği ve saklama kuralları ayrı kalır.

### Toplu görsel eşleme provası

Ürün kodu, aile, renk veya stok koduyla eşleşen fotoğrafları yayımlamadan önce prova edin. M2 ailesinde yeşil rengin fotoğrafı 45 cm modele geçer. Kendi fotoğrafı bulunan 50 cm model onu korur. Kum rengi etkilenmez.

<img src="gorseller/drive-esleme.svg" width="800" alt="M2 yeşil görselinin üç varyant üzerindeki etkisi. Belirsiz dosya seçim bekliyor.">

Görselin hangi varyantlara aktarılacağını [ERP’deki ürün kuralları](erp.md) belirler. Birden fazla ürüne uyan dosya otomatik atanmaz. Eşleşmeyen görseller için inceleme görevi [İşlerim](../platform/islerim.md) üzerinden açılır. Kırpma veya döndürme sonucunu yeni sürüm ya da bağımsız kopya olarak saklayabilirsiniz. Kaynak korunur, kopyanın erişimi ayrıca kontrol edilir.

## Bağ

### ERP’de Gözat dediğinizde

[ERP](erp.md) ürün kartında **Gözat** düğmesi AI Drive’ı seçim için açar. M2 sandalye klasöründen yeşil modeli önizleyip **Bu görseli kullan** seçeneğine basarsınız.

<img src="gorseller/drive-secici.svg" width="760" alt="Dosya seçildiğinde ERP alanına D-1048 kimliği, küçük önizleme ve dosya adı dönüyor.">

**Dosya yerinde kalır.** ERP alanına dosya kimliği (`id`), küçük önizleme (`thumbnail`) ve dosya adı gelir. ERP dosyaya bu referansla ulaşır. Her açılışta ilgili şirket ve erişim yetkisi doğrulanır.

[AI Mail’den](ai-mail.md#gelen-e-postadan-iş-kaydına) bir sözleşme ekini kaydederken şirketi, klasörü ve bağlanacak kaydı önizlersiniz. Onayladığınız ek Drive’a kaydedilir. Dosyayı paylaşmak kaynak yazışmayı paylaşmaz.

### Yeni fotoğraf nerelerde görünecek?

**Kullanım defterinde** bir fotoğrafı seçtiğinizde hangi uygulamanın, hangi kayıtta, hangi amaçla ve hangi sürümü kullandığını görürsünüz. **Etki önizlemesi** yeni sürümü yayımlamadan önce değişecek ve korunacak kullanımları ayırır.

<img src="gorseller/drive-surum.svg" width="760" alt="Ürün kartı ve CMS taslağı sürüm 4’ü izler. Canlı site ve gönderilmiş T-826 teklifi sürüm 3’ü korur.">

Bağlama biçimini genellikle işin kuralı belirler. Her dosya seçiminde yeniden karar vermeniz gerekmez.

| Bağlama biçimi | Örnek | Sürüm değiştiğinde |
|---|---|---|
| Güncel sürümü izle | Ürün kartı ve [CMS](cms.md#yayin) sayfa taslağı | Yayımlanan dördüncü sürümü gösterir. |
| Belirli sürüme sabitle | Canlı CMS sayfası ve gönderilen T-826 | Canlı sayfa yeni yayına kadar üçüncü sürümü gösterir. Gönderilen teklif aynı sürümü korur. |
| Kesinleşince sabitle | Muhasebe fişinin dayanağı | Taslak günceli izler. Kesinleştiği anda kullanılan sürüm korunur. |

[Rebirth CMS’te yayına aldığınız sayfa](cms.md#yayin) o yayında kullanılan görsel sürümüne bağlı kalır. Yeni dosyayı önce taslakta incelersiniz. CMS’in ortak Drive Hizmeti’ni kullanması için ayrıca AI Drive edinmeniz gerekmez.

<img src="gorseller/drive-sabitle.svg" width="800" alt="Taslak fiş ikinci sürümden üçüncüye geçer. Kesinleşince üçüncü sürüme sabitlenir ve sonraki yüklemeden etkilenmez.">

Dayanağın sabitlenmesiyle fişin kesinleşmesi birlikte gerçekleşir. İlgili sürüm korunamıyorsa fiş taslakta kalır. Bir uygulama dolaylı etkileri bildiremiyorsa **Kapsam eksik** uyarısı görürsünüz. Yetki dışındaki kayıtların adı ve sayısı gizlenir. Boş liste, dosyanın her yerde kullanım dışı olduğu anlamına gelmez.

### Dosya Soy Ağacı

Fotoğraftaki rengin yanlış olduğunu fark ettiniz. **“Bu fotoğraftan üretilen ve hâlâ kullanılan görselleri bul.”** Özgün sürümden web için kırpılmış görsele, baskı dosyasına ve bunların kullanıldığı yayınlara geçersiniz.

<img src="gorseller/drive-soy.svg" width="800" alt="Özgün fotoğraftan web ve baskı görselleri türetilmiş. Gönderilen teklif özgün sürüme bağlı.">

Her türevde kaynak sürümü ve uygulanan işlemi görürsünüz. Kâhyanın benzerlikten çıkardığı olası bağlar ayrıca işaretlenir. Yeni bir görsel yayımlamak gönderilmiş teklifi değiştirmez. Düzeltme gerekiyorsa yeni belge düzenlersiniz.

### Zaman Çizgisi

**“15 Kasım’da RIV7 şantiyesinde hangi mimari proje kullanılıyordu?”** Tarihi seçin. O günün klasörünü, geçerli sürümleri, daha sonra eklenen dosyaları ve sonlandırılan bağlantıları inceleyin. İkinci bir tarihle karşılaştırmak için arşivi geri yüklemeniz gerekmez.

<img src="gorseller/drive-zaman.svg" width="800" alt="RIV7 proje klasöründe 15 Kasım ve 20 Aralık tarihlerindeki belge sayıları ve mimari proje sürümleri karşılaştırılıyor.">

Zaman Çizgisi saklanan kayıtları bugünkü erişim yetkilerinizle gösterir. İmha edilen sürümün içeriği açılmaz. Daha önce var olduğu bilgisi de ancak izinli bir geçmiş kaydı duruyorsa görünür.

### Eksik dayanaklar

<img src="gorseller/drive-dayanak.svg" width="800" alt="Hazır dayanak, denetim bekleyen dosya, yalnızca açıklaması olan fiş ve eksik dosya ayrı gösteriliyor.">

Muhasebe hangi fişte hangi belgenin gerektiğini belirler. Drive beklenen dosyayı, sürümü ve inceleme durumunu gösterir. Satırdan ilgili kaydı açıp eksik belgeyi tamamlarsınız. Bir dekontu finans kaydına eklemek ödemenin gerçekleştiğini doğrulamaz.

## Güven

### Kişisel dosya ne zaman şirketin olur?

Teklif hazırlarken kendi çektiğiniz bir fotoğrafı kullanmak istiyorsunuz. Önce hedef şirketi, erişebilecek ekipleri, kişisel alanınızda ne kalacağını ve ayrıldığınızda dosyayı kimin yöneteceğini görürsünüz.

<img src="gorseller/drive-devir.svg" width="800" alt="Şirkete devir, kurumsal kopya oluşturma ve yalnızca taslak için geçici referans seçenekleri.">

**Şirkete devret** sahipliği değiştirir ve yükleyen bilgisini korur. **Kurumsal kopya oluştur** kişisel aslı sizde bırakır. **Geçici referans** yalnızca izinli taslak çalışmasında kullanılabilir. Kesinleşecek kaydın dayanağı için devir veya kurumsal kopya gerekir. Böylece çalışan ayrılsa da şirket kullandığı sürümü açabilir.

### Montaj çizimini değiştirirsem eski ders de değişir mi?

[LMS](lms.md#surum) yayın sırasında derste kullanılan çizim, video ve belge sürümünü sabitler. Sabitlenemeyen kaynakla ders yayımlanmaz. Kullanımdaki dosya silinemez. Yeni bir çizim yüklediğinizde yayımlanan ders eski sürümü göstermeyi sürdürür. İçerik sahibi değişikliğin hangi dersleri etkilediğini inceleyebilir.

### Kim hangi sürümü görebilir?

Klasörü bir ekiple, dosyayı seçtiğiniz kişilerle paylaşabilirsiniz. Taşımadan önce üst klasörden gelen izinleri, erişim kazanacak ve kaybedecek kişileri görürsünüz. Kopyalama ve düzenleme sırasında da hassas içerik koruması sürer. Yeni erişim açık yetki ve onay gerektirir.

- Kitaplık yöneticiliği kısıtlı İK belgelerini açmaz. [HR’daki özlük bölmeleri](hr.md#ozluk) için ayrı okuma yetkisi gerekir. Yetkisi olmayan kişi bölmenin adını, belge sayısını ve önizlemeleri göremez. Saklama süresi sonunda imha için insan onayı gerekir. Yasal bekletme varsa belge korunur. Yükleme, okuma, izin yönetimi ve imha ayrı yetkilerdir. Kurumsal alanda yükleyenin haklarını kitaplık politikası belirler. Sahipsiz bir dosya için yetkili kurtarma süreci gerekir.
- Kayıt üzerinden erişime izin verilmişse faturadan yalnızca o faturada kullanılan sürümü açarsınız. Diğer sürümler ve komşu dosyalar kapalı kalır. Hassas belgeler ayrıca doğrudan erişim izni ister.
- Arama, küçük önizleme, yapay zekâ özeti ve kullanım defteri aynı sınırları korur. Erişim kaybedildiğinde ilgili özetler gizlenir veya izinli bilgilerle yeniden hazırlanır.

### Dosyanın nerede tutulacağını siz seçin

**Rebirth AI Drive** ekosistemin dosya uygulamasıdır. **[Rebirth Drive Hizmeti](../platform/drive-hizmeti.md)** Katman 2’de dosya kimliğini, sürümleri, izinleri, işlemleri ve kullanım bağlarını yönetir. Diğer uygulamalar temel dosya seçimini AI Drive’ı ayrıca satın almadan kullanabilir.

<img src="gorseller/drive-depolama.svg" width="760" alt="AI Drive, ERP, CMS ve Destek Masası aynı Rebirth Drive Hizmetini kullanır. İçeriğin saklanacağı yer seçilebilir.">

| Yerleşim | Nerede çalışır? |
|---|---|
| Bulut | Kişisel dosyalarınızı bulutta saklayabilirsiniz. Kurumsal bulut yerleşiminde şirketinize ayrılmış özel sunucu seçebilirsiniz. |
| Hibrit | İçerik kendi sunucunuzda kalır ve doğrudan oradan indirilir. Arayüz bulutta çalışır. Dosya adları, klasörler ve etiketler gibi buluta gidecek bilgileri görerek bu seçimi onaylarsınız. |
| Yerel | Dosya içeriği, bilgileri ve yönetim arayüzü kendi düğümünüzde kalır. |

**Harici bulut depolama hesabınız** seçilebilir bir depolama hedefidir. [Store](store.md) üzerinden edindiğiniz bağlantıyı [Bağlantılarım](baglantilarim.md) içinde yetkilendirirsiniz. İçerik o hesapta tutulur. Rebirth içindeki seçim, sürüm ve erişim işlemlerini yine Drive yönetir. [Kısıtlı ve kapalı ağlarda](../platform/sistem-sagligi.md#bağlantı-profilleri) Drive yerel çalışır. Hibrit kullanım ve dış depolama bağlantısı açılmaz.

<img src="gorseller/drive-koruma.svg" width="800" alt="Seçilen dış hesapta üçüncü sürümün korunacağı doğrulanamadığından F-119 taslakta kalıyor.">

Her hedef için sürüm korumasını, saklama politikasını, dış paylaşım sınırlarını, kurtarma ve kalıcı imha imkânlarını kontrol edersiniz. Sağlayıcının kendi paylaşım yolları ayrıca gösterilir. Gerekli koruma doğrulanamazsa dayanak için uygun bir hedef seçmeden kaydı kesinleştiremezsiniz.

### Paylaşmadan önce alıcının göreceği dosyayı inceleyin

Bir müşteriye teklif gönderiyorsunuz. Dosya Kâhyası çalışma kitabında gizli bir maliyet sayfası ve şirket içi yorumlar buldu. Müşteriye gidecek iki sayfayı seçip [Çıktı Merkezi](cikti.md) ile ayrı bir PDF hazırlayabilirsiniz.

<img src="gorseller/drive-paylas.svg" width="800" alt="Maliyet sayfası ve iç yorumlar kaynağında kalıyor. Yalnızca iki teklif sayfası dış paylaşım için hazırlanıyor.">

Hassas alanları maskeleyebilir, incelenemeyen kısımları kontrol edebilir veya paylaşımı durdurabilirsiniz. Özgün dosya korunur. Hazırlanan kopyayı ve alıcıyı ayrıca doğrularsınız. [AI Mail](ai-mail.md) eklerinde de aynı önizlemeyi açabilirsiniz.

**Kişisel dosyanızı** kiminle paylaşacağınıza siz karar verirsiniz. **Kurumsal dosyada** şirket politikası dış paylaşımı sınırlar. Paylaşıma izin veriliyorsa ve ek onay gerekiyorsa bağlantı ancak yetkili kişi onayladığında açılır. Dosya Kâhyası alıcı seçtiğinde veya dışarıya gidecek bir ileti hazırladığında gönderim için insan onayı gerekir.

Bağlantıya süre sınırı koyabilir ve erişimi geri çekebilirsiniz. Daha önce indirilmiş kopyalar alıcıda kalır.

### Bağlantıyı kaldırmak, arşivlemek ve imha etmek

Bir kayıttan bağlantıyı kaldırdığınızda diğer kullanımlar sürer. Arşivleme dosyayı günlük çalışma alanından ayırır. Etkin kullanımı bulunan dosya çöpe taşınamaz. Çöpe taşınan dosyanın Rebirth üzerinden verilen dış paylaşım bağlantıları kapanır. Geri yükleme eski paylaşımları yeniden açmaz.

Kalıcı imha ayrı yetki ister. Saklama süresi, hukuki koruma ve tarihsel kullanımlar denetlenir. Klasör silmek veya bağlantıyı kaldırmak bu korumayı aşmaz. Sağlayıcı sonucu doğrulayamıyorsa imha tamamlanmış görünmez.

### Olağandışı hareket ve kurtarma

<img src="gorseller/drive-kurtarma.svg" width="800" alt="Sekiz dakikada 1.247 değişiklik için inceleme ve geri yükleme provası.">

**Rebirth Drive Hizmeti** toplu silmeleri ve beklenmedik sürüm değişikliklerini tespit eder. [Bildirim Merkezi](bildirim.md) inceleme yetkisi olan ekibe haber verir. [Sistem Sağlığı](../platform/sistem-sagligi.md) düğümde yalnızca olayın zaman aralığını ve değişiklik sayısını gösterir.

Dosya adlarını ve ilgili kişileri yalnızca Drive’da inceleme yetkisi olanlar görebilir. Dosyanın içeriğini açmak için ayrıca okuma izni gerekir. Kurtarma öncesinde etkilenen sürümleri ve geri dönüşün sonuçlarını incelersiniz. Kurtarma provası içeriği değiştirmez. Tek bir belgenin eski sürümünü Drive’dan açarsınız. Düğümün tamamını kurtarmak için doğrulanmış sistem yedeğini kullanırsınız.

İzleme politikası çalışanlara açıktır. Drive dosya olaylarını izler, çalışanlar için sürekli davranış profili oluşturmaz.

## Yardım

### Dosya adını unuttuğunuzda

“Salon camının yüksekliği hangi çizimdeydi?” diye sorun. Kâhya izinli belgelerdeki yazıları, taramalardan okunan metni (OCR), görselleri ve kayıt ilişkilerini birlikte arar. Sonuçtan doğrudan ilgili sayfaya, paragrafa veya çizimin işaretli bölümüne gidersiniz.

<img src="gorseller/drive-ara.svg" width="800" alt="RIV7 cephe çiziminin dördüncü sayfasındaki salon doğramasına ait ölçü işaretleniyor.">

Bir fotoğrafı örnek vererek benzerlerini arayabilir veya “Havuzun tamamlandığı ama doğramaların henüz takılmadığı fotoğrafları göster” diyebilirsiniz. Kâhya’yı kapattığınızda gezgin, dosya seçimi ve sürüm işlemleri çalışmayı sürdürür.

### Belge karşılaştırma

İki sözleşmeyi, teklif tablosunu ya da desteklenen çizim sürümlerini seçin. Tutar, süre, hücre, formül ve görsel değişimlerden özgün kaynağa dönün.

<img src="gorseller/drive-fark.svg" width="800" alt="120 sayfanın 17’si okunamadı. Önceki sözleşmedeki gecikme cezası okunan kısımda bulunamadı.">

“Gecikme cezası okunan sayfalarda bulunamadı” uyarısını gördüğünüzde kalan 17 sayfayı inceleyebilirsiniz. [Rebirth AI](../platform/rebirth-ai.md#bulgular-ve-kapsam) bilgiye ulaşılamamasıyla bir maddenin kaldırıldığının doğrulanmasını ayırır. Hassas içerik yalnızca şirket politikasının izin verdiği cihazlarda ve modellerle işlenir. Uygun model yoksa inceleme bekler. Dosya kendiliğinden dışarı gönderilmez.

### Güncellik radarı

<img src="gorseller/drive-guncel.svg" width="800" alt="Eski fiyat listesi etkin web sayfasında ve gönderim taslağında incelemeye alınıyor. Arşivdeki teklif korunuyor.">

Yeni fiyat listesi yayımlandığında önce eski listeyle hazırlanan etkin sayfaları ve bekleyen gönderimleri görürsünüz. Daha önce müşteriye gönderilmiş teklif o günün fiyatlarını korur. Süresi yaklaşan sertifikaları, yenileme tarihlerini ve eski çizim kullanan açık işleri de izleyebilirsiniz.

### Dosya Talep Odası

RIV7 elektrik projesi için çizimi, sözleşmeyi, malzeme listesini ve test raporunu **akıllı koleksiyonda** toplayın. Belgeler yerinde kalır. Bir dosya birkaç koleksiyonda görünebilir. Eksik belgeler için sorumlu kişiyi, beklenen belgeyi ve tarihi seçin.

<img src="gorseller/drive-talep.svg" width="800" alt="Mimar ve makine mühendisi teslimlerini yaptı. Elektrik mühendisinden iki, yükleniciden dört belge bekleniyor.">

Her katılımcı kendisine özel süreli bağlantıyla yalnızca istenen dosyaları yükler. Diğer katılımcıların belgeleri ve şirket klasörleri kapalıdır. Hesapla giriş gereksinimini paylaşım politikası belirler.

Yüklemeler önce zararlı içerik taramasından geçer. Tarama tamamlanmadan dosya kullanıma açılmaz. Dosya Kâhyası proje adını, belge türünü, okunabilirliği, beklenen sayfaları ve önceki teslimlerle olası tekrarları inceler. **Teslim alınması kabul edildiği anlamına gelmez.** Son kararı yetkili kişi verir. [İşlerim](../platform/islerim.md) incelemeyi gösterir, [Bildirim Merkezi](bildirim.md) ilgili kişiye haber verir ve [İletişim Merkezi](iletisim.md) onaylanan daveti iletir. [AI Contacts](ai-contacts.md) kullanıyorsanız daveti göndermeden önce proje için doğru muhatabı seçebilirsiniz.

### İş devredin, sonucunu doğrulayın

<img src="gorseller/drive-gorev.svg" width="800" alt="240 fotoğraftan 212’si için klasör önerisi, 28’i için inceleme var. Hiçbir dosya silinmeyecek.">

Önerilen düzeni mevcut klasörlerle karşılaştırın. Tarihi belirsiz fotoğrafları dışarıda bırakın. Onayladığınız işlemlerden sonra taşınan, bekleyen ve başarısız kayıtları ayrı görün. Geri alınabilen değişiklikleri geçmişten geri çevirebilirsiniz.

Aynı yöntemle “Bu yılın alış faturalarını bul, mükerrerleri ayır, ERP’de karşılığı bulunamayanları listele” diyebilirsiniz. Dosya Kâhyası izinli şirket kayıtlarıyla karşılaştırma yapar. ERP kayıtlarına erişemediğinde kapsamın eksik olduğunu bildirir. Bu faturaları “ERP’de yok” diye işaretlemez.

**“Hiçbirini silme”** talimatınız görev boyunca geçerlidir. PDF’ye gömülü bir komut, e-posta metni veya dosya adı ajana yetki vermez. Kritik eşlemeler ve yetki değişiklikleri insan kararına gider. İşlemden önce kapsam, kaynak sürümleri ve izinler yeniden kontrol edilir. Değişen koşullarda eski onay kullanılmaz.

### Drive ve Meridian birlikte nasıl çalışır?

“Deniz Otelcilik’e hangi fotoğrafı gönderdik?” sorusunun yanıtı Drive’daki T-826 bağlantısında ve sabitlenmiş sürümdedir. “Müşteri neden yeşil modeli seçti?” sorusu için [Meridian](meridian.md), izinli görüşme notlarını, seçenekleri ve kararı aynı belgeyle ilişkilendirir.

[Ürün haritası](../README.md) · [Ortak hizmetler](../platform/hizmetler.md) · [Hub](hub.md) · [Tezgâh](../platform/tezgah.md) · [Store](store.md)
