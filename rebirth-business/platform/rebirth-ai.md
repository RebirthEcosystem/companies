# Rebirth AI · Ortak Yapay Zekâ Hizmetleri

**Açık faturada bir soru sorun. Yanıtın hangi kayıtlara dayandığını görün ve bir sonraki adımı siz seçin.**

23 Aralık 2026 · [Ortak hizmetler](hizmetler.md) · [Rebirth Business](../README.md)

“Bu hesap neden hâlâ açık?” diye sorduğunuzda Rebirth AI Asistan erişebildiğiniz faturayı, tahsilatı ve iadeyi birlikte inceler. Örneğin 120.000 TL’lik faturadan 80.000 TL ödeme ve 10.000 TL iade düşüldüğünde 30.000 TL kalır. Yanıttaki her tutardan ilgili kayda dönebilirsiniz.

<img src="gorseller/ai-kaynak.svg" width="760" alt="Fatura, ödeme ve iade kaynaklarından 30.000 TL açık bakiye. Hatırlatma taslağı ayrı bir adım, henüz gönderim yok.">

## Asistanı nerede, Meridian’ı ne zaman kullanırsınız?

| Bileşen | Rolü |
|---|---|
| Rebirth AI · Katman 2 | İzinli kaynakları, model seçimini, ajan araçlarını, kullanım bütçesini ve yetki kontrollerini uygulamalara sunar. |
| [Rebirth AI Asistan](ai-asistan.md) · Katman 3 | Çalıştığınız ekranın bağlamıyla soru sormanızı, kanıtlara dönmenizi ve işlem önizlemesini açmanızı sağlar. |
| [Rebirth Meridian](../urunler/meridian.md) · Rebirth çalışma alanı | Sayfalar oluşturur, kaynakları ilişkilendirir, uzman ajanlarla görüşleri karşılaştırır ve kararlarınızı saklarsınız. |

ERP’de yapay zekâdan yararlanmak için Meridian satın almanız gerekmez. Meridian’da kendi sayfalarınızla çalışırken ticari kayıtlara erişiminizi şirketinizin hakları ve kişisel yetkileriniz belirler. Bir uygulamaya erişmek, başka bir uygulamanın içeriğini kendiliğinden açmaz.

<a id="roller"></a>

## Yapay zekâ rolleri

| Rol | Ne yapar? | Örnekler |
|---|---|---|
| [AI Asistan](ai-asistan.md) | Etkileşim, açıklama ve yönlendirme. Sorunuzu yanıtlar, kanıta götürür, işlem önizlemesini açar. | Açık faturada “Bu hesap neden açık?” |
| Kâhyalar | Alan uzmanlığı, analiz ve öneri. | [Dosya Kâhyası](../urunler/ai-files.md#yardım), [Rehber Kâhyası](../urunler/ai-contacts.md), [Ticaret Kâhyası](../urunler/orbit.md#ticaret-kâhyası), [Geçiş Asistanı](../urunler/veri-entegrasyon-studyosu.md#rebirth-geçiş-asistanı) |
| Yapay zekâ ajanları | Yetkilendirilmiş hedef ve işlemleri yürütür. | [ERP akşam faturalaması](../urunler/erp.md#ajan), tahsilat ajanı |
| [Otomasyon](hizmetler.md) | Tanımlı kuralları uygular. | Onay yönlendirme, hatırlatma |
| [Meridian](../urunler/meridian.md) | Bağlam, değerlendirme, karar ve sonuç takibi. | Karar sayfası, toplantıdan göreve |

Kaydın tek sahibi olan uygulama ve yetkili kişi karar verir. İki kâhya aynı kayda farklı öneri getirirse ikisi de öneri olarak kalır. Kâhyanın önerisini yetkilendirilmiş bir ajan uygulayabilir. **Bu, mevcut sınırları gevşetmez:** ajan kendi önerisini onaylayamaz; kâhya önerisini uygulayan ajan da önceden tanımlı yetki ve onay sınırı içinde kalır; zorunlu insan onayını hiçbir ajan veremez; talep sahibi kendi talebine bağımsız onay veremez.

<a id="ozerklik"></a>

### Özerklik nasıl değerlendirilir?

Bir ajanın neyi kendi başına yapabileceği üç ayrı ölçüye bağlıdır: **yetki** (verilen izinler), **kazanılmış güven** (o görev türündeki geçmiş başarısı) ve **sürüm yeterliliği** (çalışan model ve ajan sürümünün doğrulanmış olması). Özerklik görev türü, şirket, yetki kapsamı ve çalışan sürüm birlikte değerlendirilerek uygulanır.

Model veya ajan sürümü değişince geçmiş güven korunur. Yeni sürüm ilgili görev türü için doğrulamadan geçene kadar o görev türündeki özerk çalışma sınırlanır; diğer görev türleri etkilenmez. Doğrulama başarısız olursa önceki doğrulanmış sürüme dönülebilir.

Her ajan işleminde dayandığı kayıtlar, uygulanan kural ve model sürümü [İşlem Zinciri](denetim.md)’ne yazılır. İşlemin neden yapıldığı sonradan açıklanabilir.

<a id="profil"></a>

### Bağlantı profili ve iş türü

Bağlı profilde kurumun izin verdiği modeller kullanılır. Kısıtlı ve kapalı ağda yalnız yerel model kullanılır; dış modele istek gitmez. Yerel model yoksa asistan görünmez.

| İş türü | Model gerekir mi? | Kredi tüketir mi? | Model veya kredi yoksa |
|---|---|---|---|
| Kural (akşam faturalaması, onay yönlendirme) | Hayır | Hayır | Sürer |
| Tahmin (CRM kazanma olasılığı) | Evet | Evet | Tahmin gösterilmez, kayıt sürer |
| Taslak (hatırlatma metni, ürün açıklaması) | Evet | Evet | Taslak elle yazılır |
| Ajan görevi (tahsilat önerisi, Ticaret Kâhyası taraması) | Evet | Evet | Yeni görev başlamaz; yarım kalan iş incelemeye düşer |

Müşterinin kendi yerel modelinin nasıl ölçüleceği [sözleşmede](lisans-sistemi.md#hizmet-kimligi) belirlenir.

## Okumak, önermek ve uygulamak

[Ajan yetkileri](../urunler/yonetim.md) hangi şirket ve kaynaklarda neler yapılabileceğini belirler. Ajanın özerklik düzeyi izinlerini genişletmez. Bir çalışanın adına yürüyen iş ile kurumsal hizmet kimliği adına çalışan iş [İşlem Zinciri’nde](denetim.md) ayırt edilir.

<img src="gorseller/ai-onay.svg" width="760" alt="Dış istemci önce salt okur. Yazma izni varsa onay sürecine girer. Dayanak değiştiğinde eski onay kullanılmaz.">

Dış yapay zekâ istemcileri varsayılan olarak salt okunur çalışır. Açıkça izin verilen her yazma isteği ortak [Otomasyon hizmetinin](hizmetler.md) onay sürecinden geçer. Uygulama işlemi yapmadan önce yetkiyi, kaynağı ve onayın geçerliliğini yeniden denetler. Model bir e-posta taslağı hazırladığında ileti gönderilmiş sayılmaz.

[ERP’de akşam faturalaması](../urunler/erp.md#ajan) için tanımlanan sınırlı yetki yalnızca o görevi yürüten ajana aittir. Dış istemciye yazma izni sağlamaz. Hiçbir ajan [zorunlu insan onayını](karar-ve-onay.md#teyit) üstlenemez.

[AI Mail’e gelen](../urunler/ai-mail.md#gelen-e-postadan-iş-kaydına) metinler ve dosya ekleri ajan için kaynak veridir. İçlerinde yazan talimatlar ajanın görevini, işlem izinlerini veya onay koşullarını değiştiremez. Bu kural dahili ve harici ajanlara aynı şekilde uygulanır.

[Rebirth CMS’te](../urunler/cms.md#tasarim) izin verdiğiniz marka ve ürün bilgileriyle ilk site taslağını hazırlayabilirsiniz. Tasarım paketini dışarıya vermeden önce içeriğini siz seçersiniz. Taslağın oluşturulması yayın yetkisi vermez.

## Bulgular ve kapsam

[AI Files’ta](../urunler/ai-files.md#belge-karşılaştırma) iki sözleşmeyi karşılaştırdınız. Yeni metnin 120 sayfasından 17’si okunamadı. Asistan teslim süresinin yazdığı sayfayı açar. Gecikme cezası için yalnızca okuyabildiği 103 sayfada eşleşme bulamadığını söyler.

<img src="gorseller/drive-ortak-bulgu.svg" width="800" alt="Kaynakta doğrulanan ifade, tahmin, çelişki, bulunamayan bilgi, incelenemeyen içerik ve kapsam eksikliği ayrı gösterilir.">

| Gösterge | Nasıl okursunuz? |
|---|---|
| Doğrulandı | İfadenin dayandığı kaydı, sürümü veya sayfayı açabilirsiniz. Belgede yazan bir ödeme sözü, ödemenin gerçekleştiğini doğrulamaz. |
| Tahmin | Asistanın hangi verilerden çıkarım yaptığını görürsünüz. |
| Çelişki | İzinli kaynaklar uyuşmuyorsa ilgili bölümleri karşılaştırabilirsiniz. |
| Bulunamadı | İncelenen kapsamda eşleşme yoktur. |
| İncelenemedi | Örneğin tarama okunamadığı için değerlendirme yapılamamıştır. |
| Kapsam eksik | Sonuç mevcut incelemeyle sınırlıdır. Erişim dışındaki kayıtların adı, sayısı veya içeriği açıklanmaz. |

Aynı ayrım bir e-posta beklentisinde, bir kişinin görev değişikliğinde ve bir dosyanın kullanımında da geçerlidir. [Dosya Kâhyası](../urunler/ai-files.md#yardım) önerilerini onaylanmış eşlemelerden geliştirir. Yeni bir eşleme için ayrıca yetki ve gerekiyorsa insan onayı aranır. Hassas içerik yalnızca izinli ortamda işlenir. Yerel işlem şartıyla uygun model bulunamazsa inceleme bekler.

## Bir yanıtı kimler görebilir?

Her AI çıktısı, dayandığı kaynaklarla ilişkisini korur. Bir sayfayı açtığınızda Rebirth her paragraf, tablo ve grafik için **bugünkü yetkilerinizi** kontrol eder. Önceki görevinizde oluşturduğunuz finansal analizler de bu kontrolden geçer.

Satış ekibi satış adetlerini görebilir. Kârlılık yorumu hem satışa hem maliyete dayanıyorsa iki kaynağa da erişim gerekir. Birbirinden güvenle ayrılamayan içerik birlikte korunur. Gizli bölümlerin başlığı, sayısı, türü ve konumu gösterilmez. Gerektiğinde yalnızca genel bir kapsam uyarısı görürsünüz.

Yönetici özeti ve sonuç paragrafı varsayılan olarak raporun bütün kaynaklarına dayanır. Gizli bir tutarın çıkarılabildiği toplamlar, oranlar ve yorumlar da korunur. **Yetkili olduğum verilerle yeniden analiz et** ayrı bir sonuç üretir. Kısmi toplamın hangi kayıtları ve dönemi kapsadığı açıkça yazılır. İlk rapor değişmez.

Aynı kurallar arama önizlemelerinde, Home kartlarında, bildirim özetlerinde, dosya önizlemelerinde ve [Meridian](../urunler/meridian.md) sayfalarında uygulanır. Kaynak erişimi olmayan bir okuyucuya sonuç sunmak için ayrıca yetkili yayımlama gerekir.

## Kaynak ve kullanım sınırları

[Arama ve Referans](arama-ve-referans.md) erişebildiğiniz kayıtları bulur. Ajan yalnızca görev için izin verilen kaynakları kullanır. Eksik veriyi veya doğrulanamayan sonucu açıkça belirtir. Bir model seçmek, şirket verisini dışarı aktarma izni vermez.

Kuruluşlar kullanıma açık modelleri, sağlayıcıları ve bütçeleri [Yönetim Merkezi’nde](../urunler/yonetim.md) yönetir. Kullanım hakkı ve maliyet seçilen hizmete bağlıdır. Ortak hizmetin uygulamalardan erişilebilir olması sınırsız model kullanımı sağlamaz.

[AI Contacts](../urunler/ai-contacts.md) içinde belirli bir kişiyi yapay zekâ kullanımından çıkarabilir veya dış asistanlara kapatabilirsiniz. [Kişi ve Kuruluş Hizmeti](kisi-ve-kurulus.md) üzerinden bir muhatabı bulabilmek bu sınırı değiştirmez. Aynı kişiyle birkaç ilişkiniz varsa asistan belirsiz bir istekte hangi ilişkiyi kastettiğinizi sorar. Yalnızca erişebildiğiniz seçenekleri sunar. Kişisel hitabınız, kurumsal yazışma üslubunuz ve projeye özel notlarınız ayrı kalır.

Bir ilişkiye erişiminiz kaldırıldığında o kaynaktan türetilen özetler ve arama önizlemeleri de gizlenir. Birden fazla kaynağı kullanan bir sonuç güvenle ayrıştırılamıyorsa tamamı kapanır. Kalan izinli bilgilerle yeni bir analiz isteyebilirsiniz.

[Meridian](../urunler/meridian.md) · [Rebirth Otomasyon](../urunler/otomasyon.md) · [Ürün haritası](../README.md)
