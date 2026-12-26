# Rebirth Yönetim Merkezi

**Hangi şirkette, kim, nerede, hangi işlemi yapabilir?**

26 Aralık 2026 · [Rebirth Business](../README.md) · [Ortak çalışma deneyimi](../platform/deneyim.md)

Rebirth Yönetim Merkezi, şirketinizin organizasyonunu, uygulamalarını ve erişim kurallarını tek panelde yönetmenizi sağlar. Şirket sahibi, BT yöneticisi ve görev verdiğiniz yöneticiler aynı paneli kendi yetkileriyle kullanır. Örneğin bir şube yöneticisi ekibine kullanıcı ekleyebilirken şirketin güvenlik politikalarını yalnızca bu konuda yetkili yönetici değiştirebilir.

Merkezi doğrudan kendi adresinden veya [Hub](hub.md) üzerinden açabilirsiniz. Ayrıca bir ERP edisyonu veya Yönetim Merkezi lisansı satın almanız gerekmez. Birden fazla şirket yönetiyorsanız üst çubuktaki şirket adı üzerinden veya hesap menüsünden **Çalışma şirketini değiştir** komutuyla işlem yapacağınız şirketi seçersiniz. Bir şirkette yönetici olmanız diğer şirketlerin ayarlarını değiştirme hakkı vermez.

<img src="gorseller/yonetim-genel.svg" width="720" alt="Mobilya A.Ş. genel bakışında ERP için boş kullanıcı hakkı var. İki davet, süresi dolacak bir vekâlet ve T-826 için erişim incelemesi görünüyor.">

**Genel bakış** bekleyen davetleri, süresi dolan vekâletleri, boş kullanıcı haklarını ve inceleme gerektiren erişimleri bir araya getirir. Yönetici, uyarıyı açarak doğrudan ilgili kişiye veya kurala ulaşır. **Bağlantı profili özeti** kurulumun profilini ve bu profilde sunulmayan özellikleri tek listede gösterir.

## Organizasyon

[Şirket yapısı ve çalışma bağlamı](../platform/sirket-yapisi-ve-calisma-baglami.md) hangi şirket adına, hangi işletme ve şubede çalıştığınızı belirler.

Mobilya A.Ş. perakende ve toptan satış yapıyor. Antalya şubesi iki işletmeye de hizmet veriyor. Şubeyi bir kez tanımlayıp her iki işletmeyle ilişkilendirirsiniz. Ana depo ile showroom aynı şubeye bağlı kalsa da depo sorumlusunun ve satış ekibinin çalışma alanları farklı olabilir.

<img src="gorseller/yonetim-organizasyon.svg" width="720" alt="Perakende ve toptan satış işletmeleri aynı Antalya şubesini kullanıyor. Ana depo ile showroom bu şubeye bağlı.">

Şirketin işletmelerini, şubelerini, birimlerini, depolarını ve tesislerini aynı görünümde incelersiniz. Mali takvimi ve dönemleri tanımlar, bağlantısı eksik birimleri görürsünüz. Çalışma saatlerini ve tatil günlerini burada bir kez girersiniz; [ortak takvim](../platform/hizmetler.md#takvim) ve Destek Masası aynı kaydı okur. Yapıyı liste veya **şema** olarak açarsınız. Bir şubenin birden fazla işletmeye hizmet vermesi, çalışanlarına tüm işletmelerin kayıtlarını açmaz.

Birim ağacı müşterinin ekip yapısını gösterir. Örneğin aynı müşteri hizmetleri birimi iki şirkete hizmet verebilir. Çalışanların hangi talepleri görebileceğini ve hangi şirket adına yanıt verebileceğini her şirkette ayrı ayrı belirlersiniz.

Birim ve yönetici ilişkilerini geçerlilik tarihleriyle burada tutarsınız. [HR’da](hr.md#istihdam) ileri tarihli nakli önizlerken bekleyen taleplerin mevcut yöneticide kalmasını veya yeni yöneticiye devrini seçersiniz. Değişiklik aynı organizasyon kaydına işlenir. Yeni erişimler öneri olarak gelir ve yetkili kişi karar verir.

## Kullanıcılar ve Yetkiler

Bir çalışanı organizasyona kaydetmek, ona uygulama erişimi vermekten ayrı bir işlemdir. Örneğin Rebirth Hesabı olmayan bir usta, organizasyon kaydına bağlı kartı veya PIN’iyle MRP atölye istasyonunda yetkili olduğu [üretim iş emrine](mrp.md#atolye) çalışma bildirimi yapabilir. Kişi ve cihaz ayrı kaydedilir. İstasyonun tanınması tek başına işlem yetkisi vermez. Dışarıdan hizmet veren bir mali müşavir ise çalışan kadrosuna eklenmeden belirli bir dönem için yetkilendirilebilir.

1. **Davet edin.** Kişinin [Rebirth Hesabı](hesap.md) ile şirket üyeliğini ilişkilendirin. Kapalı ağda düğümün yerel hesabını kullanın.
2. **Uygulamayı atayın.** Şirketin sahip olduğu kullanıcı haklarından birini kişiye ayırın. Kapasite yetersizse satın alma yetkilisi [Store](store.md) üzerinden ek hak alabilir.
3. **Kapsamı belirleyin.** Grup ve rollerle hangi şubede, hangi kayıtlar üzerinde, hangi işlemlerin yapılabileceğini ve erişimin süresini belirleyin.
4. **Sonucu kontrol edin.** Kişinin tüm atamaları birlikte değerlendirildiğinde hangi yetkileri kazanacağını inceleyin.

**Veri talebi yetkilisi** ayrı bir roldür. Kişilerin kendi verilerine ilişkin taleplerini [Kişi ve Kuruluş Hizmeti](../platform/kisi-ve-kurulus.md#veri-talebi) üzerinden yürütür. Kullanıcı yönetme yetkisi bu işi açmaz.

### Proje kapsamlı roller

[WORK’te](work.md#ekip) üyeliği ve rolünü ilgili şirket ve projeyle sınırlarsınız. Uygulama yöneticiliği gizli projeleri açmaz. Üye olmayan kişi projenin varlığını, adını veya görev sayısını göremez. [Dış katılımcı](work.md#saha) yalnız kuruluşu adına kendisine açılan görev, alan ve eklere ulaşır.

### HR rolleri ve içerik erişimi

İK uzmanı, bordro hazırlayıcı, yönetici ve hassas veri yetkilisi rollerini şirket kapsamında tanımlarsınız. [Genel, Ücret, Sağlık ve Hukuki](hr.md#ozluk) bölmelerinin okuma izinleri ayrıdır. Kullanıcı yönetmek maaş veya özlük belgesi okuma hakkı vermez.

### Akademi ve katılımcılar

[LMS](lms.md#yetki) çalışanları ortak organizasyondan seçer. Henüz hesap açmamış çalışan yüz yüze oturuma katılabilir. Dış katılımcı kendi Rebirth Hesabı ve kuruluşundaki tarihli göreviyle, kendisine açılan eğitimlere erişir. LMS ayarlarını yönetme izni cevap anahtarını veya kişisel sınav sonuçlarını açmaz. Zorunlu eğitim süresi dolduğunda yöneticiye inceleme görevi gider. Roller kendiliğinden değişmez.

### Servis ağında kim hangi işi görür?

[Yetkili servis ve alt servis](servis-yonetimi.md#ag) teknisyenleri kendi Rebirth Hesaplarıyla kuruluşları adına girer. Erişim yalnız atanan işin paylaşılan bölümüyle sınırlıdır. Rol atayan yöneticinin adresi, fotoğrafları veya servis iş emrinin içeriğini görebilmesi için ayrıca yetkisi olmalıdır.

### Erişim Gezgini

Deniz, Antalya şubesinde T-826 teklifini hazırlıyor. İskonto talep edebiliyor ama onaylayamıyor. **Bu bir yetki eksikliği mi, yoksa şirketin istediği görev ayrımı mı?**

<img src="gorseller/yonetim-erisim.svg" width="720" alt="Deniz’in teklif hazırlama hakkı Antalya Satış grubundan, iskonto talebi satış temsilcisi rolünden geliyor. İskontoyu Ece Kaya onaylayabiliyor.">

Erişim Gezgini iki yönde çalışır. Kişiyi seçtiğinizde her iznin kaynağını ve engelin nedenini görürsünüz. İşlemi seçtiğinizde o kapsamda kimlerin yetkili olduğunu bulursunuz. Bu örnekte yönetici Deniz’in rolünü genişletmeden teklifin onay için Ece Kaya’ya gitmesi gerektiğini görür.

[Tezgâh’ta yetki uyarısından incelemeye geçiş](../platform/tezgah.md#yetki-uyarısından-incelemeye)

### Değişikliği uygulamadan önce etkisini görün

Muhasebe birimini Finans altına taşıdığınızda Nur Aras, Finans’a bağlı bir rolden ödeme hazırlama yetkisi kazanacak. Prova, bu değişikliği kaydetmeden önce gösterir. Selin’in ödeme onaylama yetkisi değişmez.

<img src="gorseller/yonetim-prova.svg" width="720" alt="Muhasebe birimini taşımadan önce Nur’un kazanacağı ödeme hazırlama yetkisi ve kaynak rol gösteriliyor.">

Rol, grup veya birim değişikliğinde kazanılan ve kaybedilen izinleri karşılaştırırsınız. Geçici vekâletlerde kapsamı ve bitiş tarihini seçer, aynı kişide birleşmemesi gereken görevleri kontrol edersiniz. Çalışan izne çıkarken vekilini kendisi önerebilir.

### Ayrılış ve iş devri

[HR’da çıkış tarihi kesinleşince](hr.md#ayrilis) erişim ve iş devri için görev açılır. HR erişimi kendiliğinden kapatmaz. Yönetim Merkezi’nde erişimi kapatmak da işten çıkış oluşturmaz.

Deniz şirketten ayrıldığında Mobilya A.Ş. erişimini kapatıp devredilecek kayıtlarını inceleyebilirsiniz. Üç satış teklifini ve bir müşteri talebini devralacak kişinin yetkilerini kontrol edersiniz. ERP doğruladığında üç teklifin devri tamamlanır. Müşteri talebinin devri ise Destek Masası’ndan teyit bekler.

<img src="gorseller/yonetim-devir.svg" width="720" alt="Ece Kaya’ya devredilen üç teklif ERP tarafından doğrulandı. Bir müşteri talebi için Destek Masası teyidi bekleniyor.">

**Erişimi hemen durdurun.** Çıkış kesinleşmeden de acil durumda tek işlemle kişinin bu şirketteki bütün oturumlarını kapatır; şirket erişimini, rollerini ve kurumsal bağlantı belirteçlerini askıya alırsınız. Kişinin yetkisiyle çalışan takip ve otomasyonlar durur. Şirketin hizmet kimliğiyle çalışan otomasyonlar durmaz, yeni sorumlu bekler. Sorumlusuz kalan teklif, talep, WORK görevi, kurumsal akış ve dosyalar [İşlerim](../platform/islerim.md)’de devir kuyruğuna düşer. Bağlantısız bir cihazda anında kesinti beklenmez: cihazdaki yerel yetki kendi geçerlilik süresi dolunca kapanır, cihaz bağlandığında iptal hemen uygulanır.

HR çıkış bildirimi, izin ve kıdem, fiziki zimmet, avans ve personel cari mahsubu, devralanın seçimi ve [AI Mail’de kişisel yazışma incelemesi](ai-mail.md#bir-müşteri-ilişkisini-devralırken) ayrı yürür ve insan kararı ister. Ayrılış ekranı CRM, AI Mail, AI Contacts, AI Identity, LMS ve POS dahil bütün uygulamalardaki sonuçları tek görünümde gösterir. Son adımda boşalan kullanıcı hakkını serbest bırakırsınız.

Kişisel hesap ve diğer şirketlerdeki üyelikler korunur. Şirketin doğrulanmış alan adında oluşturduğu yönetilen hesap ise şirketin denetiminde kalır.

Deniz’in [WORK](work.md#ekip) kayıtlarında 12 açık görevi ve üç proje yöneticiliğini ayrı ayrı devredersiniz. Tamamladığı 40 görevde “Tamamlayan” alanında Deniz’in adı kalır.

### Bir çalışan ayrılınca otomasyonları ne olur?

Ayrılış ekranında kişinin oluşturduğu akışları, sorumlu olduğu işleri ve kişisel erişimine bağlı adımları ayrı ayrı görürsünüz. Ece’nin şirket üyeliği sona erdiğinde onun adına yapılan takip durur. Ece’nin sorumlu olduğu stok kontrolü ise şirketin kendi hizmet kimliğiyle çalışıyorsa ve gerekli izinler geçerliyse devam eder.

<img src="gorseller/yonetim-otomasyon-devir.svg" width="720" alt="Ece’nin kişisel takibi durdu. Şirketin stok kontrolü sürüyor ve sorumlu ataması bekliyor. Kişisel kutuya bağlı adım yeni bağlantı bekliyor.">

Sorumlusuz kalan kurumsal akış için sağlık uyarısı açılır. Devir listesinde yeni sorumluyu atar, [kişisel bağlantıya bağımlı adımları](baglantilarim.md) incelersiniz. Sorumluyu değiştirmek eski çalışanın izinlerini devretmez. Kullanılamayan bağlantıya bağlı adım, geçerli ve yetkili bir bağlantı sağlanana kadar bekler.

Hizmet kimliğini, izinleri ve iş devrini Yönetim Merkezi’nde yönetirsiniz. Her hizmet kimliğinin bir sorumlusu ve yazılı amacı vardır. Durdurulan kimlik çalışmaz, bağlı akışlar bekler ve [etkin hizmet kimliği](../platform/lisans-sistemi.md#hizmet-kimligi) kapasitesinden düşer. Sorumlu ayrılınca kimlik durmaz, devir listesine düşer. Ticari akışın saatini [Rebirth Otomasyon](otomasyon.md) üzerinden değiştirirsiniz. Düğüm yöneticisi [teknik işleri ve hata kuyruğunu](../platform/olay-ve-isleme-altyapisi.md) [Rebirth Sistem Yönetim Paneli (Node Admin)](../platform/node-admin.md) üzerinden izler. [Sistem müdahaleleri](../platform/sistem-sagligi.md#kim-müdahale-eder) ayrı yetki gerektirir. Şirket yöneticisi olmak düğüme müdahale yetkisi vermez. Teknik yönetim yetkisi de şirket belgelerini açmaz.

Şirket bağlantısını yönetme yetkisi, kaydedilmiş [teknik anahtarı](../platform/gizli-anahtarlar.md) okuma hakkı vermez. Yetkili yönetici bağlantıyı sınar, anahtarı yeniler veya erişimi iptal eder. Çalışanın [kişisel kasası](ai-identity.md) bu işlemlerin dışında kalır.

### Ajanın yetkisini inceleyin

Bir ajanın hangi şirket adına, hangi uygulamada ve hangi sınırlar içinde çalıştığını inceleyin. Örneğin tahsilat hizmeti bakiyeleri okuyabilir ve öneri hazırlayabilir. Alıcıları kendisi değerlendirdiyse [toplu gönderim](../platform/karar-ve-onay.md#toplu-karar-ekranı) başlangıçta insan kararı bekler.

**İzin ile sınır ayrıdır.** İzin, ajanın en fazla ne yapabileceğidir. Sınır, o iznin içinde neyi kendi başına yapacağını, neyde onay bekleyeceğini söyler. Ajanın ne kadar özgür olacağına işletmenin sahibi veya yetki verdiği yönetici karar verir. Dışarı giden veya para içeren iş onayla başlar; yönetici bu işi ajana tamamen bırakabilir veya “şu durumda bana sor” diye koşul ekler. Özerklik düzeyini yükseltmek eksik bir izni tamamlamaz, grubun kilitlediği işi açmaz ve yasanın istediği onayı kaldırmaz.

Sizin adınıza çalışan bir ajanın yetki kaydında kendi işlem hakkınızı, kurum politikasını ve ajana devrettiğiniz izinleri birlikte görürsünüz. Şirket, şube, hesap ve kayıt kapsamını, geçerlilik süresini, tutar ve işlem limitlerini kontrol edebilirsiniz. Özerklik seviyesi, ayrıca gereken onay ve yetkiyi geri aldığınızda ne olacağı ayrı ayrı gösterilir. En dar sınır geçerlidir. Ajan sizin yetkinizi aşamaz.

<a id="dis-taraf"></a>

### Dış taraf erişimi verin

Başka bir kuruluşun çalışanı kendi [Rebirth Hesabı](hesap.md) ile, kuruluşu adına tarihli görevle ve sınırlı erişimle çalışır. Bu, Yönetim Merkezi’nin yeteneğidir. [B2B](b2b.md#erisim) bayi çalışanları, [WORK](work.md) dış katılımcıları, [Servis Yönetimi](servis-yonetimi.md) yetkili servisleri, [C2C Pazaryeri](c2c.md) kurumsal satıcıları [LMS](lms.md) dış öğrenenleri ve [HR](hr.md#bordro) bordro paketini açan dış mali müşavir aynı kuralı kullanır. Daveti ürünün içinden başlatsanız da erişim burada verilir ve burada görünür. Görev bitince ilgili erişim kapanır.

[B2B portalında](b2b.md#erisim) dış taraf erişimini satıcı şirket, portal ve bayi kuruluşuyla sınırlarsınız. Çalışan kendi [Rebirth Hesabı](hesap.md) ile girer ve geçerli görevi olan kuruluşu seçer. Bayinin portal yöneticisi bu sınırlar içinde sipariş, onay ve ekstre rollerini ayrı ayrı verir. Görev bitince ilgili erişim kapanır. Satıcının portal ayarlarını yönetme yetkisi bayi bakiyelerini veya siparişlerini okuma hakkı vermez.

<a id="kurumsal-giris"></a>

### Çalışanlarımız şirket hesabıyla girebilir mi?

Kurumunuzun kullandığı kimlik sağlayıcısını **Kurumsal giriş** ile bağlarsınız. Çalışan şirket hesabıyla giriş yapar, rolünü ve yetkisini yine Yönetim Merkezi belirler. Sağlayıcıya ulaşılamazsa yöneticinin yerel kurtarma girişi açık kalır.

**Şirketinizin alan adını doğruladığınızda** o adresle kişisel Rebirth Hesabı açmış çalışanlara haber gider. Kişi hesabını şirkete bırakır ya da adresini değiştirip kişisel olarak sürdürür. Seçim yapana kadar hesap kişisel kalır, içindeki veriler şirkete geçmez.

## Şirketin diğer yönetim alanları

| Alan | Burada ne yaparsınız? |
|---|---|
| Uygulamalar | Şirkette etkin uygulamaları ve bunlara kimlerin eriştiğini incelersiniz. |
| [Lisanslar ve Abonelikler](../platform/lisans-denetimi.md) | Kullanıcı kapasitesini, atamaları ve yenileme tarihlerini izlersiniz. Satın alma ve yenileme için Store’a geçersiniz. Lisans Merkezi hakkın kaynağıdır; Yönetim Merkezi düğümdeki tahsisi ve kişiye atamayı, Store edinme ve talepleri gösterir. |
| Güvenlik | Şirketin doğrulama koşullarını, [kurumsal girişi](#kurumsal-giris), alan adlarını, erişim risklerini ve yönetici erişimini kurtarma seçeneklerini kontrol edersiniz. |
| [Yapay zekâ ve Ajanlar](../platform/rebirth-ai.md) | Hangi ajanın hangi şirket verisini okuyabileceğini, ne önerebileceğini ve hangi işlemler için onay isteyeceğini belirlersiniz. **Modeller ve kullanım** bölümünde açık modelleri, kullanım bütçesini ve harcanan krediyi görürsünüz. |
| Bağlantılar | [Bağlantılarım](baglantilarim.md) üzerinden şirket hesaplarını, kullanım izinlerini ve bir bağlantıyı kaldırmanın etkisini incelersiniz. |
| [Yapılandırma](../platform/yapilandirma.md) | Şirketin ortak tanımlarını, varsayılanlarını ve uygulamaların kullandığı politikaları düzenlersiniz. |
| [Denetim](../platform/denetim.md) | Bir yetkiyi kimin, ne zaman ve hangi kapsamda değiştirdiğini, başarısız girişleri ve yeni cihazları izlersiniz. |

## Yönetimin sınırları

Kendi profilinizi, cihazlarınızı ve kişisel izinlerinizi **Rebirth Hesabı** üzerinden yönetirsiniz. **Yönetim Merkezi** yalnızca seçili şirkete ait yönetim işlemlerini açar. Kullanıcı yönetebilmek, şirketin faturalarını veya destek yazışmalarını okuma hakkı vermez.

[AI Mail’de kurumsal devir](ai-mail.md#bir-müşteri-ilişkisini-devralırken) için kapsamı ve özeti alacak kişiyi belirlersiniz. Bu yetkiyle ayrılan çalışanın iletilerini okuyamazsınız. Yeni sorumlu kendi izinleriyle çalışır. Kişisel kutular ve aktarımına izin verilmemiş yazışmalar devrin dışında kalır.

Yedekleme, güncelleme ve teknik kurtarma işlemleri düğüm yönetiminde yürütülür. KontrolSoft’un sözleşme ve lisansları yönettiği [Lisans Merkezi](../platform/lisans-sistemi.md) de ayrı çalışır. Ticari yönetim yetkisi müşterinin şirket verilerine erişim sağlamaz.

[AI Files’ta](ai-files.md#güven) kitaplık yönetimi, içerik okuma ve kalıcı imha ayrı izinlerdir. Çalışanın ayrılışında şirkete devredilmiş dosyalar ve kurumsal kopyalar şirkette kalır. Taslaklardaki kişisel bağlantıları inceleyebilirsiniz. Bu inceleme kişisel alanı açmaz.

## Kişi kaydı ve şirket üyeliği

[Kişi ve Kuruluş Hizmeti](../platform/kisi-ve-kurulus.md) ile tanımlanan bir muhatap kendiliğinden şirket kullanıcısı olmaz. [AI Contacts](ai-contacts.md) devirlerinde yönetici kurumsal kapsamı ve sorumluyu seçer. Bu işlem özel notları devretmez ve yöneticiye yazışma okuma yetkisi vermez.

KontrolSoft satış ekibindeki bir çalışan ayrıldığında Ahmet Demir’e verilen yenileme sözü ve şirket adına kaydedilmiş yazışma tercihi yetkili yeni sorumluya geçebilir. Aynı kişinin RIV7 teslimatları ve çalışanın özel arkadaşlık geçmişi devir dışında kalır. Eski sorumlunun KontrolSoft erişimi kapandığında bu ilişkiye ait yapay zekâ özetlerine erişimi de sona erer.

---

[Rebirth Hesabı](hesap.md) · [Hub](hub.md) · [Tezgâh](../platform/tezgah.md) · [Store](store.md) · [Ortak hizmetler](../platform/hizmetler.md)
