# Rebirth Çıktı Merkezi

**Bir kez tasarlayın, binlerce kez kullanın.**

23 Aralık 2026 · [Rebirth Business](../README.md) · [Ortak hizmetler](../platform/hizmetler.md)

Rebirth Çıktı Merkezi, tüm Rebirth uygulamalarında belge, rapor, etiket ve fiş hazırlamak için kullandığınız ortak tasarım ve çıktı hizmetidir. Tasarımcı şirketin şablonlarını hazırlar. Operatör çalıştığı kayıtta **Çıktı Al**’ı seçer, doldurulmuş belgeyi kontrol eder ve yazdırır ya da PDF olarak indirir.

## Bir teslimat, iki farklı ekran

Kuzey Yazılım, Deniz Otelcilik’e 10 ERP kullanıcı lisansı ve iki barkod okuyucu teslim ediyor. Ekip, ürünlerin yanında kurulum durumunu ve teslim alan kişinin imzasını da içeren bir form kullanıyor.

### Tasarımcı formun nasıl çalışacağını belirler

<img src="gorseller/cikti-tasarim.svg" width="720" alt="Görsel tasarımcıda solda bileşenler, ortada ürün teslim formu, sağda her teslimat kalemi için tekrarlanan tablonun veri ve görünürlük ayarları var.">

Metinleri, görselleri, veri alanlarını ve imza bölümlerini sayfaya yerleştirin. Tabloyu teslimat kalemlerine bağlayın. Satır sayısını her teslimatta kayıt belirler. Kurulum yapıldıysa ilgili ibareyi gösterin. Şablonu farklı örnek kayıtlarla sınayıp onaya gönderin.

Aynı araçlarla satış teklifinde indirimli tutarı hesaplayabilir, cari ekstrede hareketleri tarihe göre gruplayabilir ve her grubun altında ara toplam gösterebilirsiniz. Ayrıntılı raporlarda uzman kullanıcılar veri kümesini, filtreleri ve sayfa boyunca tekrarlanan bölümleri düzenler.

### Operatör teslimatı tamamlar

<img src="gorseller/cikti-operator.svg" width="720" alt="TF-1048 için İmzalı teslim şablonunun üçüncü sürümü, Ofis 02 yazıcısı, A4 ve iki kopya hazır. Operatör belgeyi önizleyip yazdırabilir veya PDF indirebilir.">

Teslimatı yapan kişi [ERP](erp.md) kaydında **Çıktı Al**’ı açar. Müşteri, ürünler ve adetler zaten doldurulmuştur. **Kurulum tamamlandı** seçeneğini işaretler, önizlemeyi kontrol eder ve iki kopya yazdırır. Şablon düzenleyicisini açmasına veya yazıcı ayarlarını her seferinde seçmesine gerek kalmaz.

Aynı akış tek kayıtta ve listeden seçilen birden çok kayıtta çalışır. Operatör toplu baskıdan önce hangi kayıtların hazır olduğunu, hangilerinde eksik bilgi bulunduğunu görür.

## İşletmenize özel bir belge oluşturun

**Belge türü** hangi verilerin kullanılacağını, **şablon** bu verilerin nasıl görüneceğini belirler. Böylece aynı ürün teslim formunu farklı müşteriler için farklı düzenlerde hazırlayabilirsiniz.

<img src="gorseller/cikti-ozel.svg" width="720" alt="Yeni belge türü sihirbazında ERP teslimat kaydı seçiliyor. Müşteri, kalemler ve adet bağlanıyor. Kurulum sorusu çıktı alınırken operatöre gösteriliyor.">

Belge türüne ad verin, uygulamanın sunduğu veri kaynağını seçin ve alanları bağlayın. Yalnızca işlem sırasında öğrenilen bilgileri soru olarak ekleyin. Tasarımı yayımladığınızda ekip yeni belgeyi ilgili kaydın **Çıktı Al** menüsünde bulur.

## Kurumsal kimliği ve baskı tercihlerini yönetin

<img src="gorseller/cikti-profil.svg" width="720" alt="Kuzey Yazılım marka profili, şirketin standart formu, Deniz Otelcilik’e özel İmzalı teslim şablonu ve Antalya şubesinin baskı ayarları birlikte gösteriliyor.">

Logo, renkler ve iletişim bilgilerini marka profilinde yönetin. Logoyu [ortak dosya seçicisiyle](../platform/dosya-hizmeti.md#yuzeyler) seçin. Şirketin standart formunu tüm müşterilerde kullanabilir, özel bir düzen isteyen müşteriye ayrı şablon atayabilirsiniz.

Deniz Otelcilik için **İmzalı teslim** şablonu müşteri kartından, **Ofis 02, A4 ve iki kopya** ayarları Antalya şubesinin baskı profilinden gelir. Çıktı ekranında her seçimin kaynağını görebilirsiniz. Yetkiniz varsa yalnızca o baskı için yazıcıyı değiştirebilir veya kişisel varsayılanınızı belirleyebilirsiniz.

Başlık, alt bilgi ve satış koşulları gibi **ortak parçaları** bir kez düzenlersiniz. Değişikliğin hangi şablonları etkileyeceğini yayımdan önce görürsünüz. Yazıcı kapalıysa veya iş sırada bekliyorsa bunu Çıktı Merkezi’nde görür, işi iptal eder ya da başka yazıcıya gönderirsiniz.

Rapordaki sayıları [Raporlar ve Analiz](../platform/raporlar-ve-analiz.md) hesaplar. Çıktı Merkezi onları şirketinizin düzeniyle basar.

## Raf etiketi ve termal fiş

<img src="gorseller/cikti-etiket.svg" width="720" alt="M2 sandalye için barkodlu 60 × 40 mm raf etiketi ile 80 mm termal fişin ayrı baskı önizlemeleri.">

Raf etiketinde ürün adı, fiyat ve barkodu etiket ölçüsüne göre yerleştirin. İsterseniz ürün bağlantısını karekod olarak ekleyin. Kasada, fiş satırlarını termal yazıcının rulo genişliğine göre düzenleyin. Baskıdan önce seçilen yazıcıyla kâğıt veya etiket ölçüsünün uyumunu kontrol edin.

[Rebirth POS](pos.md) için fiyatlar değişmeden önce mağazaya göre yeniden basılacak raf etiketlerini listelersiniz. Fiş ve vardiya raporunun baskı düzenini burada hazırlarsınız. Mali belgeyi ilgili mali cihaz veya e-Belge hizmeti düzenler.

### Atölyede üretim iş emri föyü ve etiket

[MRP’deki üretim iş emrinden](mrp.md#atolye) operasyon föyünü açar, mamul ve yarı mamul etiketlerini yazdırırsınız. Üretim girişinde stok kaydının atadığı lot ve seri bilgileri etikete gelir.

## e-Fatura, e-Arşiv ve e-İrsaliye görünümü

<img src="gorseller/cikti-ebelge.svg" width="720" alt="e-Fatura görünümünde logo, satırlar ve alt bilgi düzenlenirken belge numarası ve tarih korunan alanda kalıyor.">

Elektronik belgelerin görünümünü aynı merkezde düzenleyin. Mevcut XSLT şablonunu içe aktarın, logo ve satır düzenini örnek bir belge üzerinde sınayın, tasarımı dışa aktarın. Korunan alanlar düzenleme sırasında kilitli kalır. Çıktı Merkezi belgenin görünümünü yönetir. Elektronik belgenin oluşturulması ve resmî iletimi e-Belge uygulamasında yürütülür.

## Belge üretildikten sonra

<img src="gorseller/cikti-akis.svg" width="720" alt="ERP teslimat verisini sağlar. Otomasyon onaydan sonra formun hazırlanmasını başlatır. Çıktı Merkezi formu üretir, ortak dosya hizmeti saklar, İletişim Merkezi müşteriye gönderir ve Bildirim Merkezi ekibe haber verir.">

Teslimat onaylandığında [Otomasyon](otomasyon.md) formun üretilmesini başlatabilir. **Çıktı Merkezi belgeyi üretir, kalıcı dosyayı [ortak dosya hizmeti](../platform/dosya-hizmeti.md) saklar.** Çıktı geçmişi ilgili kayıt, şablon sürümü ve dosya referansını bir arada tutar. [İletişim Merkezi](iletisim.md) belgeyi yetkili kanaldan müşteriye gönderir. [Bildirim Merkezi](bildirim.md) ilgili çalışana haber verir.

[Yerelleştirme](../platform/yerellestirme.md) şirketin ülke paketi ve alıcının belge dili için gerekli biçimleri sunar. Ortak tercihlerin kaynağını [Yapılandırma](../platform/yapilandirma.md) gösterir. Şablon ve baskı seçimini Çıktı Merkezi uygular.

Bir çalışma kitabının yalnızca teklif sayfalarını dışarı göndermek istediğinizde [AI Files’taki paylaşım incelemesinden](ai-files.md#güven) seçimi açarsınız. Çıktı Merkezi seçilen sayfalardan ayrı bir PDF üretir. Özgün çalışma kitabı yerinde kalır. İçeriği ve alıcıyı kontrol ettikten sonra paylaşımı onaylarsınız.

## Şablon değişse de kesinleşmiş belge korunur

<img src="gorseller/cikti-gecmis.svg" width="720" alt="12 Aralık’ta sürüm 3 ile kesinleşen TF-1048, 15 Aralık’ta sürüm 4 yayımlandıktan sonra da özgün haliyle açılıyor.">

Kuzey Yazılım adresini ve logosunu 15 Aralık’ta değiştirdi. Onaylanıp yayımlanan dördüncü sürüm yeni formlarda kullanılıyor. Deniz Otelcilik 12 Aralık tarihli teslim formunu tekrar istediğinde, ekip çıktı geçmişinden **TF-1048** kaydını açıyor. Ortak dosya hizmeti güncel erişim yetkisini kontrol ediyor ve üçüncü sürümle üretilmiş özgün dosyayı getiriyor. Müşteriye ilk gün imzaladığı düzenin aynısı ulaşıyor.

---

[Ürün haritası](../README.md) · [Rebirth AI Files](ai-files.md) · [Rebirth Otomasyon](otomasyon.md) · [İletişim Merkezi](iletisim.md)
