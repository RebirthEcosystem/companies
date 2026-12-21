# Rebirth ERP

**Her rakamın nasıl oluştuğunu görün. İşlemin izini sürün, aynı yerden harekete geçin.**

21 Aralık 2026 · [Rebirth Business](../README.md) · [Tezgâh](../platform/tezgah.md) · [Satıştan tahsilata](#belge-akisi) · [Raporlama](#analiz)

Rebirth ERP, işletmenizin satıştan tahsilata ve satın almadan ödemeye uzanan işlerini aynı ticari kayıtlar üzerinden yürütmenizi sağlar. Bir bayi siparişinin ne kadarını teslim ettiğinizi, hangi satırları faturaladığınızı ve hangi alacakların açık kaldığını aynı işlemden izlersiniz. Ürün, fiyat, cari hesap, stok ve finans bilgilerine ihtiyaç duyduğunuz yerde ulaşır, genel muhasebe ve elektronik belge süreçlerini bu kayıtlarla birlikte yönetirsiniz.

*Mobilya A.Ş. ve M2 sandalye üzerinden anlatılan işlemler, tarihler ve tutarlar örnektir.*

## 01 · İşletmemin tamamını nasıl izlerim?

Bayi 100 adet M2 sandalye istiyor. Satış ekibi teslim tarihini belirlerken depodaki kullanılabilir miktarı, satın alma ekibi ise tedarikçiden beklenen ürünleri görür. Müşteriye kesilen fatura ile tedarikçiden gelen fatura kendi cari hesaplarında ilerler. İki yönde de tutardan belgeye, belgeden ilgili stok hareketine geçebilirsiniz.

<img src="gorseller/erp-01-harita.svg" width="840" alt="Siparişi karşılamak için eksik ürünler satın alınır. Satış ve alış belgeleri cari hesap, finans ve muhasebeye bağlanır.">

<a id="tezgah"></a>

## 02 · Müşteri telefondayken teklifimi kapatmadan ne yapabilirim?

[Tezgâh’ta](../platform/tezgah.md) teklifin üçüncü satırındayken **F2** ile ürün rehberini açın. Ceviz rengindeki M2’yi seçtiğinizde imleç aynı satırın miktar alanına döner. Barkod varyantı ve birimi belirliyorsa seçim tekrarlanmaz. Cari hesabı yan pencerede incelerken kısayollar odaktaki pencereyi izler. [5.000 faturanın dışa aktarımı](../platform/olay-ve-isleme-altyapisi.md) arka planda sürerken teklif üzerinde çalışabilirsiniz.

<img src="gorseller/erp-02-tezgah.svg" width="840" alt="Teklifin üçüncü satırında F2 ile ürün rehberi açılır. M2 ceviz seçilince odak aynı satırın miktar alanına döner.">

## 03 · Bayiye yeni bir vadeli satış yapabilir miyim?

Cari kartta 120.000 TL açık alacağın yalnızca 30.000 TL’sinin vadesini geçtiğini görürsünüz. İlgili faturayı açıp ödeme sözlerini, tahsilatları ve kalan tutarı incelersiniz. Yeni siparişi değerlendirirken açık siparişleri, risk durumunu ve kredi limitini de hesaba katarsınız. Limit artışı isteyen kişi kendi talebini onaylayamaz.

<img src="gorseller/erp-03-cari.svg" width="840" alt="120 bin TL açık alacağın 30 bini gecikmiş, 90 bininin vadesi gelmemiş. İki kalem ayrı ayrı açılabilir.">

<a id="fiyat"></a>

## 04 · Aynı sandalyenin bayi fiyatı nasıl oluştu?

M2 ailesinden ceviz varyantını seçtiğinizde o varyantın stok kodunu, birime bağlı barkodlarını ve geçerli fiyat listesini görürsünüz. Ürün kodu değişse bile geçmiş işlemler aynı ürüne bağlı kalır. **Fiyatın kaynağı** görünümü liste tutarını ve uygulanan indirimi ayrı gösterir. Her fiyat değişikliği kaydedilir. Yetkiniz ve şirketin belirlediği eşik izin veriyorsa değişiklik uygulanır. Diğer durumlarda [onaya gider](../platform/karar-ve-onay.md).

<img src="gorseller/erp-04-fiyat.svg" width="840" alt="Ceviz varyantının adet fiyatı 10.000 TL. Bayi listesi üzerinden uygulanan yüzde 20 indirimle net birim fiyat 8.000 TL.">

<a id="stok"></a>

## 05 · Depoda 120 sandalye varken neden 80’i kullanılabilir?

**Bu rakam nasıl oluştu?** sorusunun yanıtı stok hareketlerinde ve rezervasyonlarda. Eldeki 120 sandalyenin 35’i önceden onaylanmış siparişlere, 5’i taslak transfere ayrılmıştır. Bu durumda 100 adetlik yeni siparişin 80’ini şimdi karşılayabilirsiniz. Tedarikçiden beklenen 50 adetle tahmini miktar, yeni siparişe stok ayırmadan önce 130’dur. Her kalemden ilgili siparişe, transfere veya depo hareketine geçersiniz.

<img src="gorseller/erp-05-stok.svg" width="840" alt="120 elde, 35 siparişe rezerve, 5 taslak transferde. Kullanılabilir 80 ve beklenen 50 ile tahmini miktar 130.">

<a id="belge-akisi"></a>

## 06 · 100 adetlik siparişin ne kadarı tamamlandı?

**Belge Akışı** panelinde teklifi, siparişi, irsaliyeleri, faturaları ve iadeleri satır satır izlersiniz. Depo önce 50, sonra 30 sandalye gönderdi. İlk sevkiyatın tamamı, ikincisinin 15 adedi faturalandı. Müşteri faturalanmış ürünlerden 5’ini iade ettiğinde net faturalı miktar 60’a iner. Sevk bekleyen 20 adet ve fatura bekleyen 15 adet ayrı kalır.

<img src="gorseller/erp-06-akis.svg" width="840" alt="80 adet sevk edildi, 20 adet sevk bekliyor. Sevk edilenlerin 65’i faturalandı, 15’i fatura bekliyor. Beş iade sonrası net 60.">

Tekliften iadeye kadar aynı belge düzenleyicisini kullanırsınız. **Faturala** dediğinizde ilgili satırların yalnızca faturalanabilir miktarı gelir. Stok çıkışı irsaliyeyle yapılmışsa fatura ikinci kez çıkış oluşturmaz. Doğrudan satışta irsaliye yoksa çıkışı fatura kaydeder.

## 07 · Sipariş ettiğim, teslim aldığım ve faturalanan miktarlar aynı mı?

Satın alma talebinden tedarikçi tekliflerine geçer, fiyat ve teslim koşullarını karşılaştırarak siparişi oluşturursunuz. M2 için beklenen 50 sandalyenin 48’i geldi, tedarikçi 50’sini faturaladı. **Eşleşme masası**, tanımlı toleransı aşan iki adetlik farkı sipariş, mal kabulü ve alış faturasıyla birlikte gösterir. Eksik teslimatı takip eder veya tedarikçiden düzeltme istersiniz.

<img src="gorseller/erp-07-eslesme.svg" width="840" alt="50 adet sipariş edildi. 48 adet kabul edildi. 50 adetlik faturadaki 2 adet fark incelemeye gider.">

## 08 · Bayi ödeme yaptığını söylüyor. Para geldi mi?

Bayi, vadesi geçen F–201 için 30.000 TL’lik dekont gönderiyor. Ödeme sözünü, dekontu ve doğrulanmış banka hareketini ayrı görürsünüz. Hareket doğrulandığında tahsilatı ilgili açık kaleme dağıtır, F–201’in kapandığını görürsünüz. Hatalı eşleşmeyi geri alıp doğru faturaya bağlayabilirsiniz. Nakit görünümünde beklenen girişlerle gerçekleşen hareketleri, kasa ve banka hesaplarını, çek ve senetleri birlikte izlersiniz.

<img src="gorseller/erp-08-finans.svg" width="840" alt="Bayi 30.000 TL gönderdiğini bildirir. Banka hareketi doğrulanınca ödeme F–201 ile eşleştirilir ve muhasebe izi açılır.">

## 09 · Muhasebe fişi hangi işlemden oluştu?

M–318 numaralı fişten 30.000 TL’lik tahsilata, banka hareketine ve kapatılan faturaya dönersiniz. Borç ve alacak eşit olsa bile yanlış cari hesaba işlenen ödeme inceleme gerektirir. Ticari işlem hatasını kaynak kayıtta, hesap sınıflandırma hatasını muhasebede düzeltirsiniz. Şirketin defterini Rebirth’te tutabilir veya kayıtları mali müşavirinize aktarabilirsiniz.

<img src="gorseller/erp-09-muhasebe.svg" width="840" alt="30.000 TL tahsilat için banka hesabına borç, alıcı hesabına alacak kaydı düşülür. İki satır da kaynak işleme bağlanır.">

[AI Drive’daki](ai-drive.md#bağ) zorunlu dayanağın kullanılan sürümü şirket adına korunup sabitlenmeden fiş kesinleşmez. Sonraki dosya değişiklikleri kesinleşmiş fişin dayanağını değiştirmez.

## 10 · Elektronik faturam karşı tarafa ulaştı mı?

e-Dönüşüm alanında gelen ve giden belgeleri, yanıt bekleyenleri ve gönderim hatalarını izlersiniz. Sağlayıcıya iletilen faturanın teslim teyidi henüz gelmediyse son durumu sorgularsınız. Sonucu belirsiz belge kendiliğinden yeniden gönderilmez. İlgili ülke paketi belge türüne göre geçerli süreleri ve yaklaşan yükümlülükleri gösterir.

<img src="gorseller/erp-10-ebelge.svg" width="840" alt="Fatura gönderildi. Teslim bilgisi bekleniyor. Yanıt gelmeden ikinci bir gönderim başlatılmıyor.">

<a id="analiz"></a>

## 11 · Aynı miktarı sattığım hâlde brüt kârım neden düştü?

Ekim ve kasım aylarında 60’ar M2 sattınız. Her iki ayın net satışı 480.000 TL iken kasımda satılan ürünlerin maliyeti 30.000 TL arttı. Yetkiniz kapsamında maliyet farkını açar, stok hareketinden mal kabulüne ve alış faturası satırına ulaşırsınız. Aynı görünümü kaydedip başka bir tarih itibarıyla tekrar inceleyebilirsiniz.

<img src="gorseller/erp-11-analiz.svg" width="840" alt="Aynı 60 adet için her iki ay satış 480 bin TL. Maliyet 330 binden 360 bine çıktığı için brüt kâr 30 bin TL düştü.">

**Açıklama, görme yetkiniz kadar ayrıntı gösterir.** Bir satış miktarını görebilmek, o ürünün maliyetini veya kârını görüntüleme yetkisi vermez.

<a id="ajan"></a>

## 12 · Yapay zekâya hangi işi devredebilirim?

[Rebirth AI Asistan’a](../platform/ai-asistan.md) “S–100 siparişinde sevk edilmiş ama faturalanmamış satırları bul. Yalnızca taslak hazırla.” dediğinizde 15 adedin dayanağını gösterir. Varsayılan olarak kayıtları inceler, analiz eder ve öneri hazırlar. İnsan ve ajan aynı ticari kurallarla çalışır. Ajan kendisine devredilen yetkiyi aşamaz ve kendi önerisini onaylayamaz. Satış belgesini kesinleştirmek veya iptal etmek için işleme özel açık talimat gerekir, risk uyarısını yalnızca insan teyit eder.

<img src="gorseller/erp-12-ajan.svg" width="840" alt="Asistan 15 adetlik fatura taslağı hazırlar. Risk uyarısını insan değerlendirir. Kesinleştirme için açık talimat gerekir.">

## 13 · Şirket ya da mali yıl değişince açık işlerime ne olur?

Şirketleri salt okunur grup raporunda karşılaştırırsınız. Her işlem tek şirket adına yürür. Üst çubukta [çalışma şirketinizi](../platform/sirket-yapisi-ve-calisma-baglami.md), şubeyi ve dönemi, açık belgede ise kaydın şirketini görürsünüz.

<img src="gorseller/erp-13-baglam.svg" width="840" alt="Çalışma şirketi Mobilya A.Ş. İnşaat A.Ş. siparişini faturalamak için ayrı onay gerekir. Aralık faturası ocakta tahsil edilir.">

### Siparişten fatura oluşturma

Çalışma şirketiniz Mobilya A.Ş. iken **Yeni fatura** bu şirkette açılır. İnşaat A.Ş.’nin 1824 numaralı siparişinden fatura oluşturursanız [şirket farkını görüp işlemi ayrıca onaylarsınız](gorseller/erp-sirket-onayi.svg). Bu onay çalışma şirketinizi değiştirmez ve eksik yetkiyi tamamlamaz.

### Aralıkta kesilen fatura, ocakta gelen ödeme

Mobilya A.Ş.’nin 28 Aralık’ta Deniz Otelcilik’e kestiği [100.000 TL’lik F–1048](../platform/gorseller/baglam-donem.svg) yıl sonu raporunda açıktır. 15 Ocak’taki tahsilatı aynı faturayla eşleştirirsiniz. Ödeme ocakta kaydedilir, aralık kayıtları korunur. Yeni mali yıl için veritabanı değiştirmeniz veya cari ve stok geçmişini kopyalamanız gerekmez. Muhasebe kapanış ve açılış işlemleri ayrıca yürür.

<a id="noktalar"></a>

## 14 · İşletmem büyüdükçe aynı ürünle nerelerde çalışabilirim?

ERP Ürün Kartı’ndaki **Yayına Hazırlık** ile mağaza, site, portal ve pazaryeri mağazalarını seçersiniz. [Rebirth Orbit](orbit.md) kullanıyorsanız Yayın Matrisi aynı [ürün–nokta kaydını](../platform/satis-ve-yayin-noktalari.md) düzenler. ERP hazırlığı hesaplar, Orbit noktaya özgü sunumu ve yayını yönetir. **Satış Noktası Performansı** satışları belgedeki noktaya göre karşılaştırır. Sevkiyat deposu satışın nereden geldiğini tek başına göstermez.

<img src="gorseller/erp-14-ekosistem.svg" width="840" alt="ERP ve Orbit tek ürün–nokta atamasını kullanır. Kurumsal sitede fiyat gizlenir, bayi portalı fiyat gösterir, pazaryeri kategori bekler.">

[CMS](cms.md) ile M2’yi sergiler, [B2B](b2b.md) ile bayi siparişlerini, [E-Ticaret](e-ticaret.md) ile çevrimiçi mağazayı, [POS](pos.md) ile mağaza satışını, [MRP](mrp.md) ile üretimi yönetirsiniz.

**E-postadan siparişe.** [AI Mail’den gelen 40 adetlik ayrı talebi](gorseller/mail-siparis.svg) taslak olarak açar, müşteri, fiyat ve teslim koşullarını doğrularsınız. Talep edilen tarih otomatik teslim sözüne dönüşmez. Banka hesabı değişikliği veya ödeme isteği [ayrı incelemeye](ai-mail.md#banka-bilgisi-değiştiğinde) gider.

**Teklifin muhatabı ve eki.** [Kişi ve Kuruluş Hizmeti](../platform/kisi-ve-kurulus.md) ile güncel satın alma sorumlusunu seçer, [AI Contacts](ai-contacts.md) ile son görüşmedeki sözü incelersiniz. Muhatap değişse de eski teklif ve bakiye aynı caride kalır. Ürün kartı güncel fotoğrafı izlerken gönderilen teklif müşterinin gördüğü sürümü korur.

[Ürün haritası](../README.md) · [Tezgâh](../platform/tezgah.md) · [Yönetim Merkezi](yonetim.md) · [Orbit](orbit.md)
