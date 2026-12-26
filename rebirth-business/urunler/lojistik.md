# Rebirth Lojistik

**“Tek palet geldi. Diğeri nerede?”**

Bayi telefonda. Depo 50 sandalye göndermiş, bayi 30 tane saymış. [Destek Masası’ndaki](destek-masasi.md) talebi açtığınızda ilk paleti Hakan Er’in saat 16.15’te teslim aldığını görürsünüz. Kalan 20 sandalye ikinci palette. Taşıyıcının son kaydı saat 14.40’ta aktarma merkezinden gelmiş.

<img src="gorseller/lojistik-koli.svg" width="800" alt="İlk paleti Hakan Er teslim aldı. İkinci palete ait son bildirim aktarma merkezinden. Güncel konumu henüz bilinmiyor.">

Rebirth Lojistik’te sipariş satırından palete ve kolinin içine, taşıyıcının son bildiriminden teslim alan kişinin imzasına kadar ilerleyebilirsiniz. Kendi aracınızla çıktığınız seferleri de aynı yerden izler, ay sonunda taşıyıcının faturasını ve size aktardığı tahsilatları gönderi gönderi kontrol edersiniz.

23 Aralık 2026 · [Rebirth Business](../README.md) · [Depo](#depo) · [Teslimat](#teslimat) · [Hesap kontrolü](#hesap) · [Şirket ve bağlantı](#ortam)

*Mobilya A.Ş. siparişleri, taşıyıcı teklifleri ve tutarlar örnektir.*

<a id="depo"></a>

## Depodan çıkan 50 sandalye

### Sipariş 100 adetti. Diğer 50 nerede?

[ERP’de siparişi](erp.md#belge-akisi) açtığınızda henüz sevk edilmeyen 50 sandalyeyi görürsünüz. Bayinin sorduğu 20 sandalye ise **ilk sevkiyatın** içinde. İki miktarı ayrı izlediğiniz için depoya kalan siparişi sorarken taşıyıcıya doğrudan K2’nin takip numarasını verebilirsiniz.

Sipariş için üretim gerekiyorsa [MRP’deki tarih önerisini](mrp.md#plan) satış ekibi değerlendirir. Lojistik’te sevkiyata bağlı kolileri ve taşıyıcının teslim tahminini izlersiniz.

Depo çalışanı Stok ve Depo ekranında ürünleri toplar, koliledikten sonra K1 ve K2 paletlerini okutur. Lojistik her paletteki kolileri ve içeriğini ilgili sevkiyat satırıyla eşleştirir.

<img src="gorseller/lojistik-sevk.svg" width="800" alt="İlk sevkiyat SV-01 ve irsaliye İR-01 aynı 50 adetle bağlantılı. K1’de 30, K2’de 20 adet var. Stoktan yalnızca 50 adet düşüyor.">

Siparişte **Sevk et** dediğinizde sevkiyat ve irsaliye ayrı kayıtlar olarak birbirine bağlanır. Stoktan 50 adet düşer. Etiket alırken veya kolileri araca yüklerken ikinci bir çıkış oluşmaz. Lokasyon, lot, seri ve rezervasyon Ticari Çekirdek’te kalır. e-İrsaliyeyi ERP ya da harici ERP’niz düzenler.

### Daha ucuz teklif varken neden B?

A’nın teklifi 60 TL daha düşük. B ise son 30 günde bu bölgede ortalama 0,9 gün daha hızlı teslim etmiş. Şirketinizin kuralı teslim hızına öncelik verdiği için Lojistik B’yi öneriyor. Karşılaştırmada geçmiş teslim sürelerini ve bu gönderi için **tahmin** edilen tarihi yan yana görürsünüz.

<img src="gorseller/lojistik-teklif.svg" width="800" alt="A 1.180 TL, B 1.240 TL, C 1.360 TL teklif verdi. B’nin bölge ortalaması 1,5 gün. Etiket için bağımsız onay gerekiyor.">

Etiket bedeli şirketin belirlediği sınır içindeyse sevkiyat sorumlusu işlemi tamamlar. Bu örnekte sınır aşıldığı için başka bir yetkiliden [bağımsız onay](../platform/karar-ve-onay.md#teyit) istenir. Teklif değişirse eski onayla etiket alınamaz. Etiketi [Çıktı Merkezi’nde](cikti.md) yazdırabilir, gerektiğinde Lojistik’ten iptal edebilirsiniz.

Kendi taşıyıcı anlaşmanızla çıkan kolilerle pazaryeri anlaşmasını kullananları aynı listede görürsünüz. Gönderiyi açtığınızda hangi anlaşmanın kullanıldığı bellidir. Pazaryerinin anlaşmalı etiketi [Orbit’in](orbit.md) pazaryeri bağlantısından gelir.

### Hangi kargo firmalarıyla çalışabilirim?

Türkiye’de Yurtiçi, Aras, Sürat ve PTT; yurt dışında DHL, FedEx, UPS ve Aramex gibi firmaları kendi sözleşmenizle bağlarsınız. [Ülkelere göre bütün liste](entegrasyon.md#saglayicilar)

### Bugün kargoya ne verdik?

Gün sonunda taşıyıcıya verilecek kolileri listeler, teslim listesini yazdırır, bağlantı destekliyorsa kurye çağırırsınız. “Liste hazır” ile “Taşıyıcı teslim aldı” ayrı durumlardır. Gönderi açmadan da kargo fiyatı hesaplayabilirsiniz; sonucun tahmin mi, taşıyıcının teklifi mi olduğu yazar.

### Mağazada satılıp depodan çıkan ürünler

[POS sepetinde](pos.md#satis) sandalyeleri mağazada teslim edip masa için **Sonra teslim** seçtiğinizde masa Ticari Çekirdek’te sipariş olur. Depo bu siparişi sevk ettiğinde masanın taşıma ve teslim kayıtlarını Lojistik’te izlersiniz.

<a id="teslimat"></a>

## K2’den haber geldi

### Son bildirimle şu anki konumu ayırın

Taşıyıcı paletleri teslim aldığında [İletişim Merkezi](iletisim.md) önceden yetkilendirdiğiniz şablonla takip bilgisini bayiye gönderir. K2 için 14.40’tan sonra bildirim gelmediyse temsilci “Hâlâ aktarma merkezinde” demek yerine **“Son okutma 14.40’ta, sonrasını henüz doğrulayamadık”** diyebilir.

Her olayın kaynağı ve güncelleme zamanı görünür. Yinelenen bildirim yeni hareket oluşturmaz. Gecikmiş bir aktarma kaydı, teslim edilen koliyi yeniden yolda göstermez.

**İstisna masası** hareketsiz, adresi hatalı, hasarlı veya teslim edilemeyen gönderileri sorumlu kişinin [İşlerim](../platform/islerim.md) listesine taşır. [AI Asistan](../platform/ai-asistan.md) “72 saattir hareket görmeyen 12 gönderinin 9’u aynı aktarma merkezinde” dediğinde bu dokuz kaydı açabilirsiniz. Müşteriye gidecek yorum içeren açıklama başlangıçta insan onayı bekler.

### Palet ulaştı, içindeki on sandalye geri döndü

Saat 17.25’te bayi K2’yi açıyor. On sandalyeyi kabul ediyor, hasarlı onunu geri çeviriyor. Artık ilk sevkiyatta **40 adet kabul edilmiş, 10 adet karar bekliyor**. Depoda sevk bekleyen diğer 50 adet hâlâ ayrı.

<img src="gorseller/lojistik-ret.svg" width="800" alt="K2’nin hasar fotoğrafı ve kabul edilen 10 adetle reddedilen 10 adet aynı tutanakta. Satışta yeniden sevk, iade ve kalanı kapatma seçenekleri var.">

Ret kaydı siparişi veya stoku değiştirmez. Yetkili kişi siparişte yeniden sevk, iade veya kalanı kapatma kararı verir; bekleyen kararlar satış ekibinin **Bekleyenler** listesinde durur. Reddedilen miktar faturalanmışsa ERP iade faturasını ve e-belge düzeltmesini önerir. Lojistik teslim fotoğrafını siparişe kanıt olarak bağlar. Yetkili kişi veya bu işlem için yetkilendirilmiş ajan kanıtı kabul edince teslim olayı kaydedilir. Faturalama süresi ilgili ülke paketine göre hesaplanır.

### Şoförün telefonunda bugünkü duraklar

Kendi aracınızla dağıtım yapıyorsanız [aracı](../platform/ortak-yetenekler.md#varlik), şoförü ve bayileri aynı seferde toplarsınız. Durakların adresi ve aradaki mesafe [ortak adres kaydından](../platform/ortak-yetenekler.md#adres) gelir. Sefer saatleri [ortak takvimde](../platform/hizmetler.md#takvim) şoförün gününü ayırır. Şoför önerilen sırayı değiştirebilir. Merkez Bayi’de imzayı alıp kurulumu işaretler. Kuzey Bayi’de kısmi teslimi fotoğrafla kaydeder. Batı Bayi’ye geçerken hangi durakta ne kaldığını telefonunda görür.

<img src="gorseller/lojistik-sefer.svg" width="800" alt="Şematik güzergâh ve şoförün telefonunda üç durak. İlkinde kurulum tamamlandı, ikincisinde kısmi teslim var, üçüncüsü sırada.">

Her durakta kabul ve ret miktarları ayrı kaydedilir. Seferin plaka ve şoför bilgileri irsaliyeye önerilir. İlgili ülke paketinin gerektirdiği taşıma bildirimleri sefer bilgilerinden hazırlanır.

### İade kolisi depoda. Ürün satışa hazır mı?

Müşteri iade istediğinde satış noktasında beyan edilen taşıyıcıyı ve ilgili ülke paketine göre masrafı kimin üstleneceğini görürsünüz. İade kodunu üretir, kolinin alınmasından depoya ulaşmasına kadar aynı kodla izlersiniz.

<img src="gorseller/lojistik-iade.svg" width="800" alt="Taşıyıcı B koliyi 14.10’da depoya teslim etti. Depoda mal kabulü bekleniyor, ürün henüz satışa açılmadı.">

Dönüş gönderisini deponun mal kabulüne bağlarsınız. Beklenen iadeler depo ekibinin **Bekleyenler** listesinde görünür. Taşıyıcının teslim kaydıyla depo kontrolü ayrı izlenir. Mal kabulü ve karantina Ticari Çekirdek’te, iade faturası ERP’de ya da harici ERP’dedir.

### Onarım için gönderilen cihaz nerede?

[Atölye servisine](servis-yonetimi.md#atolye) giden cihazın geliş ve dönüş kargolarını aynı servis iş emrine bağlayın. Lojistik her gönderinin taşıma durumunu ve teslim kanıtını gösterir. Teslim alma belgesi, onarım ve servis fişi Servis Yönetimi’nde kalır.

### Mağazanın iade süresini hangi kayıt başlatır?

[E-Ticaret siparişinde](e-ticaret.md#iade) son kolinin tüketiciye teslimiyle iade ürününün belirlenen taşıyıcıya teslimi iki ayrı olaydır. Lojistik her olayın zamanını ve kanıtını iletir. E-Ticaret ilgili ülke kuralına göre cayma ve geri ödeme sürelerini izler. Geri ödeme talimatı ERP Finans’ta yürür.

<a id="hesap"></a>

## Ay sonu hesabı

### Faturadaki 150 TL farkı üç koliye kadar izleyin

Beyan ettiğiniz desiyi taşıyıcının fatura satırıyla karşılaştırın. K-053’te 18 yerine 21 desi üzerinden ücret alınmış. Bu kolinin farkı 60 TL. Diğer iki satırı seçtiğinizde itiraz için gereken üç koli de taslağa eklenir.

<img src="gorseller/lojistik-fatura.svg" width="800" alt="K-041, K-053 ve K-078 için beklenen maliyetin üzerindeki 40, 60 ve 50 TL’lik farklar. İtiraz henüz gönderilmedi.">

Taslağı inceleyip göndermeye siz karar verirsiniz. Lojistik gönderi ve koli başına beklenen taşıma maliyetini hesaplar. Alış faturası, ödeme ve muhasebe kaydı ERP’de ya da harici ERP’de izlenir.

**Müşteriye ücretsiz kargo sunduğunuzda da** taşımanın şirketinize ne kadara mal olduğunu görürsünüz. Müşterinin ödeyeceği tutarı Ticari Çekirdek’in fiyat kuralları belirler. [Pazarlama ve Sadakat](pazarlama-sadakat.md) avantajı bu kurala bağlayarak duyurur.

### Kapıda tahsil edilen paranın tamamı geldi mi?

<img src="gorseller/lojistik-tahsilat.svg" width="800" alt="20 gönderide beklenen 40.000 TL’nin 39.200 TL’si aktarıldı. 800 TL incelemede.">

**Farkı oluşturan gönderileri aç** dediğinizde taşıyıcının dökümündeki her tutarı beklenen tahsilatla eşleştirirsiniz. Açıklanamayan 800 TL incelemede kalır. Sistem bu tutarı gider yazmaz. Tahsilatı ve ilgili açık kalemi ERP’de ya da harici ERP’nizde banka kanıtıyla kapatırsınız.

### Müşteriye verdiğimiz sözü ne kadar tuttuk?

Bir taşıyıcıyı seçip aynı bölgedeki bayilere zamanında ulaşan gönderilerin oranını, ortalama teslim süresini ve taşıma maliyetinin satışa oranını karşılaştırırsınız. Satış noktası veya bayi bazında geciken teslimlere inebilir, **Tahmin** etiketli tarihle doğrulanmış teslim zamanını yan yana görebilirsiniz.

<a id="ortam"></a>

## Aynı sözleşmeyle çalışan iki şirket

[Entegrasyon Merkezi’nde](entegrasyon.md) Mobilya A.Ş. sevkiyatları BG-01, Yazılım A.Ş. cihaz iadeleri BG-02 bağlantısını kullanır. Her ikisinde yetkiniz varsa iki şirketi aynı listede görürsünüz. Etiket alma, iptal ve toplu işlem için tek şirket seçersiniz.

<img src="gorseller/lojistik-sirket.svg" width="800" alt="BG-01 seçildiğinde etiket yalnız Mobilya A.Ş. adına alınır. Yazılım A.Ş. kapsam dışındadır.">

Yalnızca Mobilya A.Ş. yetkiniz varsa diğer şirketin gönderilerini, sayılarını veya takip numaralarını göremezsiniz. Yapay zekâ özetleri de aynı [şirket sınırına](../platform/sirket-yapisi-ve-calisma-baglami.md) uyar.

### İnternete kapalı depoda

Koli ve sefer kayıtlarını yerel ağda yönetebilir, saha kayıtlarını içeri aldığınızda ilgili sefere bağlayabilirsiniz. Dosyadan gelen son hareketin zamanı görünür kalır.



| İşlem | Bağlı | Kısıtlı | Kapalı ağ |
|---|---|---|---|
| Etiket ve takip | İzinli taşıyıcı bağlantısıyla canlı | Taşıyıcının kendi panelinden veya dosyadan aktarım | Dışarıda hazırlanan dosyanın yerel aktarımı |
| Teklif karşılaştırma | Canlı teklif | Yerel tarife | Yerel tarife |
| Koli, sefer, teslim kanıtı ve mutabakat | Kullanılabilir | Kullanılabilir | Yerel ağda kullanılabilir |
| Takip mesajı | İletişim Merkezi | Gönderilmez; taşıyıcının kendi takibi kullanılır | Yalnızca yerel ağ |
| Yapay zekâ | İzinli model | Yerel model varsa | Yerel model varsa |


### ERP’deki kargo işlemleriyle ilişki

ERP’de tek taşıyıcıdan etiket ve takip numarası alabilirsiniz. [Store](store.md) üzerinden edindiğiniz bağlantıyı ilgili şirket için yetkilendirirsiniz. Taşıyıcı karşılaştırmasını, koli takibini, seferleri, iade taşımasını, maliyeti ve mutabakatı Lojistik’te yönetirsiniz.

[Orbit](orbit.md) üzerinden gelen pazaryeri siparişleri ve [E-Ticaret](e-ticaret.md) siparişleri önce Rebirth Ticari Çekirdek’e kaydedilir. [B2B portalında](b2b.md#sevk) sipariş doğrudan Ticari Çekirdek’te oluşur. Bayi, parçalı sevklerde her gönderinin koli hareketlerini portalda ayrı ayrı izler. Harici ERP’nizden gelen bilgiler de Entegrasyon Merkezi üzerinden bu kayıtlara bağlanır. Lojistik yeni cari veya adres kartı açmaz. Çıkış anında kaynak belgeden aldığı adresi korur. Bayi taşınsa bile önceki gönderinin adresi değişmez.


<a id="edinim"></a>

**Nasıl edinilir?** Ayrı ürün hakkıyla edinilir ve gereken [Ticari Çekirdek](../platform/lisans-sistemi.md#edinim) yetenekleriyle gelir. Tam ERP değildir: fatura, muhasebe ve e-belge için ERP edisyonu ya da harici ERP bağlantısı gerekir.

**Hak sona ererse.** Lojistik hakkı sona erdiğinde yeni sefer ve taşıyıcı karşılaştırması açılmaz. Yoldaki gönderilerin takibi ve teslim kanıtı tamamlanır; ERP’deki tek taşıyıcılı sevk sürer. Genel kural [Lisans Denetimi](../platform/lisans-denetimi.md)’ndedir.

[Ürün haritası](../README.md) · [Rebirth ERP](erp.md) · [Rebirth Orbit](orbit.md) · [Rebirth Destek Masası](destek-masasi.md)
