# Rebirth ERP

**Her rakamın nasıl oluştuğunu görün. İşlemin izini sürün, aynı yerden harekete geçin.**

26 Aralık 2026 · [Rebirth Business](../README.md) · [Tezgâh](../platform/tezgah.md) · [Satıştan tahsilata](#belge-akisi) · [Dövizli işlemler](#doviz) · [Raporlama](#analiz)

Rebirth ERP, işletmenizin satıştan tahsilata ve satın almadan ödemeye uzanan işlerini aynı ticari kayıtlar üzerinden yürütmenizi sağlar. Bir bayi siparişinin ne kadarını teslim ettiğinizi, hangi satırları faturaladığınızı ve hangi alacakların açık kaldığını aynı işlemden izlersiniz. Ürün, fiyat, cari hesap, stok ve finans bilgilerine ihtiyaç duyduğunuz yerde ulaşır, genel muhasebe ve elektronik belge süreçlerini bu kayıtlarla birlikte yönetirsiniz.

**Rebirth Ticari Çekirdek ve edisyonlar.** Her kurumsal Rebirth kurulumunda [sistem çekirdeği](../platform/cekirdek.md) kimliği, şirket bağlamını ve işlem yetkisini doğrular. **Rebirth Ticari Çekirdek** cari hesap, ürün, stok, fiyat, stok tahsisi, teklif ve sipariş kaydını yönetir; ERP onun üzerinde çalışır ve fatura, muhasebe, finans ve e-belge yeteneklerini ekler. CMS’te açtığınız ürün kartını satış ekibi yeniden oluşturmaz. [ERP edisyonunuz](../platform/lisans-sistemi.md) hangi işlemleri hangi kapasiteyle kullanabileceğinizi belirler. İşiniz büyüdükçe mevcut kayıtlarınızla devam eder, yeni yetenekleri aynı kurulumda açarsınız.

*Mobilya A.Ş. ve M2 sandalye üzerinden anlatılan işlemler, tarihler ve tutarlar örnektir.*

## 01 · İşletmemin tamamını nasıl izlerim?

Tek başınıza çalışırken tekliften tahsilata kadar bütün adımları siz izlersiniz. İkinci bir depo açtığınızda stokları depo bazında takip eder, ekibiniz büyüdükçe satış, sevk ve tahsilat sorumluluklarını [Yönetim Merkezi’nde](yonetim.md) paylaştırırsınız. Birden fazla şirkette çalışıyorsanız ortak raporda sonuçları karşılaştırır, işlem için ilgili şirketin kaydına geçersiniz. Grup raporu şirketler arası işlemleri işaretler ve **Brüt toplam** ile **Grup içi arındırılmış** tutarı ayrı gösterir. Karşı kaydı eşleşmeyen şirketler arası belgeler ayrıca işaretlenir.

Bayi 100 adet M2 sandalye istiyor. Satış ekibi teslim tarihini belirlerken depodaki kullanılabilir miktarı, satın alma ekibi ise tedarikçiden beklenen ürünleri görür. Müşteriye kesilen fatura ile tedarikçiden gelen fatura kendi cari hesaplarında ilerler. İki yönde de tutardan belgeye, belgeden ilgili stok hareketine geçebilirsiniz.

<img src="gorseller/erp-01-harita.svg" width="840" alt="100 M2 için satış ve tedarik akışları. Bayi alacağı ve tedarikçi borcu kendi belgelerine bağlıdır.">

<a id="tezgah"></a>

## 02 · Müşteri telefondayken teklifimi kapatmadan ne yapabilirim?

Satış düzeninizde teklif, ürün rehberi, stok ve cari hesap yan yana açık. Komut paletinden bir kayıt veya işlem bulup açabilir, pencereleri yan yana dizebilir ve yarım bıraktığınız teklife dönebilirsiniz. Satın alma için farklı bir pencere düzeni kullanabilirsiniz.

[Tezgâh’ta](../platform/tezgah.md) teklifin üçüncü satırındayken **F2** ile ürün rehberini açın. Ceviz rengindeki M2’yi seçtiğinizde imleç aynı satırın miktar alanına döner. Barkod varyantı ve birimi belirliyorsa seçim tekrarlanmaz. Cari hesabı yan pencerede incelerken kısayollar odaktaki pencereyi izler. [5.000 faturanın dışa aktarımı](../platform/olay-ve-isleme-altyapisi.md) arka planda sürerken teklif üzerinde çalışabilirsiniz.

Uzun bir ürün listesinde yalnızca kullanılabilir stoğu olan varyantları süzün. Kod, renk ve miktar sütunlarını yan yana getirip bu görünümü kaydedin. Bir sonraki teklifte aynı düzeni açarak klavyeyle satırdan satıra ilerleyin.

<img src="gorseller/erp-02-tezgah.svg" width="1160" alt="Dört pencere yan yana. M2 ceviz seçimi teklifin üçüncü satırına döner. Cari hesapta 30.000 TL gecikmiş, stokta 80 adet kullanılabilir.">

## 03 · Bayiye yeni bir vadeli satış yapabilir miyim?

Cari kartta 120.000 TL açık alacağın yalnızca 30.000 TL’sinin vadesini geçtiğini görürsünüz. İlgili faturayı açıp ödeme sözlerini, tahsilatları ve kalan tutarı incelersiniz. Yeni siparişi değerlendirirken açık siparişleri, risk durumunu ve kredi limitini de hesaba katarsınız. Limit artışı isteyen kişi kendi talebini onaylayamaz. Talebi sizin adınıza bir ajan açsa da [bağımsız onay](../platform/karar-ve-onay.md#teyit) başka bir yetkiliye gider. Onaylanan **risk istisnası** belge, tutar tavanı ve geçerlilik süresi taşıyan bir kayıttır. Kapsamı içindeki kısmi sevkler ve faturalar yeniden onay istemez; tavanı veya süreyi aşan işlem yeni onay ister.

<img src="gorseller/erp-03-cari.svg" width="840" alt="120 bin TL açık alacağın 30 bini gecikmiş, 90 bininin vadesi gelmemiş. İki kalem ayrı ayrı açılabilir.">

<a id="fiyat"></a>

## 04 · Aynı sandalyenin bayi fiyatı nasıl oluştu?

M2 ailesinden ceviz varyantını seçtiğinizde o varyantın stok kodunu, birime bağlı barkodlarını ve geçerli fiyat listesini görürsünüz. Ürün kodu değişse bile geçmiş işlemler aynı ürüne bağlı kalır. **Fiyatın kaynağı** görünümü liste tutarını ve uygulanan indirimi ayrı gösterir. Her fiyat değişikliği kaydedilir. Yetkiniz ve şirketin belirlediği eşik izin veriyorsa değişiklik uygulanır. Diğer durumlarda [onaya gider](../platform/karar-ve-onay.md).

<img src="gorseller/erp-04-fiyat.svg" width="840" alt="Ceviz varyantının adet fiyatı 10.000 TL. Bayi listesi üzerinden uygulanan yüzde 20 indirimle net birim fiyat 8.000 TL.">

**Kampanya etkisi** analizinde fiyat kuralının dönem satışına etkisini, aynı kurala bağlı [Pazarlama ve Sadakat kampanyasında](pazarlama-sadakat.md#olcum) ise duyurunun kontrol grubuna kıyasla getirdiği ek satışı görürsünüz.

### Sitenin önceki fiyatını bulun

ERP Ürünler fiyat geçmişini satış noktası bazında tutar. [E-Ticaret](e-ticaret.md#fiyat) indirimi gösterirken ülke paketinin belirlediği dönemdeki en düşük site fiyatını kullanır. Fiziksel mağazanın fiyatı bu hesaba girmez.

### Bayinin gördüğü fiyatı siparişte bulun

[Ekin Bayi portaldan sipariş verdiğinde](b2b.md#fiyat) fiyat, uygunluk, risk ve ürünün portala atanmış olması yeniden kontrol edilir. Satış siparişi doğrudan Ticari Çekirdek’te oluşur; ERP’de sevk, fatura ve tahsilatla devam eder. Aynı gönderim yinelense de ikinci sipariş açılmaz. M2 satırındaki **koşul künyesi** o günkü listeyi, iskontoyu, geçerliliği ve varsa kur ile tarihini korur. Bugünkü listeyi kullanarak eski fiyatı yeniden hesaplamanız gerekmez.

<a id="stok"></a>

## 05 · Depoda 120 sandalye varken neden 80’i kullanılabilir?

**Bu rakam nasıl oluştu?** sorusunun yanıtı stok hareketlerinde ve rezervasyonlarda. Eldeki 120 sandalyenin 35’i önceden onaylanmış siparişlere, 5’i taslak transfere ayrılmıştır. Bu durumda 100 adetlik yeni siparişin 80’ini şimdi karşılayabilirsiniz. Tedarikçiden beklenen 50 adetle tahmini miktar, yeni siparişe stok ayırmadan önce 130’dur. Her kalemden ilgili siparişe, transfere veya depo hareketine geçersiniz.

<img src="gorseller/erp-05-stok.svg" width="840" alt="120 elde, 35 siparişe rezerve, 5 taslak transferde. Kullanılabilir 80 ve beklenen 50 ile tahmini miktar 130.">

**Gelen mal hangi siparişe ayrılır?** Mal kabulünde tahsis önizlemesi, gelen miktarın bekleyen siparişlere nasıl dağılacağını gösterir. Varsayılan sıra sipariş tarihidir; şirket önceliği değiştirebilir. Bayi bekleyen kalanı iptal edebilir. MRP’de üretilen mamul, üretimi doğuran siparişe ayrılır.

**Lot ve son kullanma tarihi.** Lotla izlenen üründe mal kabulünde ve üretim girişinde lot numarası, gerekiyorsa son kullanma tarihiyle kaydedilir. Ayırma ve sevkte varsayılan sıra önce bitecek lottur; şirket ürün bazında değiştirebilir. Tarihi geçen lot kullanılabilir stoktan düşer. Her sevk ve fatura satırı hangi lotun gittiğini taşır; bir üretici partisiyle ilgili soru geldiğinde lot kartından o lotun hangi müşterilere, hangi belgelerle gittiğini ve depoda ne kadar kaldığını görürsünüz. Satılan lotu geri çağırırken müşteri listesi buradan gelir.

**Karantina** ayrı bir stok durumudur. Kalite kontrolünde reddedilen veya incelemedeki ürün kullanılabilir stoktan düşer; karar sonrası kullanılabilir stoğa döner ya da hurdaya ayrılır ve maliyeti ilgili üretim iş emrine yansır.

Ürün kartında **Kullanıldığı yerler** ile parçanın bağlı olduğu [üretim reçetelerini](mrp.md#recete) görür, beklenen giriş ve çıkışlardan [üretim iş emrine](mrp.md#atolye), Tedarik masasındaki **Üretim ihtiyacı** satırından da ihtiyacı doğuran işe geçersiniz.

**Yeniden sipariş noktası** ERP’nin standart yeteneğidir; ayrı ürün gerektirmez. ERP’nin stok analizi, MRP’nin gece hesabı ve Rebirth Otomasyon akışları Tedarik masasına aynı mükerrerlik kuralıyla yazar: aynı ürün ve depo için açık bir talep varsa yenisi açılmaz, mevcut talep güncellenir.

<a id="kurulu-cihaz"></a>

### Satılan ürün servise geldiğinde

ERP, satış ve teslimle birlikte seri numarasını **kurulu cihaz** kaydına bağlar. Ürün, satış belgesi, teslim ve garanti başlangıcı bu kayıttan izlenir. [Servis Yönetimi](servis-yonetimi.md#garanti) garanti değerlendirmesini bu dayanakla yapar. Destek Masası ve Orbit aynı cihaz kaydını yetkileri kapsamında okur.

**Araç deposu** Ticari Çekirdek’teki stok yerlerinden biridir ve ilgili şirkete bağlıdır. Araca yükleme, parçayı takma, kullanılmayan parçanın dönüşü ve sökülen parçanın kabulü ayrı izlenir. Çevrimdışı sarf stok ve yetki kontrolünden geçince kesinleşir.

**Bakım sözleşmesinde** ticari koşulları, dahil ziyaretleri, parçaları ve dönemsel faturayı ERP yönetir. [Servis Yönetimi](servis-yonetimi.md#bakim) planı ve kullanılan hakları izler. Sözleşmeye dahil iş ikinci kez ücretlendirilmez. Ek işleri ERP’de inceleyip faturalandırırsınız.

<a id="belge-akisi"></a>

## 06 · 100 adetlik siparişin ne kadarı tamamlandı?

ERP’de hazırladığınız teklifi [CRM fırsatına](crm.md#ilk-temas) bağlar, cari kartındaki kısayoldan müşterinin açık fırsatlarına ve görüşmelerine dönersiniz.

**Belge Akışı** panelinde teklifi, siparişi, irsaliyeleri, faturaları ve iadeleri satır satır izlersiniz. Depo önce 50, sonra 30 sandalye gönderdi. İlk sevkiyatın tamamı, ikincisinin 15 adedi faturalandı. Müşteri faturalanmış ürünlerden 5’ini iade ettiğinde net faturalı miktar 60’a iner. Sevk bekleyen 20 adet ve fatura bekleyen 15 adet ayrı kalır.

<img src="gorseller/erp-06-akis.svg" width="840" alt="100 sipariş, 80 sevk, 65 fatura, 5 iade. İkinci sevkte 15 adet fatura, siparişte 20 adet sevk bekliyor. İlk faturada kısmi tahsilat var.">

Tekliften iadeye kadar aynı belge düzenleyicisini kullanırsınız. **Faturala** dediğinizde ikinci irsaliyeden kalan 15 adet gelir. Stok çıkışı irsaliyeyle yapılmışsa fatura ikinci kez çıkış oluşturmaz. Doğrudan satışta irsaliye yoksa çıkışı fatura kaydeder.

**Koliyi takip edin.** ERP’de tek taşıyıcıdan etiket ve takip numarası alabilirsiniz. [Rebirth Lojistik](lojistik.md) ile aynı sevkiyatın kolilerini ayrı izler, taşıyıcıları karşılaştırır, seferleri ve iade taşımasını yönetir, maliyet ve tahsilat farklarını incelersiniz. Sevkiyat ve irsaliye ERP’de ayrı ama bağlantılı kayıtlardır. Kolilerin teslimi yeni bir stok çıkışı oluşturmaz.

**Teslimde reddedilen faturalı miktar.** [Lojistik’te](lojistik.md) bayi faturalanmış sevkiyattan on sandalyeyi geri çevirirse ERP ret kararında iade faturasını ve e-belge düzeltmesini önerir. Yetkili kişi yeniden sevk, iade veya kalanı kapatma kararını verir.

**Tahsilata kadar izleyin.** İade ikinci faturadan düşülür. Bayi ilk faturanın bir bölümünü ödediğinde doğrulanmış tahsilatı o faturaya dağıtır, kalan alacağı aynı siparişten açarsınız. Tahsilat, sevk ve fatura bekleyen miktarları değiştirmez.

### Her ay kesilen faturayı yeniden mi yazarım?

Kira veya aidat gibi yinelenen faturada **Tekrarla** dersiniz. Bir kez kopyalar ya da her ay hazırlanacak bir taslak kurarsınız. Taslak size gelir, kendiliğinden kesinleşmez ve gönderilmez. Gider faturaları için de aynı yol vardır. Sözleşmeli müşteride dönem faturası sözleşmeden hazırlanır; aynı dönem için ikinci taslak açılmaz.

**Fiyat farkı ve vade farkı** iki ayrı işlemdir. İkisini de ilgili faturadan başlatırsınız. Hesap ve belge kuralları ülke paketinden gelir.

Müşteriniz faturayı kartla ödemek isterse faturadan **ödeme bağlantısı** gönderirsiniz. Ödeme doğrulanınca [aynı fatura](../platform/ortak-yetenekler.md#odeme) kapanmak üzere finansa düşer.

## 07 · Sipariş ettiğim, teslim aldığım ve faturalanan miktarlar aynı mı?

Satın alma talebinden tedarikçi tekliflerine geçer, fiyat ve teslim koşullarını karşılaştırarak siparişi oluşturursunuz. **Siparişin onaylanması tedarikçiye gönderildiği anlamına gelmez;** gönderim ayrı adımdır. Onaylanıp henüz gönderilmemiş sipariş, beklenen miktarda “sipariş gönderilmedi” notuyla görünür. M2 için beklenen 50 sandalyenin 48’i geldi, tedarikçi 50’sini faturaladı. **Eşleşme masası**, tanımlı toleransı aşan iki adetlik farkı sipariş, mal kabulü ve alış faturasıyla birlikte gösterir. Eksik teslimatı takip eder veya tedarikçiden düzeltme istersiniz.

<img src="gorseller/erp-07-eslesme.svg" width="840" alt="50 sipariş ve 50 fatura karşısında 48 kabul. İkinci kabulde 2 adet daha gelir. Eşleşmeden sonra ödeme açık borca bağlanır.">

**Ödemeye kadar izleyin.** Kalan iki sandalyeyi teslim aldığınızda ikinci mal kabulünü aynı siparişe bağlarsınız. Eşleşmeyi yenileyip farkın kapandığını görür, onaylanan alış faturasından tedarikçinin açık kalemine geçersiniz. Bankada doğrulanan ödemeyi bu kaleme bağlayarak borcu kapatırsınız.

**Tedarikçiye iade.** Mal kabulünde iki sandalyenin kusurlu olduğu anlaşılırsa iade irsaliyesini aynı siparişten açarsınız. Stok çıkışı irsaliyeyle yapılır. Tedarikçiden gelen alış iade belgesi tedarikçinin açık borcundan mahsup edilir. Dönüş gönderisini [Lojistik](lojistik.md) taşır.

## 08 · Bayi ödeme yaptığını söylüyor. Para geldi mi?

Bayi, vadesi geçen F-201 için 30.000 TL’lik dekont gönderiyor. Ödeme sözünü, dekontu ve doğrulanmış banka hareketini ayrı görürsünüz. **Kurumsal ödeme sözünün tek kaydı cari karttadır.** [AI Mail](ai-mail.md), [AI Contacts](ai-contacts.md), [Destek Masası](destek-masasi.md) ve [B2B](b2b.md) yazışmalarda bulduğu sözü aday olarak önerir, yetkili kişi cariye bağlar. Tahsilat ajanı yalnız bu kaydı okur. Kısmi tahsilatta sözün kalan tutarı açık kalır. Müşteri yeni tarih verirse söz yeniden yapılandırılır, önceki hâli geçmişte kalır. Tahsilat geri alınırsa söz yeniden açılır. Tahsilat açık kalemi kapattığında söz **Karşılandı** olur ve ondan türeyen sistem görevleri kapanır.

**Banka hesabı korumalı alandır.** Cari karttaki banka hesabını değiştirmek için [bağımsız onay](../platform/karar-ve-onay.md#teyit) gerekir. Değişiklik, önceden doğrulanmış ayrı bir kanaldan teyit edilir ve yeni hesaba ödeme şirketin belirlediği süre boyunca bekletilir. Bekleyen ödeme talimatlarının hedefi kendiliğinden değişmez; her talimat yeniden değerlendirilir. [AI Mail](ai-mail.md), [Destek Masası](destek-masasi.md) ve [B2B](b2b.md) yazışmada gördükleri hesap değişikliği isteği için yalnız uyarı üretir. Varsayılan olarak ajan, banka kanıtı bekleyen bir tahsilatla açık kalemi kapatamaz. Hareket doğrulandığında tahsilatı ilgili açık kaleme dağıtır, F-201’in kapandığını görürsünüz. M-318 numaralı muhasebe fişinden aynı banka hareketine geri dönebilirsiniz. Hatalı eşleşmeyi geri alıp doğru faturaya bağlayabilirsiniz. Nakit görünümünde beklenen girişlerle gerçekleşen hareketleri, kasa ve banka hesaplarını, çek ve senetleri birlikte izlersiniz.

<img src="gorseller/erp-08-finans.svg" width="840" alt="Bayi 30.000 TL gönderdiğini bildirir. Banka hareketi doğrulanınca ödeme F-201 ile eşleştirilir ve muhasebe izi açılır.">

Mağazanın [Rebirth POS gün sonu kayıtlarından](pos.md#gun-sonu) ERP Finans’a geçer, nakit kasasındaki farkı inceler ve kart cihazı tahsilatlarını bankaya yatan net tutarla eşleştirirsiniz.

**Sanal POS mutabakatı.** POS hesabını, kart ailesini, taksit ve komisyon oranlarını ERP Finans’ta tanımlarsınız. [Çevrimiçi mağazanın](e-ticaret.md#odeme) veya [B2B portalının](b2b.md#ekstre) ödeme referansından tahsilata, kesintiye ve bankaya geçen tutara ulaşırsınız. Aynı başarılı bildirim yeniden geldiğinde mevcut tahsilat bulunur.

## 09 · Fiş dengedeyken brüt kâr nasıl yanlış görünebilir?

Kasımda 12 adet M2’yi birim başına 8.000 TL’den sattınız. Net satış 96.000 TL, birim maliyet 6.000 TL. K-14 kuralı 72.000 TL’yi satış maliyeti yerine makine ve ekipman hesabına kaydetti. Fişte borç ve alacak eşit olsa da bu satışın brüt kârı **24.000 TL yerine 96.000 TL** görünüyor.

<img src="gorseller/erp-09-muhasebe.svg" width="840" alt="96.000 TL satışın 72.000 TL maliyeti yanlış sınıflanmış. Düzeltme sonrası brüt kâr 24.000 TL. Satış değişmez.">

Fişten K-14’e geçip 15 Kasım’dan beri aynı kuralla işlenen kayıtları inceleyin. Kuralı düzeltin, geçmiş fişler için düzeltme etkisini ayrı ayrı önizleyin. Yetkili onayından sonra dönem kurallarına uygun düzeltme kayıtları oluşur. **Satış belgesi değişmez.** Ticari işlemin kendisi hatalıysa düzeltmeyi kaynağında yaparsınız.

Defterinizi Rebirth’te tutabilir veya kayıtları mali müşavirinize aktarabilirsiniz. Muhasebe ve e-Defter [Palladium ve üstü paketlerde](../platform/lisans-sistemi.md#paketler) bulunur; dosyayla aktarım her pakette vardır.

### Bilgisayar kimde, kira hangi bölümün gideri?

Bilgisayarın, aracın veya makinenin nerede ve kimde olduğunu ortak [varlık kartı](../platform/ortak-yetenekler.md#varlik) gösterir. ERP aynı karta alış belgesini ve **demirbaş** muhasebe kaydını bağlar. [HR](hr.md) kullanıyorsanız teslim ve iade tutanağı da oradadır.

**Masraf merkezi** ile giderleri bölüm, mağaza veya araç bazında ayırırsınız. Tanımı bir kez yapar, kırılımı raporlarda görürsünüz.

[Zorunlu dayanağın](ai-files.md#bağ) kullanılan sürümü [ortak dosya hizmetinde](../platform/dosya-hizmeti.md) şirket adına korunup sabitlenmeden fiş kesinleşmez. Sonraki dosya değişiklikleri kesinleşmiş fişin dayanağını değiştirmez.

## 10 · Elektronik faturam karşı tarafa ulaştı mı?

e-Dönüşüm alanında gelen ve giden belgeleri, yanıt bekleyenleri ve gönderim hatalarını izlersiniz. Sağlayıcıya iletilen faturanın teslim teyidi henüz gelmediyse son durumu sorgularsınız. Sonucu belirsiz belge kendiliğinden yeniden gönderilmez. Belirsiz belgenin inceleme görevi [İşlerim](../platform/islerim.md)’de açılır ve ülke paketindeki süreye yaklaştıkça yükselir. İlgili ülke paketi belge türüne göre geçerli süreleri ve yaklaşan yükümlülükleri gösterir.

<img src="gorseller/erp-10-ebelge.svg" width="840" alt="Fatura gönderildi. Teslim bilgisi bekleniyor. Yanıt gelmeden ikinci bir gönderim başlatılmıyor.">

<a id="analiz"></a>

## 11 · Aynı miktarı sattığım hâlde brüt kârım neden düştü?

Düzeltilmiş raporda ekim ve kasım satışları 60’ar M2. Her iki ayın net satışı 480.000 TL iken kasımda satılan ürünlerin maliyeti 30.000 TL arttı. Yetkiniz kapsamında maliyet farkını açar, stok hareketinden mal kabulüne ve alış faturası satırına ulaşırsınız. Aynı görünümü kaydedip başka bir tarih itibarıyla tekrar inceleyebilirsiniz.

Bu raporu ERP içindeki **Raporlar ve Analiz** satırından açarsınız. [Raporlar ve Analiz](../platform/raporlar-ve-analiz.md) bütün Rebirth uygulamalarının ortak ekranıdır; ERP’den girdiğinizde ticari ve mali raporlarla açılır.

<img src="gorseller/erp-11-analiz.svg" width="840" alt="M2 brüt kârı yüzde 20 düştü. Maliyet farkından alış faturasına, tedarikçi tekliflerine ve satın alma talebi taslağına geçilir.">

Satış hedefiyle gerçekleşeni karşılaştırırken ekip ve temsilci hedefleri [CRM’den](crm.md#tahmin), gerçekleşen satışlar ERP belgelerinden gelir.

**Brüt kâr %20 düştü. Şimdi ne yapabilirim?** 150.000 TL’den 120.000 TL’ye inen kârdan, birim maliyetin 5.500 TL’den 6.000 TL’ye çıktığı satırlara inin. Alış fiyatındaki değişimi kaynak faturalarla doğruladıktan sonra tedarikçi tekliflerini fiyat ve teslim tarihiyle karşılaştırın. İlgili ürün için **Satın alma talebi hazırla** ile taslak açın. Taslak tedarikçiye sipariş göndermez.

**Açıklama, görme yetkiniz kadar ayrıntı gösterir.** Bir satış miktarını görebilmek, o ürünün maliyetini veya kârını görüntüleme yetkisi vermez.

<a id="proje"></a>

**Proje boyutu.** Gelir, maliyet ve bütçeyi finansal proje boyutuyla izlersiniz. [WORK](work.md) operasyonel projenin sahibidir; birden fazla WORK projesi aynı finansal projeye bağlanabilir, finansal karşılığı olmayan WORK projesi de açılabilir. WORK’ten gelen faturalanabilir efor bu boyuta yazılır.

<a id="ajan"></a>

## 12 · Yapay zekâya hangi işi devredebilirim?

**ERP hesaplar, [AI Asistan](../platform/ai-asistan.md) açıklar.** “S-100’de sevk edilmiş ama faturalanmamış satırları bul. Yalnızca taslak hazırla.” dediğinizde asistan ikinci irsaliyedeki 30 adetten faturalanan 15’i gösterir. Kalan 15 adet için fatura taslağı hazırlar ve orada durur. Daha geniş yetkisi olsa da bu talimatı aşamaz.

| Sorunuz | Yanıtta gördüğünüz |
| --- | --- |
| Bu stok ne zamandır bekliyor? | ERP’nin hesapladığı stok yaşı ve dayanak hareketler |
| Cuma günü kasada ne kadar olabilir? | **Tahmin** · Mevcut bakiye, beklenen tahsilatlar ve ödemeler ayrı gösterilir. |
| Kalan 20 sandalyeyi ne zaman gönderebiliriz? | **Tahmin** · Beklenen mal kabulüne bağlı tarih ve gecikirse etkilenecek siparişler |

<img src="gorseller/erp-12-ajan.svg" width="840" alt="S-100 için kullanıcı yalnız taslak ister. Akşam görevinde ajan teslimi, miktarı, fiyatı ve cari risk sınırını kontrol eder. Limit aşımı İşlerim’de onay bekler.">

**Akşam faturalaması.** Mobilya A.Ş.’nin yetkili yöneticisi, ajana akşamları şirket adına sevkleri faturalama yetkisi verir. Ajan işlem anında teslimin doğrulandığını, miktar ve fiyatın siparişle uyuştuğunu ve bayinin risk sınırının aşılmadığını kontrol eder. Tüm koşullar sağlanıyorsa ve ek onay gerekmiyorsa faturayı kesinleştirir. Miktar veya fiyat farkı olan satırları [İşlerim’de](../platform/islerim.md) incelemeye açar. Cari risk sınırı aşılmışsa ilgili satırı bekletir ve istisnayı bağımsız onay için yetkili kişiye iletir.

Sevk, faturalama, tahsilat ve iptal için izinler ayrı tanımlanır. Ajanın yetkisi, yetkiyi veren kişinin devredebileceği işlemlerle sınırlıdır. Ajan kendi önerisini onaylayamaz. Şirket politikası veya mevzuat insan onayı gerektiriyorsa [bu kararı başka bir ajan da veremez](../platform/karar-ve-onay.md#teyit). [Denetim kaydında](../platform/denetim.md) işlemi yapan ajanı ve adına çalıştığı kişiyi veya şirketi ayrı görürsünüz.

## 13 · Şirket ya da mali yıl değişince açık işlerime ne olur?

Şirketleri salt okunur grup raporunda karşılaştırırsınız. Her işlem tek şirket adına yürür. Grup içi alımda alıcı şirketteki satın alma siparişi, satıcının siparişiyle eşleşik doğar ve alıcının kendi onay eşiğinden geçer. Bir taraf fiyatı değiştirirse karşı kayıt **Eşleşmiyor** olarak işaretlenir. Üst çubukta [çalışma şirketinizi](../platform/sirket-yapisi-ve-calisma-baglami.md), şubeyi ve dönemi, açık belgede ise kaydın şirketini görürsünüz.

<img src="gorseller/erp-13-baglam.svg" width="840" alt="Çalışma şirketi Mobilya A.Ş. İnşaat A.Ş. siparişini faturalamak için kullanıcı teyidi gerekir. Aralık faturası ocakta tahsil edilir.">

### Siparişten fatura oluşturma

Çalışma şirketiniz Mobilya A.Ş. iken **Yeni fatura** bu şirkette açılır. İnşaat A.Ş.’nin 1824 numaralı siparişinden fatura oluşturursanız [şirket farkını görüp işlemi ayrıca teyit edersiniz](gorseller/erp-sirket-onayi.svg). Bu teyit çalışma şirketinizi değiştirmez, eksik yetkiyi tamamlamaz ve gerekiyorsa bağımsız onayın yerini tutmaz.

### Aralıkta kesilen fatura, ocakta gelen ödeme

Mobilya A.Ş.’nin 28 Aralık’ta Deniz Otelcilik’e kestiği [100.000 TL’lik F-1048](../platform/gorseller/baglam-donem.svg) yıl sonu raporunda açıktır. 15 Ocak’taki tahsilatı aynı faturayla eşleştirirsiniz. Ödeme ocakta kaydedilir, aralık kayıtları korunur. Yeni mali yıl için veritabanı değiştirmeniz veya cari ve stok geçmişini kopyalamanız gerekmez. Muhasebe kapanış ve açılış işlemleri ayrıca yürür. Kapanmış döneme ait bir düzeltme eski kaydı değiştirmez, açık döneme fark kaydı olarak girer. Dönemi yalnız yetkili kişi gerekçesini yazarak yeniden açabilir.

<a id="noktalar"></a>

## 14 · İşletmem büyüdükçe aynı ürünle nerelerde çalışabilirim?

ERP Ürün Kartı’ndaki **Yayına Hazırlık** ile mağaza, site, portal ve pazaryeri mağazalarını seçersiniz. [Rebirth Orbit](orbit.md) kullanıyorsanız Yayın Matrisi aynı [ürün–nokta kaydını](../platform/satis-ve-yayin-noktalari.md) düzenler. ERP hazırlığı hesaplar, Orbit noktaya özgü sunumu ve yayını yönetir. **Satış Noktası Performansı** satışları belgedeki noktaya göre karşılaştırır. Sevkiyat deposu satışın nereden geldiğini tek başına göstermez.

Siteye atama tek başına yayın başlatmaz. [CMS editörü](cms.md#vitrin) siteye atanmış modellerden bir ana sayfa seçkisi hazırlar. Bu seçim ERP’deki atamayı değiştirmez.

<img src="gorseller/erp-14-ekosistem.svg" width="840" alt="ERP ve Orbit tek ürün–nokta atamasını kullanır. Kurumsal sitede fiyat gizlenir, bayi portalı fiyat gösterir, pazaryeri kategori bekler.">

[Rebirth CMS](cms.md#vitrin) ile M2’yi ürün şablonunda sergiler, [B2B](b2b.md) ile bayi siparişlerini, [E-Ticaret](e-ticaret.md) ile çevrimiçi mağazayı, [POS](pos.md) ile mağaza satışını, [MRP](mrp.md) ile üretimi yönetirsiniz. Çevrimiçi ödeme adımında Ticari Çekirdek seçilen varyantı kısa süreliğine ayırır. Ödeme kesinleştiğinde rezervasyon satış siparişine bağlanır. İrsaliye, fatura ve e-Arşiv belgesi ERP’de izlenir.

**E-postadan siparişe.** [AI Mail’den gelen 40 adetlik ayrı talebi](gorseller/mail-siparis.svg) taslak olarak açar, müşteri, fiyat ve teslim koşullarını doğrularsınız. Talep edilen tarih otomatik teslim sözüne dönüşmez. Banka hesabı değişikliği veya ödeme isteği [ayrı incelemeye](ai-mail.md#banka-bilgisi-değiştiğinde) gider.

**Teklifin muhatabı ve eki.** [Kişi ve Kuruluş Hizmeti](../platform/kisi-ve-kurulus.md) ile güncel satın alma sorumlusunu seçer, [AI Contacts](ai-contacts.md) ile son görüşmedeki sözü incelersiniz. Muhatap değişse de eski teklif ve bakiye aynı caride kalır. Ürün kartı güncel fotoğrafı izlerken gönderilen teklif müşterinin gördüğü sürümü korur.

<a id="doviz"></a>

## 15 · Fiyatı dolar olan ürünü lira faturayla nasıl satarım?

Her ürünün fiyatı kendi para biriminde tutulur. M2 sandalye Türk lirası, ithal H-20 menteşe seti dolar, K-7 döşeme kumaşı euro fiyatlıdır. Fiyat listeleri ve [B2B koşul künyesi](b2b.md) de para birimini ve kuru taşır.

**Bir belgede üç para birimi.** Atlas Yapı’ya Türk lirası fatura kesiyorsunuz: 4 M2 sandalye (40.000 TL), 20 H-20 menteşe seti (20 × 50 USD) ve 10 metre K-7 kumaş (10 × 30 EUR). Belgenin bir **belge para birimi** vardır, burada Türk lirası. Satırdaki her yabancı para birimi için belgede bir **belge kuru** bulunur. Örnek kurlarla 1 USD = 40 TL ve 1 EUR = 45 TL ise menteşe satırı 40.000 TL, kumaş satırı 13.500 TL olur; belge toplamı vergiler hariç 93.500 TL’dir.

**Kur nereden gelir?** Belgeye yeni bir para birimi girdiğinde kur şirketin seçtiği yolla gelir:

| Kur politikası | Ne olur? |
|---|---|
| Güncel kuru al | Kur, ülke paketinde tanımlı kur kaynağından veya şirketin seçtiği bankanın kurundan o anki değeriyle gelir. |
| Her seferinde sor | “Güncel kuru mu alalım, kendiniz mi gireceksiniz?” sorusu çıkar; sözleşmede anlaşılan kuru yazabilirsiniz. |
| Boş başla | Kur boş gelir. Kesinleştirmeye çalıştığınızda eksik kur gösterilir; kur girilmeden belge kesinleşmez. |

Politika şirket, belge türü veya cari bazında belirlenebilir. Elle girilen kur güncel kurdan şirketin belirlediği oranın üzerinde saparsa uyarı görünür. Kesinleşen belge her kuru, kaynağını ve alındığı zamanı saklar; kaynak kur sonradan değişse de belge değişmez. Belge Türk lirası kesilse de kurlar belgeyle birlikte kaydedilir. Yabancı para birimiyle kesilen belgede Türk lirası karşılığının ve kurun nasıl gösterileceğini, vergi matrahının hangi para biriminde hesaplanacağını [ülke paketi](../platform/yerellestirme.md#ulkeler) belirler.

**Dolarla takip edilen cari.** Atlas Yapı ile dolar üzerinden anlaştınız. Cari kartın **takip para birimi** dolardır. Aynı fatura Türk lirası kesilir ama açık kalem hem 93.500 TL hem 2.337,50 USD olarak tutulur; satırlardaki euro ve Türk lirası tutarları belge kuruyla dolara çevrilir. Belge para birimini dolar seçerseniz fatura dolar kesilir, Türk lirası ve euro satırlar aynı yolla dolara çevrilir.

**Ödeme geldi, kur değişti.** Atlas Yapı 2.337,50 USD’yi kurun 42 TL olduğu gün öder. Dolar tarafı kapanır, Türk lirası tarafında 4.675 TL fark kalır. ERP bu farkı gösterir ve **kur farkı faturası** önerir: Türk lirası kesilir, dolar tutarı sıfırdır ve açık kalemi kapatır. Fark sizin lehinizeyse faturayı siz kesersiniz; aleyhinizeyse karşı taraftan gelecek faturayı beklersiniz. Vergi oranı ve belge kuralları ülke paketinden gelir. Ay sonunda birden çok cari için kur farklarını [toplu karar ekranında](../platform/karar-ve-onay.md#toplu-karar-ekranı) önizler, yalnız seçtiklerinizi kesersiniz. Kısmi tahsilatta fark yalnız ödenen kısım için hesaplanır.

Dönem sonunda açık dövizli kalemlerin değerlemesi muhasebede ayrı yapılır; kur farkı faturası yerine geçmez.

[Ürün haritası](../README.md) · [Tezgâh](../platform/tezgah.md) · [Yönetim Merkezi](yonetim.md) · [Orbit](orbit.md)
