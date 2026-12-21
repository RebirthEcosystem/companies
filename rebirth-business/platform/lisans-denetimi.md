# Rebirth Lisans Denetimi

21 Aralık 2026 · [Lisans Merkezi](lisans-sistemi.md) · [Store](../urunler/store.md) · [Yönetim Merkezi](../urunler/yonetim.md)

**Bir işlem durduğunda eksik olan hakkı, atamayı veya yetkiyi ve kimin ne yapabileceğini görün.** Kurumun bir uygulamayı satın alması, çalışanların o uygulamadaki her işlemi yapabileceği anlamına gelmez.

## Satın almadan işleme

Mobilya A.Ş.’de bir satış temsilcisi teklifi açabiliyor, ancak faturayı kesinleştiremiyor. Temsilcinin görebildiği eksikler birlikte açıklanır. Kurumun fatura yeteneği açıksa ve temsilcinin yalnızca işlem izni eksikse yönetici [Erişim Gezgini](../urunler/yonetim.md) üzerinden rolü inceler. Yeni paket almak bu sorunu çözmez.

<img src="gorseller/lisans-neden.svg" width="880" alt="Ürün ve yetenek için Lisans Merkezi, kullanıcı ataması için Yönetim Merkezi, işlem izni için şirketin yetkili yöneticisi ilgili adımı gösterir.">

[Çatı](cati.md) ticari hakkı kaydeder. Düğümde Lisans Denetimi imzalı belgedeki tahsisi ve işlem için gereken yeteneği denetler. Yönetim Merkezi’nde kullanıcıya uygulama atanır. [Sistem çekirdeği](cekirdek.md) üyeliği, şirketi ve işlem yetkisini doğrular. İşin kendi onay kuralları da geçerlidir.

## İşlemler nasıl ayrılır?

Sunucu, ekrandan, API’den, bir ajandan veya arka plan işinden gelen isteğe aynı kuralları uygular. Bir komutun menüde görünmesi izin sağlamaz. Taslak açıldıktan sonra haklar değişirse taslak korunur, kesinleştirme anında güncel haklar kontrol edilir.

- **Atama yaparken** boş kullanıcı veya temsilci hakkı aranır. Atanmış bir kullanıcı her belge kaydında yeniden yer tüketmez.
- **Kapasite artırırken** eklenen kaynağın sınırı kontrol edilir. Örneğin depolama sınırı yeni yüklemeyi etkileyebilir. Yetkiniz olan mevcut dosyaları açabilirsiniz. [HR’da aktif istihdam sayısı](lisans-sistemi.md#istihdam) artarken ilgili kapasite kontrol edilir. Çalışanın kendi izin talebini açması ek kullanıcı koltuğu tüketmez.
- **Pazaryerinde satıcıyı etkinleştirirken** [aktif satıcı kapasitesi](lisans-sistemi.md#aktif-satici) kontrol edilir. Satışa ayrılan yer kimlik ve kategori doğrulamalarının yerine geçmez. Alıcı üyeliği kullanıcı kapasitesi tüketmez.

- **Servis ekibine teknisyen eklerken** şirket personeli için teknisyen kapasitesi, yetkili servis ve alt servis çalışanları için [dış teknisyen kapasitesi](lisans-sistemi.md#teknisyen) kontrol edilir.
- **Eğitim atarken** [çalışan ve dış öğrenen](lisans-sistemi.md#ogrenen) kapasiteleri ayrı denetlenir. Bir gruptaki sınır yalnız o gruba yeni atamayı durdurur. Başlamış eğitimler sürer.
- **Kredi tüketirken** ilgili işlem için kullanılabilir bakiye kontrol edilir. Yetenek hakkı işlemi kapsar, tüketim hakkı kullanılabilecek miktarı belirler.

## Paket daralırsa geçmiş kayıtlar ne olur?

Bir edisyonu küçülttüğünüzde veya ürün hakkını kaldırdığınızda kurumunuzun geçmiş kayıtları korunur. Yetkili kullanıcılar eski faturaları okuyabilir ve dışa aktarabilir. Kapsamdan çıkan yetenekle yeni fatura kesemezler. Okuma, raporlama, dışa aktarma ve [yedekleme](node-admin.md) sırasında şirket sınırları, kullanıcı yetkileri ve gerekli onaylar korunur.

## Bağlantı kesilirse veya ödeme gecikirse

| Profil | Belge düğüme nasıl ulaşır? |
|---|---|
| Bağlı | Düğüm lisans hizmetiyle çevrimiçi belge alışverişi yapar. |
| Kısıtlı | Lisans ve güncelleme bağlantısı kullanılabilir. Müşterinin ayrıca açtığı kanal yayını izni sipariş veya stok çekme yetkisi vermez. |
| Kapalı ağ | Yetkili kişi düğümün istek dosyasını taşır ve düğüme özel imzalı yanıtı yükler. Elle belge yükleme yalnızca bu profilde açıktır. |

Bağlantı koptuğunda çevrimdışı tolerans devreye girer. Bağlantı geri gelmeden tolerans biterse yeni kayıt ve değişiklikler durur. Kapalı ağda acil uzatma kodu ilgili düğüme ve belge sürümüne bağlıdır, tek kullanımlıktır ve süreyle sınırlıdır.

Ödeme geciktiğinde önce uyarı alır, çalışmayı sürdürürsünüz. Gecikme devam ederse kullanım okuma ve dışa aktarmayla sınırlanır. **Ödeme gecikmesinin hiçbir aşamasında dışa aktarma kapanmaz.**

Düğüm, Çatı’ya kullanım için yalnızca dönemlik, kişi verisi içermeyen bir özet iletir. Kimin hangi dosyayı açtığı ve hangi işlemi yaptığı gibi ayrıntılar müşteride kalır.

## Edinilebilir uygulamalar

[Ortak arama](arama-ve-referans.md) kullanabildiğiniz kayıtlarla edinilebilir uygulamaları ayrı gösterir. Mevcut hakkın atanmasını [şirket yöneticinizden](../urunler/yonetim.md), ek hak veya kapasiteyi [satın alma yetkilisinden](uygulama-yasam-dongusu.md) isteyebilirsiniz.
