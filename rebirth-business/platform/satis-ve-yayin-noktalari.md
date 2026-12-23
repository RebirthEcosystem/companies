# Satış ve Yayın Noktaları

**Mağaza, site, portal ve pazaryeri mağazalarınızı bir kez tanımlayın. Her uygulama ürünün nerede satıldığını veya sergilendiğini aynı kayıttan görür.**

23 Aralık 2026 · [Ortak hizmetler](hizmetler.md) · [Rebirth Business](../README.md)

Mobilya A.Ş. kurumsal web sitesinde ürünlerini sergiliyor, Antalya mağazasında perakende satış yapıyor, bayi portalında toptan fiyat yayımlıyor. Bu üç nokta aynı şirkete ait. İkinci web sitesi açılırsa kendi nokta kaydı olur.

<img src="gorseller/ticari-kayit.svg" width="760" alt="Mobilya A.Ş. adına açılan vitrin, fiziksel mağaza ve bayi portalı farklı uygulamalarda aynı nokta kayıtlarıyla kullanılıyor.">

Mobilya A.Ş.’nin ikinci el [C2C Pazaryeri](../urunler/c2c.md) operatör şirketin ayrı bir satış ve yayın noktasıdır. Aynı pazara [Orbit](../urunler/orbit.md) ile ürün gönderen satıcı kendi şirketinden yayın yapar. Bu bağlantı satıcıya pazarın yönetimini açmaz.

## Bir şirket, birden fazla yayın yeri

Her kayıt tek şirkete bağlıdır. CMS, ERP, B2B ve e-ticaret uygulamaları aynı kimliğe başvurur. Aynı gruptaki başka bir şirket aynı sağlayıcıyı kullansa bile kendi noktasını ve bağlantısını tanımlar. Ortak kayıt hizmeti için ayrı bir satın alma gerekmez. [CMS](../urunler/cms.md) tekil paketle bir vitrin açabilir.

[Rebirth POS](../urunler/pos.md) ilk kurulumda bu ortak ekranı açar. Antalya mağazasını seçip kasaları bu satış noktasına bağlarsınız. Aynı mağazaya ikinci terminali eklerken yeni bir satış noktası açmazsınız.

[B2B portalına](../urunler/b2b.md#yayin) M2 sandalyeyi bu noktadan atarsınız. Sipariş gönderilirken atama yeniden kontrol edilir. Portal CMS veya Orbit gerektirmez. Orbit varsa ürün sunumunu zenginleştirir. Sipariş doğrudan Ticari Çekirdek’te oluşur.

[LMS ile açılan markalı akademi](../urunler/lms.md#akademi) de tek şirkete ait bir yayın noktasıdır. Bağlı profilde düğüm seçilen ders sürümlerini Rebirth yayın ortamına gönderir ve katılım olaylarını kendisi çeker. Kısıtlı ve kapalı ağ profillerinde akademi dış katılımcılara açılmaz.

## Yeni mağazanın neyi eksik?

Yeni açtığınız nokta **Hazırlanıyor** durumunda başlar. Kartında eksikler listelenir, her biri kendi ekranını açar. Mağazanın hangi depodan sattığını, birden çok şubeniz varsa hangi şubeye bağlı olduğunu, çalışma saatlerini ve mağazadan teslim verip vermediğini burada seçersiniz. Kapattığınız noktayı yeniden açtığınızda bağlantı ve kapasite tekrar kontrol edilir, eski ürünler kendiliğinden yayımlanmaz.

**Ürünlerin sırası ve görünürlüğü** ürün ile nokta arasındaki ortak kayıttadır. [Orbit](../urunler/orbit.md) varsa orada, yoksa [E-Ticaret](../urunler/e-ticaret.md) ve [B2B](../urunler/b2b.md) ekranında düzenlenir. Bir noktanın ürünlerini XML beslemesiyle dışarı vermek yeni bir nokta açmaz.

## Hangi nokta, hangi bağlantı?

Bir pazaryerinde “Mobilya Mağazası” ürünün sergilendiği yerdir. Bu mağazaya ulaşmak için kullanılan sağlayıcı hesabı [Entegrasyon Merkezi](../urunler/entegrasyon.md) tarafından yönetilir. [Bağlantılarım](../urunler/baglantilarim.md) üzerinden izni inceler, değişiklikten etkilenecek uygulamaları görürsünüz. Erişim anahtarı [Gizli Anahtarlar](gizli-anahtarlar.md) hizmetinde kalır.

<img src="gorseller/ticari-ayrim.svg" width="760" alt="Bir pazaryeri mağazası için satış noktası, sağlayıcı bağlantısı ve teknik sır ayrı tutulur. Destek mesajı ayrı akıştan gelir.">

SMS veya e-posta [iletişim kanalıdır](../urunler/iletisim.md). Mağazaya gelen bir mesaj [Destek Masası](../urunler/destek-masasi.md) için talebin kaynağıdır. Bir mağazanın yayın izni, mesaj gönderme ya da destek kaydı okuma izni sağlamaz.

<a id="profil"></a>

## Hangi nokta hangi profilde açılır?

| Nokta | Bağlı | Kısıtlı | Kapalı ağ |
|---|---|---|---|
| CMS sitesi | Yayın ve formlar | Yalnız yayın; form ve başvuru alınmaz | Dosyayla taşınan statik yayın |
| E-Ticaret vitrini | Canlı satış | Yalnız vitrin; sipariş, ödeme ve teklif başvurusu yok | Dosyayla taşınan statik vitrin |
| B2B portalı | Sipariş ve ekstre | Kapalı | Bayiye kapalı; kurum içi sipariş ekranı yerel ağda |
| LMS akademisi | Dış katılımcılara açık | Dış katılımcılara kapalı | Dış katılımcılara kapalı |
| C2C Pazaryeri | Açık | Kapalı | Kapalı |
| WORK dış katılımcı görünümü | Açık | Kapalı | Kapalı |
| [Müşteri alanı](ortak-yetenekler.md#musteri-alani) | Açık | Kapalı | Kapalı |
| Pazaryeri mağazası | Entegrasyonla | Kapalı | Kapalı |
| POS satış noktası | Açık | Açık | Açık |

Kısıtlı profilin genel listesi [README](../README.md#veri-yeri)’dedir. Yayın ortamında ya da dışarıdan gelen bilgi son güncellenme zamanıyla görünür.

## Bir atama, iki ekran

M2 sandalyeyi pazaryerindeki A mağazasına atar, B mağazasını kapsam dışında bırakırsınız. [ERP](../urunler/erp.md) Ürün Kartı’nda **Yayına Hazırlık** ile yaptığınız seçim [Rebirth Orbit](../urunler/orbit.md) **Yayın Matrisi**’nde de görünür. İki ekran aynı ürün–nokta kaydını düzenler. Dışarıdan alınan ürünler dahil, hazırlığı Ticari Çekirdek hesaplar. Her ürün–nokta eşleşmesinin tek bir hazırlık sonucu vardır. Atama tek başına ürünü yayımlamaz.

[Rebirth CMS’te ortak ürün kartından](../urunler/cms.md#vitrin) siteyi seçtiğinizde CMS aynı ortak kayda atamayı yazar ve site için gerekli alanları kontrol eder. Ürünü ana sayfadaki bir seçkiye eklemek ikinci bir atama oluşturmaz.

Bayi portalında fiyat ve uygunluk Ticari Çekirdek’ten gelir. Diğer noktalarda Orbit bağlıysa noktaya özel başlığı, görseli, kategori eşlemesini ve satışa sunulan miktarı orada yönetirsiniz. ERP’de [Satış Noktası Performansı](../urunler/erp.md#noktalar) satış belgesindeki noktayı esas alır. Bir satış noktasını tanımlamak için Orbit satın almanız gerekmez.

[Entegrasyon Merkezi](../urunler/entegrasyon.md) · [Ürün haritası](../README.md)
