# Rebirth Servis Yönetimi

**“Menteşeyi değiştirdik. Bayi neyi imzaladı, araçta kaç parça kaldı, müşteriye fatura gidecek mi?”**

Ekin Bayi, M2 sandalyeyi kapatırken menteşenin sıkıştığını bildiriyor. Fotoğrafı inceleyen destek temsilcisi yerinde müdahale istiyor. Teknisyen çarşamba sabahı yola çıkarken hangi sandalyeye bakacağını, hangi parçanın ayrıldığını ve önceki onarımda ne yapıldığını biliyor.

<img src="gorseller/servis-talep.svg" width="800" alt="Destek Masası’ndaki açık #2184 talebinden Servis Yönetimi’nde SE-36 açılıyor. Teknik ekip menteşe kontrolü ve parça hazırlığı için ziyaret planlıyor.">

Rebirth Servis Yönetimi saha ziyaretlerini, atölye onarımlarını, sözleşmeli bakımları ve yetkili servis ağını aynı servis iş emri üzerinden izlemenizi sağlar. Yapılan müdahaleden imzalanan rapora, kullanılan parçadan faturaya aday satıra kadar her adımın dayanağını görebilirsiniz.

23 Aralık 2026 · [Rebirth Business](../README.md) · [Servis iş emri](#emir) · [Garanti](#garanti) · [Saha](#saha) · [İmza](#imza) · [Kapanış](#kapanis) · [Atölye](#atolye) · [Bakım](#bakim) · [Servis ağı](#ag) · [Bağlantı](#baglanti) · [Lisans](#lisans)

*Şirketler, kişiler, kayıt numaraları ve miktarlar örnektir.*

<a id="emir"></a>

## Bu arıza için birinin gitmesi gerekiyor mu? Kim gidecek?

[Destek Masası](destek-masasi.md) müşteriyle görüşmeyi, hizmet seviyesini ve **#2184** talebini yönetir. Yerinde müdahale gerektiğinde temsilci bu talep üzerinden **SE-36** servis iş emrini açar. Bağlantı kesilip aynı istek tekrar gelirse mevcut servis iş emri bulunur. Destek temsilcisi sonucu talebinden izler.

| Kayıt | Hangi soruyu yanıtlar? |
|---|---|
| Servis iş emri | Müşteri hangi sonucu bekliyor? Ön tanı, gerekli beceri, garanti değerlendirmesi ve teknik sonuç nedir? |
| Ziyaret | Kim, ne zaman gidecek? Yolda ve sahada ne kadar zaman geçti? Müdahale yapılamadıysa nedeni neydi? |
| Saha kanıtı | Hangi ölçümler yapıldı, hangi parça değişti, müşteri raporun hangi sürümünü imzaladı? |

İlk ziyarette arıza tespit edilip ikinci ziyarette parça değiştirilebilir. İki ziyaret de SE-36’da kalır. Aynı ziyarete birden çok teknisyen katılabilir. [MRP’deki üretim iş emri](mrp.md) ise atölyede bir ürünün nasıl üretileceğini izler.

**Destek Masası kullanmıyorsanız** telefon, form veya doğrudan cihaz kabulüyle servis başlatabilirsiniz. İki uygulama birlikte çalışıyorsa müşteri iletişimini Destek Masası yürütür. Yalnız Servis Yönetimi kullanıyorsanız randevu ve durum iletileri [Bildirim](bildirim.md) ve [İletişim Merkezi](iletisim.md) üzerinden gider. Aynı ziyaret için müşteriye iki mesaj gönderilmez.

### Teknisyen bu ziyarette işi bitirebilir mi?

<img src="gorseller/servis-hazirlik.svg" width="800" alt="Parça ayrılmış, teknisyen uygun ve garanti dayanağı bulunmuş. Ekin Bayi çarşamba sabahı için henüz teyit vermemiş.">

Planlamacı parça rezervini, teknisyenin beceri ve belge uygunluğunu, garanti dayanağını ve müşterinin kabul edebileceği saatleri kontrol eder. Eksik bilgi açıkça işaretlenir. Acil bir işte eksikle yola çıkılması gerekiyorsa planlamacı gerekçeyi yazar. Karar denetim kaydına girer.

Beceri, bölge ve araç profili Servis Yönetimi’nde, rol [Yönetim Merkezi’nde](yonetim.md) tutulur. Yetki belgesi [HR’daki özlük kaydından](hr.md#ozluk), eğitim kanıtı [LMS’ten](lms.md#kanit) kontrol edilir. Bu uygulamalar yoksa Servis Yönetimi belge referansını tutar. İzin takviminden yalnız müsaitlik bilgisi gelir.

[Otomasyon hizmeti](../platform/hizmetler.md) kategoriye göre atama kurallarını uygular. Planlama ajanı takvim önerir, randevuyu planlamacı kesinleştirir. Teknisyenin o saatte eğitimde veya izinde olup olmadığı [ortak takvimden](../platform/hizmetler.md#takvim) görünür, nedeni yazmaz. Randevular [AI Calendar’da](ai-calendar.md) da yer alır. İki planlamacı aynı teknisyeni aynı saate atayamaz. Bayi çarşamba sabahını teyit ettiğinde randevu hatırlatması bilgilendirme olarak gider. Şablona kampanya eklenirse tanıtım izni ve kayıt kontrolleri devreye girer.

<a id="garanti"></a>

## Bu sandalye garantide mi?

<img src="gorseller/servis-garanti.svg" width="800" alt="Teslim kaydından başlayan çizgide önceki tamir süresinin garanti bitişine etkisi görülüyor. Seri numarası bilinmiyorsa durum incelemede kalıyor.">

[Kurulu cihaz kaydı](erp.md#kurulu-cihaz) ürünün seri numarasını, satışını, teslimini ve garanti başlangıcını bir araya getirir. Servis Yönetimi önceki onarımda geçen süreyi [ülke paketinin](../platform/yerellestirme.md) ilgili kuralına göre garanti süresine ekler. Değerlendirme kullanılan kayıt ve kuralla birlikte saklanır.

Seri numarası okunamıyorsa geçici cihaz kaydıyla işe başlayabilirsiniz. Eşleşme doğrulanana kadar durum **İncelemede** kalır. Bayiye garanti sözü verilmez.

### Garanti dışındaysa müşteri fiyatı görmeden başlar mıyız?

Teknisyen arızayı belirler, ofis **Teklif hazırla** ile bedeli müşteriye sunar. İş “Müşteri onayı bekliyor” durumunda bekler. Müşteri kabul edince onarım sürer. Teklif Ticari Çekirdek’te hazırlanır, ERP edisyonu gerekmez.

<a id="saha"></a>

## Bodrum katta bağlantı yoksa ne olur?

Teknisyenin telefonuna yalnız o gün, o şirket ve kendisine verilen işler için gereken bilgiler iner. [Kontrol listesini](../platform/ortak-yetenekler.md#form) doldurur, fotoğraf çeker, kullanılan parçayı kaydeder ve imza alır. Uygulamayı kapatıp açtığında taslağı kaldığı yerden sürdürür. Aynı adreste başka bir cihazın da arızalı olduğunu görürse **Yeni arıza bildir** der; planlamacıya taslak düşer.

<img src="gorseller/servis-telefon.svg" width="800" alt="SE-36 formu eşitlendi. Fotoğraf hâlâ yükleniyor. Takılan menteşenin stok hareketi teyit bekliyor.">

Bağlantı geri geldiğinde formun, fotoğrafın ve parça kaydının durumunu ayrı ayrı görürsünüz. Aynı seri numaralı parçayı iki teknisyen çevrimdışı kullanılmış gösterirse Ticari Çekirdek en fazla bir hareketi kesinleştirir. Çakışan kayıt incelemeye gider.

### Araçtaki parçalar nereye gitti?

<img src="gorseller/servis-parca.svg" width="800" alt="İki yeni menteşe yüklendi. Biri takıldı, biri depoya döndü. Müşteriden sökülen arızalı menteşe garanti iadesine ayrıldı. Araçta yeni menteşe kalmadı.">

Araç deposuna yüklenen iki yeni menteşeden biri M2’ye takıldı, diğeri kullanılmadan depoya döndü. Müşterinin sandalyesinden sökülen arızalı menteşe ayrı izlenir. Teknisyen parçayı emanet, garanti iadesi veya hurda olarak işaretler. **Çevrimdışı sarf geçicidir.** Rezervi ve kesin stok hareketini Ticari Çekirdek yönetir.

<a id="imza"></a>

## Müşteri neyi imzaladı?

<img src="gorseller/servis-imza.svg" width="800" alt="Bayi raporun ikinci sürümündeki menteşe değişimini imzaladı. Üçüncü sürüme eklenen vida için ayrıca onay gerekiyor.">

Teknisyen raporu imzalattıktan sonra kullandığı bir vidayı kayda ekledi. Yeni satır üçüncü sürüme girdi. Bayinin imzası ikinci sürümde kaldı. Bayi hangi farkı onaylaması gerektiğini görür.

[Çıktı Merkezi](cikti.md) servis fişini ilgili ülke paketindeki zorunlu alanlarla oluşturur. Müşteri elektronik teslimi seçerse onayının kanıtı saklanır. Kâğıt isterse fişi basabilirsiniz.

### Asistan rapora ne yazabilir?

[AI Asistan](../platform/ai-asistan.md) teknisyenin notlarından, kontrol listesinden ve fotoğraf açıklamalarından taslak hazırlar. Her cümleden kaynağına dönebilirsiniz. İç maliyetler ve başka müşterilerin bilgileri rapora girmez. Teknisyen metni düzenler ve imzaya sunar.

Asistan parça önerebilir ve önceki onarımlardan kaynaklarıyla birlikte adım adım bir rehber çıkarabilir. Garanti reddi, ilave ücret, randevu, sarf ve fatura üzerinde son karar yetkili kişidedir. Ajan kendi önerisini onaylayamaz. İşlem Zinciri öneriyi ve kararı ayrı gösterir.

<a id="kapanis"></a>

## İşi bitirdik. Faturası kesildi mi?

<img src="gorseller/servis-kapanis.svg" width="800" alt="SE-36 teknik olarak tamamlandı. Bayi son raporu kabul etti. ERP’de garanti kapsamında sıfır tutarlı fatura var, tahsilat yok. Destek talebi çözüm doğrulaması bekliyor.">

SE-36’da teknik işlem bitti ve bayi ek satırı da kabul etti. Bu örnekte ERP garanti kapsamında sıfır tutarlı fatura düzenledi. Tahsil edilecek tutar yok. Ücretli bir işte Servis Yönetimi faturaya aday satırları iletir. Servis Yönetimi’nin ayrı bir fatura modülü yoktur; faturayı ve e-belgeyi ERP’nin faturalama yeteneği düzenler. Tekil pakette bu yeteneğin yalnız servis işine ait bölümü açılır. Cari hesap her iki durumda Ticari Çekirdek’tedir.

Tahsilat yetkisi olan teknisyen ücretli işin bedelini kapıda alabilir ve yöntemini seçer. Kartla ödeyecek müşteriye [ödeme bağlantısı](../platform/ortak-yetenekler.md#odeme) gönderebilir. Bağlantı yokken doğrulanmamış kart ödemesi “alındı” görünmez.

**#2184 hâlâ açık.** Bayi raporu imzalayarak yapılan müdahaleyi kabul eder. Destek temsilcisi ayrıca sandalyenin artık sorunsuz kapandığını bayiden doğrular ve talebi kapatır. Müşteriye hangi aşamada “Tamamlandı” deneceğini şirket ve sözleşme koşulları belirler. İşletmeye özgü alt durumları ortak durumlara bağlayabilirsiniz.

### Aynı arıza başka bayilerde de yaşandı mı?

Şikâyeti “Menteşe sıkışıyor”, çözümü “Menteşe değiştirildi” olarak ayrı listelerden seçersiniz. Aynı ay üç bayide aynı lottan parçalar arızalandığında sistem şikâyet, çözüm, seri ve lot kayıtlarını karşılaştırır. Kaç kayıt incelendiğini görürsünüz. Eşik aşılırsa üretim ekibine veya [Meridian’a](meridian.md) inceleme önerir. Asistan olası nedeni **Tahmin** olarak işaretler.

Çözüm süresi ve ikinci kez gidilen işler [Raporlar ve Analiz](../platform/raporlar-ve-analiz.md) ekranında dönemlere göre karşılaştırılır.

<a id="atolye"></a>

## Cihazı müşteri getirirse veya kargoyla gönderirse

<img src="gorseller/servis-atolye.svg" width="800" alt="Gelen kargo ve dönüş gönderisi Lojistik’te, teslim alma belgesi ve onarım Servis Yönetimi’nde. Mal grubu eşleşmesi eksik olduğunda tamir süresi belirsiz.">

Atölye cihazı teslim aldığında belge düzenler. [Lojistik](lojistik.md) gidiş ve dönüş gönderilerini izler. Servis Yönetimi aynı cihazın onarım geçmişini ve yapılacak işlemleri gösterir.

Ülke paketinde mal grubuna karşılık gelen azami tamir süresi varsa sayaç dolmadan sorumluya uyarı gider. Kural muadil ürün tahsisi gerektiriyorsa [İşlerim’de](../platform/islerim.md) görev açılır. Mal grubu eşleşmiyorsa sayaç **Belirsiz** gösterir. Sayaç süre takibine yardımcı olur, hukuki yorum yapmaz.

<a id="bakim"></a>

## Bakım sözleşmesindeki ziyaretlerle ek işleri nasıl ayırırım?

Kuzey Güç’ün jeneratör bakım sözleşmesinde hangi ziyaretlerin ve parçaların fiyata dahil olduğu satış sözleşmesinde kayıtlıdır. Servis Yönetimi bu kapsamı okur, periyodik plandan servis iş emirlerini üretir ve kullanılan hakları sayar.

<img src="gorseller/servis-bakim.svg" width="800" alt="Kuzey Güç dört ziyaret hakkından üçünü kullandı. Filtre değişimi dahil. Ek akü değişimi ayrı bir fatura adayı olarak ERP’ye gidiyor.">

Dönemsel fatura da aynı faturalama yeteneğiyle düzenlenir. Kapsama dahil bakım için ikinci bir bedel oluşmaz. Gerekiyorsa sıfır tutarlı satır gösterilir. Müşterinin istediği ek akü değişimi ayrı bir satırda değerlendirilir.

<a id="ag"></a>

## İnşaat A.Ş.’nin işine Mobilya ekibinden kim gitti?

<img src="gorseller/servis-sirket.svg" width="800" alt="Mobilya A.Ş. teknisyeni Emre, İnşaat A.Ş.’nin şantiyesine atanıyor. Servis iş emri İnşaat A.Ş.’de kalıyor. İç hizmet bedeli adayı ERP’ye gidiyor.">

Emre Döşemealtı şantiyesine gittiğinde servis iş emri hizmeti alan İnşaat A.Ş.’de kalır. Telefonda yalnız işin adresi, arıza ve izinli cihaz geçmişi açılır. Aynı araçta iki şirketin parçaları olsa da yalnız İnşaat A.Ş.’ye ait parçalar kullanılabilir görünür. İç hizmet bedeli adayı ERP’de şirketler arası eşleşmeye gider. Grup raporunda iç hizmet ve dış gelir ayrı gösterilir.

### Yetkili servislerim ve bayim neyi görür?

<img src="gorseller/servis-erisim.svg" width="800" alt="Örnek paylaşımda üretici iç maliyeti görür. Yetkili servis atanan müdahaleyi görür. Bayi randevuya ve kendisine açılan rapora erişir.">

Üretici veya ithalatçı, yetkili servisleri ve alt servisleri dış kuruluş olarak tanımlar. Teknisyen [Rebirth Hesabı](hesap.md) ile kuruluşu adına girer. [B2B](b2b.md#erisim) ve [WORK](work.md#saha) ile aynı [dış taraf erişimi](yonetim.md#dis-taraf) kullanılır. Her katılımcı yalnız görevi için paylaşılan alanlara ulaşır. Rol atayan yöneticiye servis iş emrinin içeriği, müşteri adresi veya fotoğraflar kendiliğinden açılmaz.

Garanti talebini, işçilik geri ödemesini ve parça iadesini aynı servis iş emrinden izlersiniz. Servis listesinin güncelliğini ve belge yenileme tarihlerini görürsünüz. Resmî kayıt işlemlerini üretici yapar, Servis Yönetimi hatırlatır.

<a id="baglanti"></a>

## Sahadan hangi bilgiler gelir?

Konum yalnız iş sırasında “Yola çıktım”, “Vardım” ve “Bitirdim” adımlarında alınır. Sürekli takip, mesai dışında konum kaydı veya konumdan performans puanı üretimi yoktur.

Fotoğrafın amacı, kimlerin görebileceği ve saklama süresi şirket politikasında belirlenir. Müşteri onayı ve şirket izni olmadan fotoğraf dış modele gönderilmez. Saklama süresi sonunda fotoğrafı [ortak dosya hizmeti](../platform/dosya-hizmeti.md) insan onayıyla imha eder. İşlem Zinciri’nde olay kaydı kalır, fotoğrafın içeriği kalmaz.

Telefon kaybolursa yetkili güvenlik sorumlusu cihazdaki şirketleri, servis iş emri ve fotoğraf sayılarını, kayıtlı adresleri yetkisi kapsamında inceleyebilir. Erişimi kaldırılan telefon yeniden bağlandığında yeni veri alamaz. Bekleyen değişiklikler incelemeye düşer.

Asıl kayıtlar müşteri düğümünde kalır. Bağlı profilde şirket izin verirse düğüm şifreli iş paketini Rebirth yayın ortamına bırakır ve teknisyenin kayıtlarını kendisi çeker. Düğüme dışarıdan bağlantı açılmaz.

| İşlem | Bağlı | Kısıtlı | Kapalı ağ |
|---|---|---|---|
| Ofiste planlama, servis iş emri, rapor ve fiş | Var | Var | Var |
| Teknisyen erişimi | Yayın ortamı, kurum ağı veya şirket VPN’i | Kurum ağı veya şirket VPN’i | Kurum içinde eşitleme |
| Çevrimdışı çalışma | Var | Var | Var |
| Randevu ve yola çıkış iletisi | İletişim Merkezi üzerinden | Otomatik ileti yok, ofis arar | Otomatik ileti yok, ofis arar |
| Harita ve rota | Entegrasyon Merkezi üzerinden | Adres metni | Adres metni |
| Yetkili servis ve dış kuruluş erişimi | Yayın ortamında | Yok | Yok |
| Yapay zekâ | Şirket izniyle | Varsa yerel model | Varsa yerel model |

Kapalı ağda yerel model yoksa asistan görünmez. Servis işlemleri devam eder.

<a id="lisans"></a>

## Kendi ekibimle dış servisleri nasıl lisanslarım?

Servis Yönetimi Rebirth Ticari Çekirdek üzerinde çalışır. Tekil paketle ihtiyaç duyduğunuz çekirdek yetenekleri birlikte alırsınız. Başka bir ERP kullanıyorsanız [Entegrasyon Merkezi](entegrasyon.md) üzerinden bağlar, her alan için hangi kaynağın esas alınacağını belirlersiniz.

<img src="gorseller/servis-lisans.svg" width="800" alt="Şirket teknisyenleri ve dış servis teknisyenleri iki ayrı kapasitede izleniyor. Planlamacı, servis müdürü ve depo sorumlusu adlandırılmış kullanıcılar.">

[Şirket teknisyenleri ve dış teknisyenler](../platform/lisans-sistemi.md#teknisyen) ayrı kapasite hakları kullanır. Yetkili servis ve alt servis ekipleri dış teknisyen kapasitesinde sayılır. Planlamacı, servis müdürü ve depo sorumlusu adlandırılmış kullanıcıdır.

Lisans bittiğinde yeni servis iş emri açılamaz. Yetkili kişiler mevcut kayıtları okuyabilir ve dışa aktarabilir. Bir şirket gruptan ayrılırken yeni atamalar durur. Açık işler, ziyaretler, rezervler, faturaya aday satırlar ve telefonlarda bekleyen işlemler birlikte listelenir.

[Ürün haritası](../README.md) · [Destek Masası](destek-masasi.md) · [ERP](erp.md) · [Lojistik](lojistik.md)
