# Rebirth MRP / Üretim

**“Ekin Bayi 120 sandalye istiyor. 23 Aralık’a yetişir mi?”**

Satış temsilcisi sipariş taslağında tarihi soruyor. Antalya tesisinde montaj hattı salı günü boş. Ama önce ayak profilinin depoya girmesi ve boyaya gönderilen gövdelerin geri gelmesi gerekiyor. Rebirth MRP, önerdiği tarihle birlikte o tarihin hangi koşullara bağlı olduğunu gösteriyor.

<img src="gorseller/mrp-tarih.svg" width="800" alt="Ekin Bayi için 120 adet M2 sipariş taslağı. Profil 18 Aralık’ta gelir, boyalı gövdeler 21 Aralık’ta döner ve montaj 22 Aralık’ta yapılırsa önerilen teslim 23 Aralık.">

Rebirth MRP ile neyi, ne kadar, hangi malzemeyle ve hangi hatta üreteceğinizi planlarsınız. Planlamacı geniş ekranda bir makine durduğunda hangi siparişlerin gecikeceğini görür. Usta istasyonda önündeki işi açar, adedi ve fireyi bildirir. İş bittiğinde gerçekleşen süreyi, tüketimi ve maliyeti ilk planla karşılaştırırsınız.

23 Aralık 2026 · [Rebirth Business](../README.md) · [Planlama](#plan) · [Reçete](#recete) · [Atölye](#atolye) · [Maliyet](#maliyet) · [Şirket ve bağlantı](#sirket)

*Mobilya A.Ş., siparişler, tarihler, maliyetler ve fire sınırları örnektir.*

<a id="plan"></a>

## Bayiye sözü vermeden önce

Satış veya [bayi siparişi](b2b.md) taslağındaki **23 Aralık** tarihinin yanında **Tahmin** yazar. Dayanakları açtığınızda malzemenin beklenen girişini, fason süresini ve montaj için ayrılabilecek ilk boşluğu görürsünüz. Teslim sözünü satış temsilcisi [siparişte](erp.md#belge-akisi) verir.

### Ayak profili üç gün gecikirse

Tedarikçi 18 Aralık’taki teslimatı 21 Aralık’a çekiyor. Profil satırını açtığınızda üç üretim iş emrinin, iki siparişin ve iki müşterinin aynı malzemeyi beklediğini görürsünüz. Ekin Bayi’nin kesim ve montaj işleri aynı siparişe bağlı. Diğer kesim işi Deniz Otelcilik için.

<img src="gorseller/mrp-etki.svg" width="800" alt="Ayak profili İE-41 ve İE-42 üzerinden Ekin Bayi’ye, İE-56 üzerinden Deniz Otelcilik’e bağlanıyor. Öncelik değişirse ikinci sipariş iki gün gecikiyor.">

**“Eldeki profili önce Ekin Bayi’ye verirsem?”** Önceliği taslakta değiştirin. Deniz Otelcilik’in teslimi iki gün kayıyor. Henüz atölyede iş sırası değişmedi. Malzemeyi başka bir işe ayırmadan önce hangi müşteriye yeniden tarih vermeniz gerekeceğini biliyorsunuz.

[AI Asistan](../platform/ai-asistan.md) gecikmenin nedenini bu kayıtlardan açıklar. Alternatif planı ve bayiye gönderilecek gecikme mesajını taslak olarak hazırlayabilir. Tarih, kapasite ve maliyet hesaplarını MRP yapar. Ajan kendi planını yayımlayamaz. Dışarıya gidecek mesaj başlangıçta yetkili kişinin [İletişim Merkezi’ndeki](iletisim.md) onayını bekler.

### Kesime şimdi başlayabilir miyiz?

Her üretim iş emrinde ve sipariş satırında tek bir hazırlık durumu görürsünüz. İE-41’de **Malzeme bekliyor** yazıyor. Kesim için 240 metre profil gerekiyor, 180 metresi kullanılabilir. İki kesim diski de eksik. Bağlantı parçalarının tamamı hazır.

<img src="gorseller/mrp-hazir.svg" width="800" alt="İE-41 için 60 metre profil ve iki kesim diski eksik. Satın alma talebi hazırlama, ikameyi inceleme ve işi bölme seçenekleri.">

Eksik miktarın ne kadarının yolda olduğunu inceleyin. Reçetedeki alternatif bileşene geçebilir, işi bölebilir veya karşılanmayan miktar için satın alma talebi hazırlayabilirsiniz.

Gece çalışan hesap, reçeteyi [kullanılabilir stok ve beklenen hareketlerle](erp.md#stok) karşılaştırır. Ekin Bayi için iki iş emri ve bir satın alma ihtiyacı önerir. **Tedarik masasında** ihtiyacın kaynağı **Üretim ihtiyacı** olarak görünür. ERP edisyonunuz yoksa aynı liste Ticari Çekirdek ekranında açılır. Satın almacı ilgili iş emrini buradan açar. Satın alma onayını yetkili kişi verir. Hesabı gün içinde kendiniz de çalıştırabilirsiniz; sonuç yine öneridir.

### Hat durduğunda iki planı yan yana açın

Salı sabahı Montaj 1 arızalandı. Planlamacı, İE-42 numaralı üretim iş emrini Montaj 2’ye taşıyor. Aynı gün üretimi bitirmek için fazla çalışma gerekiyor. Çizelgenin solunda atölyeye verilmiş plan, sağında değişikliğin etkisi var.

<img src="gorseller/mrp-plan.svg" width="840" alt="İş merkezi ve gün bazında iki çizelge. 22 Aralık’ta Montaj 1 arızalı. İE-42 alternatif planda Montaj 2’ye ve fazla çalışmaya taşınıyor.">

MRP her iş merkezinde vardiya takvimine göre gerçekten kullanılabilir süreyi dikkate alır. İş emrindeki işçilik süresi üretim ve maliyet hesabında kullanılır. Çalışanın [puantajı ve fazla çalışma onayı](hr.md#puantaj) HR’da ayrı tutulur. Arızalı veya güvenlik nedeniyle durdurulmuş makineyi kapasiteden çıkarır ve nedenini gösterir. Taslakta hangi siparişin kaydığını, hangi satın almanın öne çekilmesi gerektiğini ve hangi işler için ek süre gerektiğini incelersiniz.

Planı ve fazla çalışma talebini vardiya amirine iletirsiniz. Kararı insan verir. MRP fazla çalışmayı talep eder; [HR](hr.md#puantaj) onaylar ve puantaja yazar. **Yetkili kişi yeni planı yayımlayana kadar atölyede son yayımlanan plan görünür.** Durdurulmuş makine bu sırada kapasiteye geri dönmez. Plan, fazla çalışma, sapma ve fire kararları ortak [Karar ve Onay](../platform/karar-ve-onay.md) ekranında izlenir.

MRP’de İE-41 bir **üretim iş emridir**. Bir müşterinin ürününe müdahale gerektiğinde [Servis Yönetimi](servis-yonetimi.md#emir) ayrı bir servis iş emri açar. SE-36 gibi servis kayıtları üretim planına iş emri olarak eklenmez.

<a id="recete"></a>

## Siparişten üretim reçetesine

Tek kişilik atölyede bir reçete hazırlayıp üretim iş emri açabilir ve **Üretildi** kaydıyla başlayabilirsiniz. İhtiyaç duydukça operasyon sırasını, iş merkezlerini, kapasiteyi, fason adımlarını ve lot veya seri takibini devreye alırsınız.

### “Aynı koltuk olsun, ama 210 santim ve adaçayı yeşili”

Satış temsilcisi koltuğun ölçüsünü, kumaşını ve rengini sipariş satırında seçiyor. Planlamacı bu seçimleri yeniden girmiyor. MRP, tanımladığınız kurallarla o satıra özel reçeteyi çıkarıyor. Ölçü iskelet ve kesim ölçülerini, kumaş ve renk ise depodan istenecek varyantı belirliyor.

<img src="gorseller/mrp-koltuk.svg" width="800" alt="210 santimlik adaçayı yeşili keten koltuğun sipariş seçimleri iskelet, döşeme ve kumaş varyantı satırlarına bağlanıyor.">

[ERP](erp.md) ürün kartını, varyantı, birimi, set ve kitleri ve ürünün üretilip üretilmediğini yönetir. MRP’de çok seviyeli reçeteyi açıp mamulden yarı mamule, oradan bileşenlere inersiniz. Operasyon sırasını, iş merkezini, fire oranını ve hangi parçanın yerine ne kullanabileceğinizi burada belirlersiniz.

### Çizimi yeniledik. Başlamış işler de değişir mi?

<img src="gorseller/mrp-surum.svg" width="800" alt="19 Aralık’taki reçete değişikliğinden önce başlayan İE-31 sürüm 1 ve çizim A ile sürüyor. Yeni İE-32 sürüm 2 ve çizim B ile açılıyor.">

İE-31 başladığında kullanılan reçete ve çizim korunur. Yeni üretim iş emri İE-32 güncel sürümle açılır. Kalan üretimi yeni sürüme geçirmek isterseniz planlamacı bu kararı ayrıca verir. Karar denetim kaydında görünür.

Teknik çizimleri ve montaj talimatlarını [ortak dosya hizmeti](../platform/dosya-hizmeti.md) üzerinden bağlarsınız. Kesinleşmiş iş emrini aylar sonra açtığınızda ustanın o gün kullandığı sürümü görürsünüz.

### Hesaplamadan önce hangi bilgiler eksik?

Kurulum doğrulayıcısı, teslim süresi tanımlanmamış ürünleri, reçetesi bulunmayan üretim kalemlerini ve planın dışında kalan depoları listeler. Bir satırı açıp dayanağını kontrol edebilirsiniz. Eksik bilgi bir siparişi etkiliyorsa tarih önerisinin yanında da görünür.

<img src="gorseller/mrp-kontrol.svg" width="800" alt="Üç üründe tedarik süresi tanımsız. Bir üründe reçete eksik ve bir depo plan dışında. Sorunun kaynağına geçiş bağlantıları var.">

<a id="atolye"></a>

## Atölyede ustanın önünde tek iş var

İstasyon 04’te usta kartını okutup İE-42 numaralı üretim iş emrini açıyor. **Başlat** dediğinde sayaç çalışıyor. Bir süre sonra ekranda 120 sandalyenin 84’ünün tamamlandığını görüyor. İş sürerken adet ve fireyi bildiriyor. Durduğunda **Duraklat** ile nedeni kaydediyor. Son parçayı tamamladığında **Bitir** ile operasyonu kapatıyor.

<img src="gorseller/mrp-atolye.svg" width="800" alt="Montaj 2 tabletinde 84 bölü 120 sayacı ve büyük işlem düğmeleri. Bağlantı kesilince son üç bildirim cihazda bekliyor.">

### Atölyenin ağ bağlantısı yirmi dakika kesildi

Usta sırasıyla 4, 5 ve 3 adet bildirdi. Ekrandaki 84 adede bu 12 sandalye de dahil. Bağlantı dönünce bekleyen üç kayıt birer kez işlenir. Usta miktarları tekrar girmez. Yanlış bildirim varsa eski kayıt silinmeden düzeltme eklenir.

Operasyonda **Kabul**, **Ret** veya **Yeniden işleme** sonucunu kaydedersiniz. Reddedilen mamul [karantina](erp.md#stok) durumuna geçer ve kullanılabilir stoktan düşer; hurda kararında maliyet iş emrine yansır. MRP malzeme rezervasyonunu Ticari Çekirdek’ten ister. Tüketim, fire ve üretim girişi ortak stok defterine işlenir. Reçetedeki miktar **öneri** olarak gelir; kullanılan malzemeyi bildirmeden gerçek tüketim sayılmaz. Lot izliyorsanız hangi hammadde lotunun hangi mamule girdiğini iki yönde de bulursunuz. Lot ve seri numaraları üretim girişinde ortak stok kaydında atanır. İş emri föyünü, mamul ve yarı mamul etiketlerini [Çıktı Merkezi’nden](cikti.md) basarsınız.

### Paylaşılan tablet, kişiye ait işlem

Planlamacı [Rebirth Hesabı](hesap.md) ile oturum açar. Hesabı olmayan usta [Yönetim Merkezi’ndeki](yonetim.md) organizasyon kaydıyla, paylaşılan istasyonda kart veya PIN kullanarak bildirim yapar. Biyometrik giriş kullanılmaz. Her işlemde kişi ve cihaz ayrı kaydedilir. Cihazın tanınması kişiye yetki vermez.

Süre ve fireyi varsayılan olarak üretim iş emri ve operasyon üzerinden incelersiniz. Kişi bazlı raporları yalnızca ilgili role sahip çalışanlar açabilir. Hattın neden durduğunu iş merkezi bazında toplu görürsünüz.

### Boyaya 100 gövde gitti. İkisi nerede?

Fason boya, üretim iş emrindeki bir operasyondur. B-17 partisinin gidiş irsaliyesi 100 gövde gösteriyor. Dönüşte 98 adet teslim alınmış. İki gövdenin başına ne geldiği henüz bilinmiyor.

<img src="gorseller/mrp-fason.svg" width="800" alt="Antalya tesisinden fasoncuya 100 gövde gönderildi, 98 gövde geri geldi. İki adet için inceleme görevi açıldı.">

İş emrinden gidiş irsaliyesi taslağını açarsınız. Mülkiyet değişmez. Mal, şirketinizin fasoncu deposunda izlenir. e-İrsaliyeyi ERP ya da harici ERP’niz düzenler. Dönüş irsaliyesini ve fason işçilik alış faturasını aynı iş emrine bağlarsınız. İki adetlik fark [İşlerim’e](../platform/islerim.md) inceleme görevi olarak düşer. Sonuç netleşmeden fark fireye yazılmaz. Gönderim sonucu belirsiz bir e-belge tekrar gönderilmez.

<a id="maliyet"></a>

## Sandalye başına 150 TL fark nereden geldi?

İş emri kapandığında maliyet kartı gerçekleşen kayıtlardan dolar. Reçeteye göre planlanan tutarı yanına aldığınızda ilk madde maliyetinin değişmediğini görürsünüz. Sandalye başına direkt işçilik 100 TL, genel üretim gideri payı 50 TL artmış. Birim maliyet 5.850 TL’den 6.000 TL’ye çıkmış.

<img src="gorseller/mrp-maliyet.svg" width="800" alt="Birim maliyetin malzeme, işçilik ve genel üretim gideri payları karşılaştırılıyor. Profil kesimindeki 6 metre firenin 2 metresi şirket sınırını aşıyor.">

Genel üretim giderlerini şirketin seçtiği dağıtım anahtarına göre paylaştırırsınız. Örnekte üretim iş emrinin profil kesiminde şirketin normal kabul ettiği fire 4 metre. Gerçekleşen 6 metrenin sınırı aşan 2 metresi anormal fire olarak onaya gider.

**Maliyet ayrı yetki ister.** Operatörün adet bildirmesi veya planlamacının çizelgeyi değiştirmesi maliyet kartını açmaz. Yetkisi olmayan kullanıcıya yapay zekâ da kârlılık yorumu göstermez. MRP maliyet unsurlarını sağlar. Resmî stok değerlemesi ve muhasebe kaydı ERP’de ya da harici ERP’de yapılır.

<a id="sirket"></a>

## Rafta 100 ayak var. Neden 10 tane eksik?

Antalya tesisinde iki şirketin stoklarını görmeye yetkiliyseniz 100 sandalye ayağının kime ait olduğunu da görürsünüz. Mobilya A.Ş.’nin 90 ayak isteyen İE-77 üretim iş emri yalnız kendi şirketinin 80 ayağını kullanabilir.

<img src="gorseller/mrp-sirket.svg" width="800" alt="Aynı tesisteki 100 ayağın 80’i Mobilya A.Ş.’ye, 20’si Tasarım A.Ş.’ye ait. Mobilya A.Ş. için 10 adet açık kalıyor.">

Tasarım A.Ş.’nin 20 ayağı diğer şirket adına rezerve edilemez veya tüketilemez. Grup görünümü salt okunurdur. Şirketler arası siparişte iş emri yalnızca üretimi yapan şirkette açılır.

## Bağlantı profiline göre üretim

| İşlem | Bağlı | Kısıtlı | Kapalı ağ |
|---|---|---|---|
| Reçete, rota, üretim iş emri, plan, teslim tarihi provası ve maliyet | Var | Var | Var |
| Atölye bildirimi | Yerel ağda, kopmada kuyruk | Yerel ağda, kopmada kuyruk | Yerel ağda, kopmada kuyruk |
| Fason e-İrsaliyesi | ERP’nin e-belge bağlantısı | Müşteri e-belge akışını açtıysa | Yok |
| Bayiye veya fasoncuya dış ileti | İletişim Merkezi, insan onayıyla | Yok | Yok |
| Yapay zekâ | İzinli model | Yerel model varsa | Yerel model varsa |

Mevcut ERP’nizle çalışıyorsanız [Entegrasyon Merkezi](entegrasyon.md) dış verileri Rebirth modeline eşler. MRP planlama ve atölye işlemlerinde Rebirth Ticari Çekirdek’i kullanır.


<a id="edinim"></a>

**Nasıl edinilir?** Ayrı ürün hakkıyla edinilir ve gereken [Ticari Çekirdek](../platform/lisans-sistemi.md#edinim) yetenekleriyle gelir. Tam ERP değildir: fatura, muhasebe ve e-belge için ERP edisyonu ya da harici ERP bağlantısı gerekir.

**Hak sona ererse.** MRP hakkı sona erdiğinde yeni üretim iş emri açılmaz. Başlamış iş emrinin atölye bildirimi ve üretim girişi tamamlanabilir; kayıtlar okunabilir ve dışa aktarılabilir. Genel kural [Lisans Denetimi](../platform/lisans-denetimi.md)’ndedir.

[Ürün haritası](../README.md) · [ERP](erp.md) · [Lojistik](lojistik.md) · [Store](store.md)
