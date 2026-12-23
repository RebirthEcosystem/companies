# Rebirth Lisans Denetimi

23 Aralık 2026 · [Lisans Merkezi](lisans-sistemi.md) · [Store](../urunler/store.md) · [Yönetim Merkezi](../urunler/yonetim.md)

**Bir işlem durduğunda eksik olan hakkı, atamayı veya yetkiyi ve kimin ne yapabileceğini görün.** Kurumun bir uygulamayı satın alması, çalışanların o uygulamadaki her işlemi yapabileceği anlamına gelmez.

## Satın almadan işleme

Mobilya A.Ş.’de bir satış temsilcisi teklifi açabiliyor, ancak faturayı kesinleştiremiyor. Temsilcinin görebildiği eksikler birlikte açıklanır. Kurumun fatura yeteneği açıksa ve temsilcinin yalnızca işlem izni eksikse yönetici [Erişim Gezgini](../urunler/yonetim.md) üzerinden rolü inceler. Yeni paket almak bu sorunu çözmez.

<img src="gorseller/lisans-neden.svg" width="880" alt="Ürün ve yetenek için Lisans Merkezi, kullanıcı ataması için Yönetim Merkezi, işlem izni için şirketin yetkili yöneticisi ilgili adımı gösterir.">

[Çatı](cati.md) ticari hakkı kaydeder. Düğümde Lisans Denetimi imzalı belgedeki tahsisi ve işlem için gereken yeteneği denetler. Yönetim Merkezi’nde kullanıcıya uygulama atanır. [Sistem çekirdeği](cekirdek.md) üyeliği, şirketi ve işlem yetkisini doğrular. İşin kendi onay kuralları da geçerlidir.

<a id="islem-siniflari"></a>

## İşlemler nasıl ayrılır?

Sunucu, ekrandan, API’den, bir ajandan veya arka plan işinden gelen isteğe aynı kuralları uygular. İşlemler dört sınıfta değerlendirilir: erişim (rapor, yedek), kritik ticari işlem (satış faturası), günlük işler (teklif, sipariş) ve genişleme (yeni şirket, kapasite artırma). Sınıf kontrolü kişinin işlem izninden ayrıdır.

<img src="gorseller/lisans-sinif.svg" width="880" alt="Erişim, kritik ticari işlem, günlük işler ve genişleme sınıfları; sınıf kontrolü ile kişinin işlem izni ayrı değerlendirilir.">

 Bir komutun menüde görünmesi izin sağlamaz. Taslak açıldıktan sonra haklar değişirse taslak korunur, kesinleştirme anında güncel haklar kontrol edilir.

- **Atama yaparken** boş kullanıcı veya temsilci hakkı aranır. Atanmış bir kullanıcı her belge kaydında yeniden yer tüketmez.
- **Kapasite artırırken** eklenen kaynağın sınırı kontrol edilir. Örneğin depolama sınırı yeni yüklemeyi etkileyebilir. Yetkiniz olan mevcut dosyaları açabilirsiniz. [HR’da aktif istihdam sayısı](lisans-sistemi.md#istihdam) artarken ilgili kapasite kontrol edilir. Çalışanın kendi izin talebini açması ek kullanıcı koltuğu tüketmez.
- **Pazaryerinde satıcıyı etkinleştirirken** [aktif satıcı kapasitesi](lisans-sistemi.md#aktif-satici) kontrol edilir. Satışa ayrılan yer kimlik ve kategori doğrulamalarının yerine geçmez. Alıcı üyeliği kullanıcı kapasitesi tüketmez.

- **Servis ekibine teknisyen eklerken** şirket personeli için teknisyen kapasitesi, yetkili servis ve alt servis çalışanları için [dış teknisyen kapasitesi](lisans-sistemi.md#teknisyen) kontrol edilir.
- **Eğitim atarken** [çalışan ve dış öğrenen](lisans-sistemi.md#ogrenen) kapasiteleri ayrı denetlenir. Bir gruptaki sınır yalnız o gruba yeni atamayı durdurur; zorunlu eğitim ataması yasal tolerans kapsamındadır. Başlamış eğitimler sürer.
- **Kredi tüketirken** ilgili işlem için kullanılabilir bakiye kontrol edilir. Yetenek hakkı işlemi kapsar, tüketim hakkı kullanılabilecek miktarı belirler. **Kredi tükendiğinde** kredi kullanan yeni yapay zekâ işlemi başlamaz. Kural tabanlı işlemler ve model gerektirmeyen otomasyonlar sürer. Yarım kalan çok adımlı iş incelemeye düşer, yönetici uyarılır.
- **Hizmet kimliği etkinleştirirken** [etkin hizmet kimliği](lisans-sistemi.md#hizmet-kimligi) kapasitesi kontrol edilir.
- **Yasal olarak zorunlu kayıtlarda** (işe giriş kaydı, zorunlu eğitim ataması) kapasite dolu olsa da kayıt engellenmez. Bu süreli ve izlenen bir toleranstır: aşım kaydedilir, ticari yetkiliye uyarı gider ve genel kapasite aşımına dönüşmez.

## Paket daralırsa geçmiş kayıtlar ne olur?

Bir edisyonu küçülttüğünüzde veya ürün hakkını kaldırdığınızda kurumunuzun geçmiş kayıtları korunur. Yetkili kullanıcılar eski faturaları okuyabilir ve dışa aktarabilir. Kapsamdan çıkan yetenekle yeni fatura kesemezler. Okuma, raporlama, dışa aktarma ve [yedekleme](node-admin.md) sırasında şirket sınırları, kullanıcı yetkileri ve gerekli onaylar korunur.

Daraltmadan önce önizleme, yeni sınırı aşan kaynakları gösterir. Kurumun kendi verisine erişimi korunur; kimlerin erişeceğini kurum yöneticisi belirler. Kapsam dışında kalan kullanıcılar kendiliğinden erişim kazanmaz.

**Sözleşme sona erdiğinde** kurum kayıtlarını sözleşmede belirlenen süre boyunca okuyabilir ve dışa aktarabilir; ardından kayıtlar arşive alınır. Bu sürede dışa aktarma kapanmaz.

## Bağlantı kesilirse veya ödeme gecikirse

| Profil | Belge düğüme nasıl ulaşır? |
|---|---|
| Bağlı | Düğüm lisans hizmetiyle çevrimiçi belge alışverişi yapar. |
| Kısıtlı | Lisans ve güncelleme bağlantısı kullanılabilir. Müşterinin ayrıca açtığı herkese açık yayın ve e-belge alışverişi sipariş veya stok çekme yetkisi vermez. |
| Kapalı ağ | Yetkili kişi düğümün istek dosyasını taşır ve düğüme özel imzalı yanıtı yükler. Elle belge yükleme yalnızca bu profilde açıktır. |

Bağlantı koptuğunda çevrimdışı tolerans devreye girer. Bağlantı geri gelmeden tolerans biterse düğüm **Lisans süreklilik modu**na geçer. Satış, iade, mali belge, mal kabulü, açık siparişin sevkiyatı ve irsaliyesi, atölye bildirimi, okuma ve dışa aktarma sürer. Yeni kullanıcı, yeni şirket, yapılandırma değişikliği, yeni kampanya ve yeni otomasyon akışı durur. Bağlantı dönünce lisans belgesi yenilenir ve sınırlama kalkar. Kapalı ağda acil uzatma kodu ilgili düğüme ve belge sürümüne bağlıdır, tek kullanımlıktır ve süreyle sınırlıdır.

Ödeme geciktiğinde önce uyarı alır, çalışmayı sürdürürsünüz. Gecikme devam ederse kullanım okuma ve dışa aktarmayla sınırlanır. **Ödeme gecikmesinin hiçbir aşamasında dışa aktarma kapanmaz.**

Birden fazla durum aynı anda oluşursa en dar kural uygulanır. Örneğin ödeme gecikmesinin okuma ve dışa aktarma sınırı, süreklilik modunun açık bıraktığı işlemlerden önce gelir. Kısıtlı profilin bağlantı sınırları her durumda geçerlidir.

Düğüm, Çatı’ya kullanım için yalnızca dönemlik, kişi verisi içermeyen bir özet iletir. Kimin hangi dosyayı açtığı ve hangi işlemi yaptığı gibi ayrıntılar müşteride kalır.

## Edinilebilir uygulamalar

[Ortak arama](arama-ve-referans.md) kullanabildiğiniz kayıtlarla edinilebilir uygulamaları ayrı gösterir. Mevcut hakkın atanmasını [şirket yöneticinizden](../urunler/yonetim.md), ek hak veya kapasiteyi [satın alma yetkilisinden](uygulama-yasam-dongusu.md) isteyebilirsiniz.
