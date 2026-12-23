# Rebirth sözlüğü

23 Aralık 2026 · [Rebirth Business](README.md) · [Örnek veri](ornek-veri.md) · [Katalog çalışma rehberi](readme_for_agents.md)

**Bu sayfa katalogda kullandığımız kavramları tek cümleyle tanımlar.** Aynı sözcük iki farklı şeyi anlatıyorsa niteleyicisiyle ayrı satırda durur. Ürün sayfalarındaki bir terim bu tanımla çelişiyorsa sözlük esas alınır.

## Hesap, kimlik ve şirket

| Kavram | Tek cümlede | Nerede | Karıştırılan komşusu |
|---|---|---|---|
| Rebirth Hesabı | Kişiyi tanımlayan, şirket üyeliğinden bağımsız hesap. | [Hesap](urunler/hesap.md) | Login, AI Identity |
| Rebirth Login | Kimliği doğrulayıp oturumu açan ortak giriş. | [Login](urunler/login.md) | Rebirth Hesabı |
| AI Identity kasası | Parolaların ve dijital kimliklerin korunduğu kişisel veya kurumsal kasa. Oturum açmak kasayı açmaz. | [AI Identity](urunler/ai-identity.md) | POS kasası, nakit kasası |
| Kurumsal müşteri (tenant) | Kendi veritabanı olan Rebirth müşterisi. Ortak yüzeyler müşteriler arasında birleşmez. | [Şirket Yapısı](platform/sirket-yapisi-ve-calisma-baglami.md) | Şirket |
| Şirket | Kurumsal müşterinin içindeki tüzel kişi. İşlem her zaman tek şirket adına yürür. | [Şirket Yapısı](platform/sirket-yapisi-ve-calisma-baglami.md) | Kurumsal müşteri |
| Görüntüleme kapsamı | Hangi şirketlerin kayıtlarını birlikte görebileceğiniz. | [Şirket Yapısı](platform/sirket-yapisi-ve-calisma-baglami.md) | Çalışma şirketi |
| Çalışma şirketi | Sıfırdan başlattığınız işlemin hangi şirket adına açılacağı. Komutun adı **Çalışma şirketini değiştir**. | [Şirket Yapısı](platform/sirket-yapisi-ve-calisma-baglami.md) | Görüntüleme kapsamı |
| Kayıt bağlamı | Açtığınız mevcut kaydın kendi şirketi. Kayıt açmak çalışma şirketini değiştirmez. | [Şirket Yapısı](platform/sirket-yapisi-ve-calisma-baglami.md) | Çalışma şirketi |
| Görev (pozisyon) | Kişinin bir kuruluşta belirli tarihler arasında üstlendiği iş, örneğin satın alma sorumluluğu. | [Kişi ve Kuruluş](platform/kisi-ve-kurulus.md) | Unvan, rol, görev (iş) |
| Unvan | Sözleşmede veya kartvizitte yazan ad. Yetki vermez. | [HR](urunler/hr.md) | Rol |
| Rol | Kişiye atanan yetkilerin adı. | [Yönetim Merkezi](urunler/yonetim.md) | Unvan |
| Görev (iş) | Birine atanmış yapılacak iş. | [İşlerim](platform/islerim.md), [WORK](urunler/work.md) | Görev (pozisyon) |
| Dış taraf erişimi | Başka bir kuruluşun çalışanının kendi Rebirth Hesabıyla, kuruluşu adına tarihli görevle ve sınırlı erişimle çalışması. Yönetim Merkezi yeteneğidir. | [Yönetim Merkezi](urunler/yonetim.md) | Kullanıcı hakkı |
| Hizmet kimliği | Şirket adına çalışan otomasyon veya ajanın kimliği; sorumlusu, amacı ve yetkileri vardır. | [Otomasyon](urunler/otomasyon.md), [Yönetim Merkezi](urunler/yonetim.md) | Kişi adına çalışan ajan |

## Onay ve iş takibi

| Kavram | Tek cümlede | Nerede | Karıştırılan komşusu |
|---|---|---|---|
| Teyit | Kişinin kendi işlemini son kez kontrol edip onaylaması. | [Karar ve Onay](platform/karar-ve-onay.md#teyit) | Bağımsız onay |
| Bağımsız onay | Başka bir yetkilinin, talep sahibinden ayrı olarak verdiği karar. Talep sahibi ve ajan kendi talebini onaylayamaz. | [Karar ve Onay](platform/karar-ve-onay.md#teyit) | Teyit |
| Karar kartı | Bir kararın sonucu ve dayanaklarıyla göründüğü kart. İşlerim'de ve kaynak kayıtta aynıdır; ikisinden de karar verilir. Bildirim ve Home karar vermez, karar kartına götürür. | [Karar ve Onay](platform/karar-ve-onay.md) | Bildirim |
| İşlerim | Size atanan görevleri ve onayları tek listede gösteren ortak ekran. Sekmeler: Onayımda · Bana atanan · Beklediklerim. | [İşlerim](platform/islerim.md) | Lisans işleri |
| Bekleyen işlerim | İşlerim'in Home'daki özet kartı. | [Home](urunler/home.md) | — |
| Bekleyenler | Tezgâh'ta bir iş alanının, yetkiniz içindeki bütün iş kuyruğu; kime atandığına bakmaz. **Bana atanan** süzgeciyle yalnız size düşenleri görürsünüz. | [Tezgâh](platform/tezgah.md) | İşlerim |
| Toplantı | Zamanı, katılımcıları ve daveti AI Calendar'da; gündemi, notları ve kararları WORK'te duran tek kayıt. | [AI Calendar](urunler/ai-calendar.md#toplanti), [WORK](urunler/work.md#soz) | Basit etkinlik |
| Müsaitlik | Kişinin bir saatte uygun olup olmadığı. Neden dolu olduğu yazmaz. | [AI Calendar](urunler/ai-calendar.md) | İzin kaydı |
| Şirket duyurusu | Yetkili kişinin çalışanlara yazdığı, bitiş tarihi olan kısa haber. | [Bildirim](urunler/bildirim.md#duyuru) | Kampanya |
| Lisans işleri | Lisans Merkezi'nde KontrolSoft, iş ortağı ve müşteri yetkilisinin lisans talepleri listesi. | [Merkez Paneli](platform/merkez-paneli.md) | İşlerim |
| İşlem Zinciri | Bir işlemin kim tarafından, kimin adına, hangi yetkiyle yapıldığının ortak kaydı. Uygulamalardaki çalıştırma, teslimat ve çıktı geçmişleri onun görünümleridir. | [Denetim](platform/denetim.md) | Uygulama geçmişi |
| Tahmin | Söz verilmemiş tarih veya tutar etiketi. | Bütün uygulamalar | Taahhüt |
| Talep | Her zaman niteleyiciyle kullanılır: destek talebi, satın alma talebi, iskonto talebi, lisans talebi. | — | — |

## Ticari kayıtlar

| Kavram | Tek cümlede | Nerede | Karıştırılan komşusu |
|---|---|---|---|
| Form | Site, saha, şirket içi veya iş sonrası sorulan alanların tek tanımı; yanıtı ilgili uygulama işler. | [Ortak yetenekler](platform/ortak-yetenekler.md#form) | Sınav, çıktı şablonu |
| Ödeme bağlantısı | Müşteriye gönderilen, tutarı kaynak belgeden gelen ödeme isteği. | [Ortak yetenekler](platform/ortak-yetenekler.md#odeme) | Ödeme hesabı bağlantısı |
| Varlık kartı | Araç, ekipman, bilgisayar veya odanın tek kaydı; zimmet, uygunluk ve bakım tarihi bu karttadır. | [Ortak yetenekler](platform/ortak-yetenekler.md#varlik) | Kurulu cihaz |
| Müşteri alanı | Şirketin müşterisinin kendi sipariş, talep, servis ve eğitimini tek girişle gördüğü yer. | [Ortak yetenekler](platform/ortak-yetenekler.md#musteri-alani) | B2B portalı |
| İç not | Yalnız ekibin gördüğü yorum; sonradan müşteriye açılmaz. | [Ortak yetenekler](platform/ortak-yetenekler.md#yorum) | Yanıt |
| Ek alan | Şirketin kayda eklediği kendi bilgi alanı. | [Ortak yetenekler](platform/ortak-yetenekler.md#ek-alan) | Etiket |
| Raporlar ve Analiz | Bütün uygulamaların raporlarını gösteren ortak ekran ve hizmet; ayrıca satılmaz. | [Raporlar ve Analiz](platform/raporlar-ve-analiz.md) | Çıktı Merkezi |
| Ek satış, brüt kâr, kampanya katkısı | Kampanyada üç ayrı ölçü: kontrol grubuna göre fazladan satış, onun kârı ve gider düşülmüş hâli. | [Raporlar ve Analiz](platform/raporlar-ve-analiz.md#olcu) | — |
| Rebirth Ticari Çekirdek | Her kurumsal kurulumda bulunan ortak ticari temel: kişi ve cari bağı, ürün, stok, fiyat, ticari kurallar, teklif, sipariş ve varlık kaydı, stok tahsisi ve rezervasyon. Ayrı satın alınan bir ürün değildir. | [ERP](urunler/erp.md), [Lisans Sistemi](platform/lisans-sistemi.md) | ERP edisyonu |
| ERP edisyonu | Ticari Çekirdek üzerinde fatura, finans ve e-belge yeteneklerini, Palladium ve üstünde muhasebeyi açan sürümlenmiş bileşim. | [Lisans Sistemi](platform/lisans-sistemi.md) | Ticari Çekirdek |
| Tekil paket | Destek Masası, CMS, Servis Yönetimi veya C2C Pazaryeri'ni gereken çekirdek yetenekleriyle getiren paket. Destek Masası, Servis Yönetimi ve C2C Pazaryeri yalnız kendi işinin faturasını keser; CMS fatura kesmez. | [Lisans Sistemi](platform/lisans-sistemi.md) | ERP edisyonu |
| Satış ve yayın noktası | Mağaza, site, portal, pazaryeri mağazası gibi satış yapılan veya ürün yayımlanan her yer. "Satış kanalı" yerine bu ad kullanılır. | [Satış ve Yayın Noktaları](platform/satis-ve-yayin-noktalari.md) | Kanal |
| Kanal | Yalnız iletişim yolu: e-posta, SMS, mesajlaşma hattı. | [Bildirim](urunler/bildirim.md), [İletişim](urunler/iletisim.md) | Satış ve yayın noktası |
| Satış kotası | Bir noktaya ayrılan ve rezervasyonun anında düştüğü miktar. Sahibi Ticari Çekirdek; Orbit yönetim arayüzlerinden biridir. | [Satış ve Yayın Noktaları](platform/satis-ve-yayin-noktalari.md) | Kullanılabilir stok |
| Koşul künyesi | Sipariş satırına bağlanan o günkü liste, iskonto, kampanya, geçerlilik, kur ve kur tarihi. | [B2B](urunler/b2b.md) | Fiyat listesi |
| Ödeme sözü | Karşı tarafın ödeme beyanı. Kurumsal kaydı Ticari Çekirdek’teki cari karttadır; tahsilat değildir. | [Cari kart](urunler/erp.md) | Dekont, tahsilat |
| Dekont | Ödeme yapıldığına dair beyan belgesi; banka hareketi doğrulanana kadar tahsilat sayılmaz. | [B2B](urunler/b2b.md), [ERP](urunler/erp.md) | Tahsilat |
| Tahsilat | ERP’de ya da harici ERP’de alacağı kapatan mali kayıt. Nakitte kasa hareketine, karta ve havalede doğrulanmış ödemeye dayanır. Ödeme onayı ile paranın bankaya geçtiğinin mutabakatı ayrı durumlardır. | [ERP](urunler/erp.md) | Ödeme sözü |
| Söz Defteri | AI Mail'de size verilen ve sizin verdiğiniz sözlerin kişisel takibi. | [AI Mail](urunler/ai-mail.md) | CRM taahhüdü |
| Taahhüt (CRM) | Temsilcinin dönem için verdiği satış öngörüsü. | [CRM](urunler/crm.md#tahmin) | Söz Defteri |
| Hizmet seviyesi | Destek talebinde yanıt ve çözüm süresi hedefi. | [Destek Masası](urunler/destek-masasi.md) | Taahhüt |
| Servis iş emri | Servis Yönetimi'ndeki teknik iş kaydı (SE-). | [Servis Yönetimi](urunler/servis-yonetimi.md) | Üretim iş emri |
| Üretim iş emri | MRP'deki üretim kaydı (İE-). | [MRP](urunler/mrp.md) | Servis iş emri |
| Mesaj, konuşma, talep | Mesaj tek iletidir; konuşma bir kişiyle süren ileti dizisidir; talep çözülmesi gereken iştir. | [Destek Masası](urunler/destek-masasi.md) | — |

## Para ve kasa

| Kavram | Tek cümlede | Nerede | Karıştırılan komşusu |
|---|---|---|---|
| Belge para birimi | Belgenin kesildiği para birimi. Satırlar başka para birimlerinde olabilir. | [ERP](urunler/erp.md#doviz) | Takip para birimi |
| Belge kuru | Belgedeki her yabancı para birimi için kaydedilen kur; kaynağı ve zamanıyla saklanır, kesinleşince değişmez. | [ERP](urunler/erp.md#doviz) | Güncel kur |
| Takip para birimi | Cari hesabın açık kalemlerinin izlendiği para birimi; döviz üzerinden anlaşılan caride belge Türk lirası kesilse de açık kalem dövizle izlenir. | [ERP](urunler/erp.md#doviz) | Belge para birimi |
| Kur farkı faturası | Döviz tarafı kapanan açık kalemde kalan Türk lirası farkını kapatan, Türk lirası kesilen fatura. | [ERP](urunler/erp.md#doviz) | Kur değerlemesi |
| Rebirth POS | Mağaza satış uygulaması; her zaman tam adla anılır. | [POS](urunler/pos.md) | Sanal POS, kart cihazı |
| Kasa (terminal) | Mağazadaki POS satış noktası, örneğin Kasa 02. | [POS](urunler/pos.md) | Nakit kasası, AI Identity kasası |
| Nakit kasası | ERP Finans'ta para hareketlerini tutan hesap. | [ERP](urunler/erp.md) | Kasa (terminal) |
| Kart cihazı tahsilatı | Bankanın mağazadaki kart cihazından geçen ödeme. | [POS](urunler/pos.md#gun-sonu) | Sanal POS bağlantısı |
| Sanal POS bağlantısı | İnternetten kartla ödeme için Entegrasyon Merkezi'ndeki ödeme sağlayıcısı bağlantısı. | [Entegrasyon](urunler/entegrasyon.md) | Rebirth POS |
| Sonuç belirsiz | Dış işlemin sonucunun bilinmediği iç durum; otomatik tekrarlanmaz. e-Belge, kargo ve ödeme gibi her dış işlemde görülebilir. Ödemede müşteri bunu **Ödeme sonucu doğrulanıyor** diye görür. | [Olay ve İşleme Altyapısı](platform/olay-ve-isleme-altyapisi.md) | Kural eşleşmedi |

## Lisans ve bağlantı

| Kavram | Tek cümlede | Nerede | Karıştırılan komşusu |
|---|---|---|---|
| KontrolSoft Lisans Sistemi | Çatı'daki ticari hak sistemi. | [Lisans Sistemi](platform/lisans-sistemi.md) | Lisans Merkezi |
| Lisans Merkezi | Lisans Sistemi'nin ekranı; hakkın kaynağı burada görünür. | [Lisans Sistemi](platform/lisans-sistemi.md) | Yönetim Merkezi'ndeki lisans görünümü |
| Rebirth iş ortağı (bayi) | Rebirth'ü satan ve müşteriye hizmet veren KontrolSoft iş ortağı. Çatı katmanında her zaman bu adla. | [Çatı](platform/cati.md) | Bayi (müşterinin) |
| Bayi | İş uygulamalarında müşterinin kendi bayisi, örneğin Ekin Bayi. | [B2B](urunler/b2b.md) | Rebirth iş ortağı |
| Ürün, yetenek, kapasite, tüketim hakkı | Ne edinildiği, hangi işlemlerin açıldığı, ne kadar kaynak atanabileceği ve ne kadar kredi kullanılabileceği. | [Lisans Sistemi](platform/lisans-sistemi.md) | Yetki |
| Etkin hizmet kimliği | Şirket adına çalışan ve durdurulmamış hizmet kimliği; kapasite olarak sayılır. Aynı kimliğin paralel kopyaları tek sayılır. | [Lisans Sistemi](platform/lisans-sistemi.md) | Kullanıcı hakkı |
| Lisans süreklilik modu | Bağlantı kesintisi toleransı bittiğinde günlük ticari işlerin sürdüğü, kapsamı genişleten işlemlerin durduğu çalışma biçimi. | [Lisans Denetimi](platform/lisans-denetimi.md) | Kısıtlı profil |
| Bağlantı profili | Düğümün dış dünyayla nasıl konuştuğu: Bağlı, Kısıtlı, kapalı ağ. | [README](README.md#rebirth-nasıl-çalışır) | Lisans süreklilik modu |
| Düğüm | Kurumsal kayıtların tutulduğu, müşterinin veya Rebirth'ün onun için barındırdığı sunucu. | [Node Admin](platform/node-admin.md) | Yayın ortamı |
| Yayın ortamı | Dışa açık yüzlerin çalıştığı Rebirth ortamı; düğüm istekleri kendisi çeker. | [B2B](urunler/b2b.md#yayin) | Düğüm |
| Herkese açık yayın noktası yayını | Kısıtlı profilde müşterinin açtığı tek giden yayın istisnası. | [Satış ve Yayın Noktaları](platform/satis-ve-yayin-noktalari.md) | Portal yayını |

## Yapay zekâ

| Kavram | Tek cümlede | Nerede | Karıştırılan komşusu |
|---|---|---|---|
| Rebirth AI | Ortak yapay zekâ hizmetleri (Katman 2). | [Rebirth AI](platform/rebirth-ai.md) | AI Asistan |
| AI Asistan | Kullanıcıyla etkileşen, açıklayan ve yönlendiren ekran içi yardımcı. | [AI Asistan](platform/ai-asistan.md) | Kâhya |
| Kâhya | Bir alanda uzmanlaşmış analiz ve öneri bileşeni: Dosya, Rehber, Ticaret Kâhyası. | [Rebirth AI](platform/rebirth-ai.md) | Ajan |
| Yapay zekâ ajanı | Yetkilendirilmiş hedef ve işlemleri yürüten bileşen. Kendi önerisini onaylayamaz. | [Rebirth AI](platform/rebirth-ai.md) | Otomasyon |
| Otomasyon hizmeti | Tanımlı kuralları uygulayan, onay ve görevleri yöneten ortak hizmet (Katman 2). | [Otomasyon](urunler/otomasyon.md) | Rebirth Otomasyon |
| Rebirth Otomasyon | Şirkete özel, çok uygulamalı akışlar kuran ürün. | [Otomasyon](urunler/otomasyon.md) | Otomasyon hizmeti |
| Meridian | Bağlamı, değerlendirmeyi, kararı ve sonuç takibini bir araya getiren çalışma alanı. | [Meridian](urunler/meridian.md) | AI Asistan |
| Kazanılmış güven | Ajanın geçmiş performansından doğan güven; yetki vermez. | [Rebirth AI](platform/rebirth-ai.md) | Yetki |
| Sürüm yeterliliği | Yeni model veya ajan sürümünün bir görev türünü güvenilir yaptığının doğrulanması. | [Rebirth AI](platform/rebirth-ai.md) | Kazanılmış güven |

## Dosya

| Kavram | Tek cümlede | Nerede | Karıştırılan komşusu |
|---|---|---|---|
| Ortak dosya hizmeti | Her kurulumda bulunan ve bütün uygulamaların kullandığı Katman 2 hizmeti: seçici, kayda bağlama, sürüm, koruma, imha, tarama, belge kesinleştirme. Ürün adı değildir, küçük harfle yazılır. | [Ortak dosya hizmeti](platform/dosya-hizmeti.md) | AI Files |
| AI Files | Ekosistemin dosya uygulaması; kâhya, soy ağacı, zaman çizgisi ve Talep Odası onundur. Ayrıca satılmaz. Eski adı AI Drive’dır; yeni ad hiçbir dilde çevrilmez. | [AI Files](urunler/ai-files.md) | Ortak dosya hizmeti |
| Kullanım defteri | Bir dosyanın hangi kayıtta, hangi amaçla ve hangi sürümüyle kullanıldığını gösteren kayıt. | [AI Files](urunler/ai-files.md#bağ) | Erişim geçmişi |
| Bağlama biçimi | Kaydın dosyayı nasıl izlediği: **Günceli izle**, **Sürüme sabit** veya **Kesinleşince sabit**. İşin kuralı belirler. | [AI Files](urunler/ai-files.md#bağ) | Koruma |
| Koruma | Bir dosyanın veya sürümün silinmesini engelleyen, sona erme koşulu belli neden. | [Ortak dosya hizmeti](platform/dosya-hizmeti.md) | Bağlama biçimi |
| Gelenler | Henüz kayda bağlanmamış yüklemeler. Kişisel ve şirket Gelenler’i ayrıdır. | [AI Files](urunler/ai-files.md) | Gelen kutusu |

## Adlar ve ekranlar

- **"Merkez"** yalnız ürün ve hizmet adlarında kullanılır: Bildirim Merkezi, İletişim Merkezi, Yönetim Merkezi, Entegrasyon Merkezi, Çıktı Merkezi, Lisans Merkezi, Merkez Paneli. Uygulama içindeki ekranlar "… görünümü" veya işlevini söyleyen bir adla anılır.
- **Temel uygulamalar** beştir: AI Identity, AI Mail, AI Contacts, AI Files, AI Calendar.
- **Telefon uygulaması** tektir ve adı Rebirth'tür. Temel uygulamaların kendi uygulamaları vardır.
- **Destek Masası**'nın adı her yerde "Rebirth Destek Masası" ya da kısaca "Destek Masası"dır.
- Bildirim Merkezi'nde onay bekleyenler sekmesinin adı **Onaylar**'dır.

## Kayıt önekleri

Örneklerde her önek tek bir kayıt türünü gösterir. Gerçek üründe numara serilerini [Yapılandırma](platform/yapilandirma.md) belirler.

| Önek | Kayıt | Örnek |
|---|---|---|
| `T-` | Satış teklifi | T-826 |
| `S-` | Satış siparişi (mağaza, site, portal dahil) | S-100, S-184 |
| `F-` | Satış faturası | F-201 |
| `İ-` | İade belgesi | İ-012 |
| `FR-` | CRM fırsatı | FR-204 |
| `ST-` | Satın alma talebi | ST-218 |
| `SA-` | Satın alma siparişi | SA-2026-00421 |
| `MK-` | Mal kabulü | MK-0187 |
| `İE-` | Üretim iş emri | İE-41 |
| `SE-` | Servis iş emri | SE-36 |
| `#` | Destek talebi | #2184 |
| `K` | Lojistik kolisi | K1, K2 |
| `BG-` | Entegrasyon bağlantısı | BG-01 |
| `N-` | Satış ve yayın noktası | N-01 |
| `M-` | Muhasebe fişi | M-318 |
| `D-` | Dosya | D-1048 |

[Dizine dön](README.md)
