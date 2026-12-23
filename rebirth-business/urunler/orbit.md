# Rebirth Orbit

**Çok noktalı ticaret yönetimi · 23 Aralık 2026**  
[Rebirth Business](../README.md) · [Satış ve Yayın Noktaları](../platform/satis-ve-yayin-noktalari.md) · [ERP](erp.md)

Rebirth Orbit ile mağaza, toptan satış, e-ticaret sitesi, kurumsal web sitesi ve pazaryeri mağazalarınızı tek merkezden yönetirsiniz. Bir ürünün nerede yer alacağını seçersiniz. Kendi çevrimiçi mağazanızda ürüne ayırdığınız miktarı ve sunumunu yönetir, siparişleri diğer noktalarla birlikte izlersiniz. Bayi portalında ürün sunumunu zenginleştirirsiniz. Pazaryerlerinde siparişten iadeye kadar hareketleri izler, pazaryerinin hesabınıza yatırdığı tutarı satışlarla karşılaştırırsınız.

Mobilya A.Ş. aynı sandalyeyi web sitesinde fiyat göstermeden sergiliyor, bayilerine kolilerle, Antalya mağazasında tek tek satıyor. İki pazaryeri mağazasından yalnızca birinde satışa açıyor. Ürün kartı bütün bu kullanımlarda aynı kalıyor.

**Pazarda hangi taraftasınız?** Başka bir işletmenin [Rebirth C2C Pazaryeri](c2c.md) üzerinden satış yapıyorsanız kendi ürün kartınızı Orbit ile o pazara yayımlarsınız. Pazarın kategori ağacını, ilan kurallarını ve itirazları ise pazarı işleten şirket yönetir.

*Görsellerdeki işletme, işlem ve tutarlar temsilidir.*

## Güne eksiklerle başlayın

**Başlangıç** ekranında müdahale bekleyen işleri görürsünüz. Bir mağazada yayını bekleyen ürünlere, başka bir sitede geciken stok eşitlemesine veya tutarı uyuşmayan hakedişe doğrudan gidersiniz. Yetkili olduğunuz şirketleri birlikte izleyebilirsiniz. Her değişiklik ilgili şirketin kayıtlarında yapılır.

## Yayın Matrisi

Satırlarda ürünler, sütunlarda tek tek satış ve yayın noktaları yer alır. Bir hücreyi açtığınızda ürünün oraya atanıp atanmadığını, hazırlık durumunu ve son yayın sonucunu görürsünüz.

<img src="gorseller/orbit-matris.svg" width="800" alt="M2 sandalye sitede ve bayi portalında yayında. A mağazası kategori bekliyor. B mağazası bilerek kapsam dışında.">

**Kapsam dışı** bıraktığınız ürün eksik işler listesine düşmez. **Hazır** olan ürünün yayını henüz doğrulanmamış olabilir. Örnekte A mağazasının kategori eşlemesini tamamladığınızda yalnızca o mağazadaki yayını başlatabilirsiniz. Pazaryeri bir ürünü reddederse hücrede **Reddedildi** ve nedeni yazar. Aynı nedenle reddedilenleri birlikte açıp düzeltirsiniz.

### Pazaryerinde zaten satıyorum. Ürünlerim iki kez mi açılacak?

Hayır. Mağazanızı bağladığınızda Orbit oradaki ilanları ürün kartlarınızla karşılaştırır. Kesin eşleşmeyenler **Eşleşmeyenler** görünümünde bekler. Sistem aday gösterir, eşleştirmeyi siz onaylarsınız. Ürünü tanınmayan bir sipariş satırı da burada durur; eşleşene kadar yanlış ürün sevk edilmez.

[Satış ve Yayın Noktaları](../platform/satis-ve-yayin-noktalari.md) ürünle nokta arasındaki atamayı bir kez tutar. ERP Ürün Kartı’ndaki [Yayına Hazırlık](erp.md#noktalar) ve Orbit’teki **Yayın Matrisi** aynı kaydı düzenler. Bir ekranda seçtiğiniz ürünü diğerinde yeniden seçmezsiniz.

Ürün hangi kaynaktan gelirse gelsin, Ticari Çekirdek ürün ve nokta için tek bir hazırlık sonucu hesaplar. Orbit bu sonucu gösterir.

## Aynı ürünün her noktadaki sunumu

<img src="gorseller/kanal-vitrin.svg" width="760" alt="M2 sandalye mağazada 10.000 TL, e-ticarette 9.500 TL, bayi portalında 8.000 TL. CMS fiyat göstermiyor. Pazaryeri A kategori bekliyor.">

Ölçüleri ve malzemeyi ana karttan alır, bayi portalına koli bilgisini, kurumsal siteye tasarım hikâyesini eklersiniz. Orbit’te ürünlerin başlığını, açıklamasını, dilini, görsellerini, belgelerini, kategori eşlemesini ve satılabilir varyantlarını seçersiniz. Bayinin fiyatını Ticari Çekirdek kendi ticari koşullarına göre hesaplar. Ana karttan gelen alanlarla yalnızca o noktaya özgü düzenlemeleri ayırt edersiniz.

<img src="gorseller/kanal-kontrol.svg" width="760" alt="A mağazasında açıklama, görseller ve fiyat hazır. Eksik kategori eşlemesi diğer yayınları durdurmuyor.">

**Vitrin sıralaması** ile kendi sitenizde yeni koleksiyonu en üste sabitler, ürünleri sürükleyerek sıralar, tükenenleri aşağı taşırsınız. Bayi portalında farklı bir sıra kullanabilirsiniz. Dış pazaryerlerinde yalnızca sağlayıcının açtığı vitrin alanlarını düzenlersiniz. Binlerce üründe önce kategori ve markayla süzer, sonra sıralarsınız.

Sıra, ürün ile nokta arasındaki ortak kayıtta tutulur. Orbit kullanmıyorsanız aynı sırayı [E-Ticaret](e-ticaret.md) ve [B2B](b2b.md) ekranında düzenlersiniz. Sonradan Orbit’e geçtiğinizde sıralamanız korunur.

[Rebirth CMS’te](cms.md#vitrin) kategori listesini Orbit’teki sırayla gösterebilirsiniz. Editörün ana sayfada öne çıkardığı sekiz ürün ayrı bir seçkidir. Bu seçim kategori sırasını, ürün atamasını veya yayın yetkisini değiştirmez.

## Satışa kaç adet açılsın?

Orbit fiziksel stok, rezervasyon ve stok hareketlerini Rebirth Ticari Çekirdek’ten alır. Stok tahsisi ve rezervasyon Ticari Çekirdek’in yeteneğidir; Orbit bu tahsisin çok noktalı yönetim ekranıdır. Kullanılabilir miktarın ne kadarının hangi noktada satışa sunulacağını Orbit’ten belirler, eşitlemeyi buradan izlersiniz. Orbit olmadan da noktalara temel tahsis yapılır. Sabit adet veya oran kullanabilir, güncel rezervasyon bilgisi sağlayan bir kaynakla ortak havuzdan çalışabilirsiniz.

<img src="gorseller/orbit-stok.svg" width="800" alt="100 sandalyenin 20’si mağazaya, 50’si pazaryeri A’ya, 15’i siteye ve 10’u bayilere ayrıldı. 5 adet yayın dışında.">

M2 için kategori eşlemesi tamamlandıktan sonra bu dağılımı uygularsınız. Bayilere ayrılan 10 adet, portal için ayrılan ortak stok miktarıdır. Bayiye ne kadar ayrıntı gösterileceğini B2B’de seçersiniz. Dağılımı değiştirmek depolar arasında mal taşımaz. Stok ve fiyat eşitlemesinde son güncelleme zamanını ve bekleyen değişiklikleri görürsünüz. Bağlantı güncelliğini kaybettiğinde son bilinen miktar tarih bilgisiyle gösterilir.

## Pazaryeri siparişleri ve iadeleri

Pazaryerinin anlaşmalı kargo etiketini Orbit’in pazaryeri bağlantısından alırsınız. [Rebirth Lojistik](lojistik.md) aynı gönderide kullanılan anlaşmayı, koli hareketlerini ve teslim kanıtlarını gösterir. Pazaryerine sipariş bildirimini Orbit üzerinden iletirsiniz.

Pazaryeri mağazasından gelen sipariş önce Rebirth Ticari Çekirdek’te ilgili şirket adına kaydedilir. Harici ERP kullanıyorsanız [Entegrasyon Merkezi](entegrasyon.md) siparişi yetkilendirdiğiniz bağlantı üzerinden o sisteme aktarır. Siparişin geldiği mağazayı, aktarım durumunu ve kargoya verilen satırları tek ekranda izlersiniz. Aynı mağazadan aynı sipariş tekrar geldiğinde Orbit mevcut kaydı bulur. Sonucu belirsiz bir aktarımı tekrarlamadan önce hedefteki durumu kontrol eder.

Örneğin dört sandalyeden üçünü teslim ettiniz. Müşteri birini iade etti, henüz göndermediğiniz dördüncüyü iptal etti. Orbit iki işlemi ilgili sipariş satırlarıyla ilişkilendirir. Geri gelen ürünün stok kabulünü ve para iadesini kendi kaynaklarından ayrı ayrı izlersiniz.

### Pazaryerinden gelen müşteri sorusunu kim yanıtlar?

“Bu sandalye dış mekânda kullanılır mı?” sorusu [Destek Masası’na](destek-masasi.md) talep olarak düşer ve ilgili ürünle açılır. Destek Masası kullanmıyorsanız Orbit bekleyen soruyu gösterir ve sizi pazaryerinin ekranına götürür.

### Hangi pazaryerlerini bağlayabilirim?

Türkiye’de Trendyol, Hepsiburada, Amazon ve N11; yurt dışında Amazon, eBay, Etsy, Walmart, Noon ve OTTO gibi pazaryerlerini bağlarsınız. [Ülkelere göre bütün liste](entegrasyon.md#saglayicilar)

### Karşılaştırma sitesi benden XML istiyor

Bir satış noktasının ürünlerini XML beslemesiyle dışarıya verebilirsiniz. Hangi ürünlerin, hangi fiyat ve stok bilgisiyle çıkacağını nokta kartında seçersiniz. Besleme yeni bir satış noktası oluşturmaz.

## Pazaryeri mutabakatı

Satışlar ile iadeleri, komisyonları, kargoyu ve diğer kesintileri pazaryerinin hesap özetiyle eşleştirirsiniz. Beklenen tutar ile hesabınıza geçen ödeme farklıysa kesintiden ilgili siparişe kadar inebilirsiniz.

<img src="gorseller/orbit-mutabakat.svg" width="800" alt="Bir milyon TL satıştan 218 bin TL kesinti sonrası beklenen 782 bin TL. Gelen 780 bin TL. İki bin TL fark incelemede.">

Farkın kaynağı doğrulanıncaya kadar inceleme açık kalır. Orbit farkı kendiliğinden gider yazmaz. Mutabakat tamamlanınca Orbit, finansa pazaryeri hakediş belgesini gönderir. Komisyon, kargo ve diğer kesintiler alış veya gider belgesi olarak işlenir; kalan fark ERP’de ya da harici ERP’nizde kapanır.

**Satış noktası kârlılığı.** Finans yetkinizle ürün maliyetini ve noktaya özgü giderleri düşerek satışın ne kadar katkı bıraktığını karşılaştırırsınız. Eksik maliyet sıfır sayılmaz. Tahmini giderler doğrulanan tutarlardan ayrı görünür.

Mağaza, site ve pazaryerlerinin satış ve iadelerini [Raporlar ve Analiz](../platform/raporlar-ve-analiz.md) ekranında karşılaştırırsınız.

## Ticaret Kâhyası

[Rebirth AI](../platform/rebirth-ai.md) ile çalışan Ticaret Kâhyası, erişebildiğiniz kayıtları inceleyerek eksik başlıkları, güncelliğini kaybeden görselleri ve eşitleme sorunlarını ilgili ürünlere bağlar. Önerdiği açıklamayı inceleyip düzenlersiniz. Öneri tek başına yayını değiştirmez.

Perakende fiyatı yetkiniz kapsamında görebildiğiniz bayi fiyatının altına düşüyorsa Kâhya sizi uyarır. Toplu değişikliğin hangi ürün ve noktaları etkileyeceğini [Karar ve Onay](../platform/karar-ve-onay.md) ekranında yayımlamadan önce incelersiniz.

## Mevcut ERP’nizle çalışma

Orbit, Rebirth ortamında ürün, fiyat ve stok bilgilerini Ticari Çekirdek’ten alır. [Entegrasyon Merkezi](entegrasyon.md) ve Veri Entegrasyon Stüdyosu dış verileri Rebirth modeline eşler. Hangi kaynağın hangi alanda esas alınacağını belirlersiniz. Örneğin fiyatı harici ERP belirliyorsa Orbit o fiyatı ezmez. Çelişen değerler incelemeye ayrılır.

| Veri kaynağı | Bilgi Rebirth Ticari Çekirdek’e nasıl gelir? |
|---|---|
| Rebirth ERP | Ürün kartını ve satış noktası atamalarını ortak kayıtlarda yönetirsiniz. Orbit aynı kayıtları kullanır. |
| Harici ERP | Entegrasyon Merkezi, yetkili bağlantı üzerinden belirlediğiniz alanları eşitler. Canlı stok ve rezervasyon kapsamı bağlantının sunduğu verilere bağlıdır. |
| Onaylı dosya | [Veri Entegrasyon Stüdyosu](veri-entegrasyon-studyosu.md) ile dosyadaki alanları ortak kayıtlarla eşler, doğrular ve içeri alırsınız. Dosyadaki miktar yalnızca alındığı anı gösterir. Dosya canlı stok veya rezervasyon sağlamaz. |

Orbit müşterinin düğümünde veya müşterinin seçtiği yerleşimde çalışır. Siparişler, maliyetler, komisyonlar ve kârlılık verileri müşteri onayı olmadan Rebirth Bulutu’na taşınmaz. Maliyet ve kârlılığı yalnızca finans yetkisi bulunan kişiler görür.

**Bağlı profilde** izin verilen bağlantılarla çalışırsınız. **Kısıtlı profilde** Orbit’in dışarıya açılan tek işlemi müşterinin etkinleştirdiği yayındır. Sipariş ve stok çekilmez. **Kapalı ağda** dış bağlantı kurulmaz, aktarım dosyayla yapılır.

## Hangi iş nerede yapılır?

| Ürün veya hizmet | Sorumluluk |
|---|---|
| [Satış ve Yayın Noktaları](../platform/satis-ve-yayin-noktalari.md) | Mağaza, site, portal ve pazaryeri mağazasının şirketini, kimliğini ve ürün atamasını tutar. |
| Ticari Çekirdek | Ürün kartını, hazırlık hesabını, stoku, fiyatı ve siparişi yönetir. |
| [Rebirth ERP](erp.md) ya da harici ERP | Faturayı, maliyeti ve finansal kesinleşmeyi yürütür. |
| **Rebirth Orbit** | Noktaya özel sunumu, yayını, vitrin sırasını, stok ve fiyat eşitlemesini, pazaryeri siparişlerini, iadelerini ve mutabakatını yönetir. |
| [CMS](cms.md) | Web sitesinin sayfalarını, içeriğini ve düzenini yönetir. |
| [E-Ticaret](e-ticaret.md) | Sepeti ve ödemeyi yönetir. Site siparişi doğrudan Ticari Çekirdek’te oluşur. Orbit siteye ayrılan miktarı ve sunumu düzenler, bütün noktaların siparişlerini birlikte izlemenizi sağlar. |
| [B2B](b2b.md) | Portal siparişi Orbit’ten geçmeden doğrudan Ticari Çekirdek’te oluşur. Orbit yalnızca ürün sunumunu zenginleştirir. |
| [POS](pos.md) | Fiziksel mağazada satış işlemlerini yürütür. |
| [CRM](crm.md) | Müşteri ilişkilerini ve satış fırsatlarını yönetir. |
| [Pazarlama ve Sadakat](pazarlama-sadakat.md) | İletişim kampanyalarını, kitleleri ve sadakat programlarını yönetir. |
| [Entegrasyon Merkezi](entegrasyon.md) | Sağlayıcı bağlantılarını ve veri iletişimini yönetir. |
| [Veri Entegrasyon Stüdyosu](veri-entegrasyon-studyosu.md) | Kaynak alanlarını eşler, dönüştürür ve doğrular. |
| [AI Files](ai-files.md) | Ürün görsellerini, belgelerini ve sürümlerini yönetir. |
| [Otomasyon](otomasyon.md) | İşletmenin tanımladığı özel iş akışlarını yürütür. |
| [Rebirth AI](../platform/rebirth-ai.md) | Ticaret Kâhyası’nın kullandığı ortak yapay zekâ hizmetlerini sağlar. |


<a id="edinim"></a>

**Nasıl edinilir?** Ayrı ürün hakkıyla edinilir ve gereken [Ticari Çekirdek](../platform/lisans-sistemi.md#edinim) yetenekleriyle gelir. Tam ERP değildir: fatura, muhasebe ve e-belge için ERP edisyonu ya da harici ERP bağlantısı gerekir.

**Hak sona ererse.** Orbit hakkı sona erdiğinde yeni yayın ve eşitleme başlamaz; noktalardaki temel tahsis Ticari Çekirdek’te sürer. Kayıtlar okunabilir ve dışa aktarılabilir. Genel kural [Lisans Denetimi](../platform/lisans-denetimi.md)’ndedir.

[Ürün haritası](../README.md) · [Bağlantılarım](baglantilarim.md)
