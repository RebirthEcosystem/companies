# Rebirth AI · Ortak Yapay Zekâ Hizmetleri

**Açık faturada bir soru sorun. Yanıtın hangi kayıtlara dayandığını görün ve bir sonraki adımı siz seçin.**

21 Aralık 2026 · [Ortak hizmetler](hizmetler.md) · [Rebirth Business](../README.md)

“Bu hesap neden hâlâ açık?” diye sorduğunuzda Rebirth AI Asistan erişebildiğiniz faturayı, tahsilatı ve iadeyi birlikte inceler. Örneğin 120.000 TL’lik faturadan 80.000 TL ödeme ve 10.000 TL iade düşüldüğünde 30.000 TL kalır. Yanıttaki her tutardan ilgili kayda dönebilirsiniz.

<img src="gorseller/ai-kaynak.svg" width="760" alt="Fatura, ödeme ve iade kaynaklarından 30.000 TL açık bakiye. Hatırlatma taslağı ayrı bir adım, henüz gönderim yok.">

## Asistanı nerede, Meridian’ı ne zaman kullanırsınız?

| Bileşen | Rolü |
|---|---|
| Rebirth AI · Katman 2 | İzinli kaynakları, model seçimini, ajan araçlarını, kullanım bütçesini ve yetki kontrollerini uygulamalara sunar. |
| [Rebirth AI Asistan](ai-asistan.md) · Katman 3 | Çalıştığınız ekranın bağlamıyla soru sormanızı, kanıtlara dönmenizi ve işlem önizlemesini açmanızı sağlar. |
| [Rebirth Meridian](../urunler/meridian.md) · Rebirth çalışma alanı | Sayfalar oluşturur, kaynakları ilişkilendirir, uzman ajanlarla görüşleri karşılaştırır ve kararlarınızı saklarsınız. |

ERP’de yapay zekâdan yararlanmak için Meridian satın almanız gerekmez. Meridian’da kendi sayfalarınızla çalışırken ticari kayıtlara erişiminizi şirketinizin hakları ve kişisel yetkileriniz belirler. Bir uygulamaya erişmek, başka bir uygulamanın içeriğini kendiliğinden açmaz.

## Okumak, önermek ve uygulamak

[Ajan yetkileri](../urunler/yonetim.md) hangi şirket ve kaynaklarda neler yapılabileceğini belirler. Ajanın özerklik düzeyi izinlerini genişletmez. Bir çalışanın adına yürüyen iş ile kurumsal hizmet kimliği adına çalışan iş [İşlem Zinciri’nde](denetim.md) ayırt edilir.

<img src="gorseller/ai-onay.svg" width="760" alt="Dış istemci önce salt okur. Yazma izni varsa onay sürecine girer. Dayanak değiştiğinde eski onay kullanılmaz.">

Dış yapay zekâ istemcileri varsayılan olarak salt okunur çalışır. Açıkça izin verilen her yazma isteği ortak [Otomasyon hizmetinin](hizmetler.md) onay sürecinden geçer. Uygulama işlemi yapmadan önce yetkiyi, kaynağı ve onayın geçerliliğini yeniden denetler. Model bir e-posta taslağı hazırladığında ileti gönderilmiş sayılmaz.

[ERP’de akşam faturalaması](../urunler/erp.md#ajan) için tanımlanan sınırlı yetki yalnızca o görevi yürüten ajana aittir. Dış istemciye yazma izni sağlamaz. Hiçbir ajan [zorunlu insan onayını](karar-ve-onay.md#teyit) üstlenemez.

[AI Mail’e gelen](../urunler/ai-mail.md#gelen-e-postadan-iş-kaydına) metinler ve dosya ekleri ajan için kaynak veridir. İçlerinde yazan talimatlar ajanın görevini, işlem izinlerini veya onay koşullarını değiştiremez. Bu kural dahili ve harici ajanlara aynı şekilde uygulanır.

[Rebirth CMS’te](../urunler/cms.md#tasarim) izin verdiğiniz marka ve ürün bilgileriyle ilk site taslağını hazırlayabilirsiniz. Tasarım paketini dışarıya vermeden önce içeriğini siz seçersiniz. Taslağın oluşturulması yayın yetkisi vermez.

## Bulgular ve kapsam

[AI Drive’da](../urunler/ai-drive.md#belge-karşılaştırma) iki sözleşmeyi karşılaştırdınız. Yeni metnin 120 sayfasından 17’si okunamadı. Asistan teslim süresinin yazdığı sayfayı açar. Gecikme cezası için yalnızca okuyabildiği 103 sayfada eşleşme bulamadığını söyler.

<img src="gorseller/drive-ortak-bulgu.svg" width="800" alt="Kaynakta doğrulanan ifade, tahmin, çelişki, bulunamayan bilgi, incelenemeyen içerik ve kapsam eksikliği ayrı gösterilir.">

| Gösterge | Nasıl okursunuz? |
|---|---|
| Doğrulandı | İfadenin dayandığı kaydı, sürümü veya sayfayı açabilirsiniz. Belgede yazan bir ödeme sözü, ödemenin gerçekleştiğini doğrulamaz. |
| Tahmin | Asistanın hangi verilerden çıkarım yaptığını görürsünüz. |
| Çelişki | İzinli kaynaklar uyuşmuyorsa ilgili bölümleri karşılaştırabilirsiniz. |
| Bulunamadı | İncelenen kapsamda eşleşme yoktur. |
| İncelenemedi | Örneğin tarama okunamadığı için değerlendirme yapılamamıştır. |
| Kapsam eksik | Sonuç mevcut incelemeyle sınırlıdır. Erişim dışındaki kayıtların adı, sayısı veya içeriği açıklanmaz. |

Aynı ayrım bir e-posta beklentisinde, bir kişinin görev değişikliğinde ve bir dosyanın kullanımında da geçerlidir. [Dosya Kâhyası](../urunler/ai-drive.md#yardım) önerilerini onaylanmış eşlemelerden geliştirir. Yeni bir eşleme için ayrıca yetki ve gerekiyorsa insan onayı aranır. Hassas içerik yalnızca izinli ortamda işlenir. Yerel işlem şartıyla uygun model bulunamazsa inceleme bekler.

## Bir yanıtı kimler görebilir?

Her AI çıktısı, dayandığı kaynaklarla ilişkisini korur. Bir sayfayı açtığınızda Rebirth her paragraf, tablo ve grafik için **bugünkü yetkilerinizi** kontrol eder. Önceki görevinizde oluşturduğunuz finansal analizler de bu kontrolden geçer.

Satış ekibi satış adetlerini görebilir. Kârlılık yorumu hem satışa hem maliyete dayanıyorsa iki kaynağa da erişim gerekir. Birbirinden güvenle ayrılamayan içerik birlikte korunur. Gizli bölümlerin başlığı, sayısı, türü ve konumu gösterilmez. Gerektiğinde yalnızca genel bir kapsam uyarısı görürsünüz.

Yönetici özeti ve sonuç paragrafı varsayılan olarak raporun bütün kaynaklarına dayanır. Gizli bir tutarın çıkarılabildiği toplamlar, oranlar ve yorumlar da korunur. **Yetkili olduğum verilerle yeniden analiz et** ayrı bir sonuç üretir. Kısmi toplamın hangi kayıtları ve dönemi kapsadığı açıkça yazılır. İlk rapor değişmez.

Aynı kurallar arama önizlemelerinde, Home kartlarında, bildirim özetlerinde, Drive önizlemelerinde ve [Meridian](../urunler/meridian.md) sayfalarında uygulanır. Kaynak erişimi olmayan bir okuyucuya sonuç sunmak için ayrıca yetkili yayımlama gerekir.

## Kaynak ve kullanım sınırları

[Arama ve Referans](arama-ve-referans.md) erişebildiğiniz kayıtları bulur. Ajan yalnızca görev için izin verilen kaynakları kullanır. Eksik veriyi veya doğrulanamayan sonucu açıkça belirtir. Bir model seçmek, şirket verisini dışarı aktarma izni vermez.

Kuruluşlar kullanıma açık modelleri, sağlayıcıları ve bütçeleri yönetir. Kullanım hakkı ve maliyet seçilen hizmete bağlıdır. Ortak hizmetin uygulamalardan erişilebilir olması sınırsız model kullanımı sağlamaz.

[AI Contacts](../urunler/ai-contacts.md) içinde belirli bir kişiyi yapay zekâ kullanımından çıkarabilir veya dış asistanlara kapatabilirsiniz. [Kişi ve Kuruluş Hizmeti](kisi-ve-kurulus.md) üzerinden bir muhatabı bulabilmek bu sınırı değiştirmez. Aynı kişiyle birkaç ilişkiniz varsa asistan belirsiz bir istekte hangi ilişkiyi kastettiğinizi sorar. Yalnızca erişebildiğiniz seçenekleri sunar. Kişisel hitabınız, kurumsal yazışma üslubunuz ve projeye özel notlarınız ayrı kalır.

Bir ilişkiye erişiminiz kaldırıldığında o kaynaktan türetilen özetler ve arama önizlemeleri de gizlenir. Birden fazla kaynağı kullanan bir sonuç güvenle ayrıştırılamıyorsa tamamı kapanır. Kalan izinli bilgilerle yeni bir analiz isteyebilirsiniz.

[Meridian](../urunler/meridian.md) · [Rebirth Otomasyon](../urunler/otomasyon.md) · [Ürün haritası](../README.md)
