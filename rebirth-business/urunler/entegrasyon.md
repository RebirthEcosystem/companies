# Rebirth Entegrasyon Merkezi

**Bir şirket için bağlantıyı bir kez kurun. Hangi uygulamanın ne yapabileceğini ayrı ayrı belirleyin.**

23 Aralık 2026 · [Rebirth Business](../README.md) · [Ortak hizmetler](../platform/hizmetler.md)

Rebirth Entegrasyon Merkezi, banka hesapları, kargo hizmetleri, ödeme sistemleri, pazaryerleri ve iletişim sağlayıcılarıyla kurduğunuz bağlantıları Rebirth uygulamalarının ortak kullanımına sunar. Aynı şirketin Destek Masası ve CRM ekipleri tek bir mesajlaşma hattıyla çalışabilir. Her ekip, kendi işinin gerektirdiği işlemlere erişir.

## Bir mesaj hangi şirkete gider?

Yazılım A.Ş. için [Store](store.md) üzerinden kurumsal mesajlaşma bağlayıcısını kurun. [Bağlantılarım](baglantilarim.md) üzerinden şirketi seçin, hattı bağlayın ve uygulamalara izin verin. Destek hizmeti için yalnızca [Destek Masası](destek-masasi.md) kullanıyorsanız CRM edinmeniz gerekmez.

<img src="gorseller/entegrasyon-akis.svg" width="720" alt="Store’dan kurulan mesajlaşma bağlayıcısı Yazılım A.Ş. hattına bağlanıyor. Entegrasyon Merkezi gelen mesajın şirketini belirliyor. Otomasyon teknik sorunu Destek Masası’na yönlendiriyor.">

Müşteri “Rapor modülü hata veriyor” yazdığında Entegrasyon Merkezi, mesajın geldiği hattı doğrulayarak Yazılım A.Ş.’yi belirler. [Otomasyon](otomasyon.md) konuyu teknik destek ekibine yönlendirir. Destek Masası mesajı mevcut taleple eşleştirir veya yeni talep açar. Müşteri hangi şirketle görüştüğünü tekrar belirtmez.

Holdingin genel hattında şirket doğrulanamıyorsa mesaj ön kabulde bekler. Konu bir yönlendirme önerisine yardımcı olur. Şirket kayıtlarına erişim için hedef şirketin doğrulanması ve kullanıcının yetkisi gerekir.

[AI Mail’deki](ai-mail.md#gelen-e-postadan-iş-kaydına) bir sipariş isteğini Ticari Çekirdek’e taşırken bağlayıcı yetkili posta hesabını şirketle eşleştirir. Gönderenin metinde başka bir şirket adı yazması bağlantının kapsamını değiştirmez. Taslağın kesinleşmesini sipariş yetkileri ve Ticari Çekirdek’in kuralları belirler.

<a id="web-formlari"></a>

## Web formunun şirketi nasıl belirlenir?

[Rebirth CMS formu](cms.md#formlar) şirketi sitenin kaydından alır. Kendi siteniz için ayrıca webhook kurmanız gerekmez. Harici bir web formunda ise [Bağlantılarım](baglantilarim.md) üzerinden şirketi ve izin verilen hedefi tanımlarsınız. Ziyaretçinin forma yazdığı şirket adı bu bağlantının kapsamını değiştirmez.

Bağlantı profilinin dışarıya yayın izni, dışarıdan form yanıtı alma izni vermez.

## Aynı sağlayıcı hesabı, ayrı şirket bağlantıları

<img src="gorseller/entegrasyon-sirket.svg" width="720" alt="Aynı kargo sağlayıcısı hesabında Mobilya A.Ş. sevkiyat için BG-01, Yazılım A.Ş. cihaz iadesi için BG-02 bağlantısını kullanıyor.">

Holdingin tek kargo sözleşmesi olabilir. Mobilya A.Ş. [Lojistik](lojistik.md) sevkiyatları için **BG-01**, Yazılım A.Ş. cihaz iadeleri için **BG-02** bağlantısını kullanır. Her bağlantının tek bir sahibi vardır. Bir şirkette verilen izin diğer şirketin gönderilerini, iade kayıtlarını veya işlem geçmişini açmaz.

Hizmete göre Rebirth’ün yönettiği sağlayıcıyı veya kendi sağlayıcı hesabınızı kullanabilirsiniz. [Gizli Anahtarlar](../platform/gizli-anahtarlar.md), teknik parolaları ve API anahtarlarını bağlantının çalıştığı ortamda korur. Entegrasyon Merkezi bağlantı kaydında yalnızca bu değerlere ait referansı tutar.

BG-01 üzerinden kargo durumunu sorgularken kimsenin kişisel kasasını açması gerekmez. Yalnızca web paneli sunan desteklenen hizmetlerde ise [AI Identity](ai-identity.md#ajanlara-işlem-yetkisi) izole oturumu yönetir. Portal parolası bağlantı kaydına kopyalanmaz.

<a id="sanal-pos"></a>

## İnternet mağazası ve bayi portalı aynı sanal POS’u kullanabilir mi?

Aynı şirketin [E-Ticaret](e-ticaret.md#odeme) ve [B2B](b2b.md#ekstre) uygulamalarına, işletmenin kendi sözleşmesiyle açtığı ödeme bağlantısını yetkilendirebilirsiniz. Mağazadaki fiziksel kart cihazı ayrıca bağlanır. Erişim bilgileri [Gizli Anahtarlar](../platform/gizli-anahtarlar.md) hizmetinde kalır.

Müşteri kart bilgilerini ödeme sağlayıcısının sayfasında girer. E-Ticaret’te ödeme sonucu yayın ortamına döner. Sonuç belirsizse ilk referansla sorgulanır. [Olay ve İşleme Altyapısı](../platform/olay-ve-isleme-altyapisi.md) yinelenen bildirimleri aynı işlemle ilişkilendirir. ERP Finans tahsilatı, komisyonu ve mutabakatı izler.

<a id="saglayicilar"></a>

## Hangi pazaryeri ve kargo firmalarını bağlayabilirim?

| Ülke | Pazaryerleri | Kargo firmaları |
|---|---|---|
| Türkiye | Trendyol, Hepsiburada, Amazon, N11, Pazarama, ÇiçekSepeti, PttAVM, İdefix, Koçtaş | Yurtiçi Kargo, Aras Kargo, DHL eCommerce (eski adıyla MNG Kargo), Sürat Kargo, PTT Kargo, HepsiJET, Kolay Gelsin |
| Birleşik Arap Emirlikleri | Amazon, Noon, Trendyol, Namshi, Carrefour | Aramex, Emirates Post (EMX), iMile |
| Suudi Arabistan | Amazon, Noon, Trendyol, Namshi | SMSA Express, Saudi Post (SPL), Naqel Express, Aramex, J&T Express, iMile |
| Amerika Birleşik Devletleri | Amazon, Walmart, eBay, Etsy, TikTok Shop, Target Plus | UPS, FedEx, USPS, OnTrac |
| Almanya | Amazon, eBay, OTTO, Kaufland, Zalando, MediaMarkt | DHL, Hermes, DPD, GLS, UPS |
| Birleşik Krallık | Amazon, eBay, Etsy, OnBuy, TikTok Shop, B&Q, Debenhams | Royal Mail, Evri, DPD, InPost |

**Dünya genelinde** DHL, FedEx, UPS ve Aramex ile yurt dışına gönderi hazırlarsınız. Amazon, eBay ve Etsy mağazalarınızı ülke ülke ayrı satış noktası olarak bağlarsınız. Listede olmayan bir firmayla dosya aktarımı veya API üzerinden çalışırsınız.

Pazaryerleri [Orbit](orbit.md), kargo firmaları [Lojistik](lojistik.md) ile kullanılır. Mağazanızı veya kargo sözleşmenizi [Bağlantılarım’da](baglantilarim.md) kendi hesabınızla bağlarsınız. Pazaryerinin kendi taşıma anlaşması varsa etiketi o mağazanın bağlantısından gelir. Bu canlı bağlantılar Bağlı profilde çalışır; kapalı ağda kurulmaz.

Bir ülkedeki pazaryerinde satış yapmanız, o ülkenin [ülke paketinin](../platform/yerellestirme.md#ulkeler) bulunduğu anlamına gelmez. Hangi işlemlerin açık olduğunu sağlayıcının o ülkede sunduğu hizmet belirler. *Marka adları sahiplerine aittir; listede yer almaları ortaklık anlamına gelmez.*

<a id="kaynak"></a>

## Harici ERP’m varken hangi bilgi nereden gelir?

Bağlantıyı kurarken **Kaynak sistemler** tablosunda her belge türü için esas alınacak sistemi seçersiniz. Varsayılan olarak sipariş ve satış noktası kaydı Rebirth’te, fatura, e-belge ve stok düşümü harici ERP’dedir. Seçim yapılmadan nokta satışa açılmaz. Rebirth uygulamaları stoku her durumda Ticari Çekirdek’ten okur. Düşümü harici ERP yapıyorsa sonuç oradan gelir; aynı hareket iki sistemde ayrı ayrı kesinleşmez. Sonradan yaptığınız değişiklik devam eden kayıtları geriye dönük etkilemez.

## Aktarım durduğunda ne yaparım?

Bağlantının satırını açtığınızda son aktarımları, hataları ve sıradaki eşitlemeyi görürsünüz. **Şimdi eşitle** bekleyenleri alır, **Duraklat** izni kaldırmadan akışı bekletir. Düzeltilmeyecek bir hatayı nedenini yazarak kapatırsınız, kayıt silinmez. Toplu yeniden denemeye yalnız güvenle tekrarlanabilen satırlar girer; ödeme ve e-belge girmez.

## Bir veri alışverişinde kim ne yapar?

| İhtiyaç | Rebirth’teki karşılığı |
|---|---|
| Banka bağlantısı edinmek | [Store](store.md) üzerinden bağlayıcıyı seçip kurarsınız. |
| Hesabı bağlamak ve yetki vermek | [Bağlantılarım](baglantilarim.md) üzerinden hangi şirket ve uygulamanın hesap hareketlerini okuyabileceğini belirlersiniz. |
| Hareketleri almak | Entegrasyon Merkezi yetkili bağlantıyı kullanır, işlemin sonucunu ve varsa hatayı kaydeder. |
| Bankanın dosyasındaki sütunları tanımak | [Veri Entegrasyon Stüdyosu](veri-entegrasyon-studyosu.md) içinde sütunları hedef alanlarla eşleştirip doğrularsınız. |
| Eşitleme aksadığında finans ekibini uyarmak | [Otomasyon](otomasyon.md) kuralı ilgili çalışanlara bildirim gönderilmesini sağlar. |

## Harici depolama hesabı da bağlantı mıdır?

Evet. Kendi bulut depolama hesabınızı [Bağlantılarım](baglantilarim.md) içinde yetkilendirirsiniz. Entegrasyon Merkezi bağlantıyı, [Gizli Anahtarlar](../platform/gizli-anahtarlar.md) erişim bilgisini korur. [Ortak dosya hizmeti](../platform/dosya-hizmeti.md) hedefin sürüm koruması, saklama ve imha yeteneklerini denetler. Hesap markasına göre değil, doğrulanabilen korumaya göre değerlendirilir. Gereken koruma sağlanamıyorsa o hedefteki dosya kesinleşecek kayda dayanak olamaz.

## Bağlantı nerede çalışır?

**Bağlı** düğümde izin verilen dış hizmetler kullanılabilir. **Kısıtlı** düğümde genel kural lisans ve güncelleme trafiğidir. Müşteri isterse yalnız e-belge alışverişine izin veren ayrı bir akış açar. Müşterinin açtığı [satış noktası](../platform/satis-ve-yayin-noktalari.md) yayını istisnası sipariş veya stok çekme izni vermez. **Kapalı ağda** dış sağlayıcılara bağlantı kurulmaz. Yerel dosyalar Stüdyo’da düğüm içinde işlenir.

---

[Bağlantılarım](baglantilarim.md) · [Veri Entegrasyon Stüdyosu](veri-entegrasyon-studyosu.md) · [Otomasyon](otomasyon.md) · [Ürün haritası](../README.md)
