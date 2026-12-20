# Şirket Yapısı ve Çalışma Bağlamı

**Şirket değiştiğinde belgeler kendi şirketinde kalır. Yıl değiştiğinde ticari geçmiş devam eder.**

20 Aralık 2026 · [Rebirth Business](../README.md) · [Katman 1 · Sistem çekirdeği](cekirdek.md)

Rebirth, tek şubeli bir işletmeden çok şirketli bir holdinge kadar aynı kurallarla çalışır. Bir teklif hazırlarken hangi şirket adına işlem yaptığınızı, hangi şubede olduğunuzu ve hangi döneme kayıt girdiğinizi görürsünüz. Tek geçerli seçenek varsa Rebirth sizi doğrudan işinize götürür.

## Müşteriye özel veritabanı, şirkete ait kayıtlar

Her kurumsal müşterinin (*tenant*) kendine ait bir veritabanı vardır. Bu veritabanı müşterinin kendi sunucusunda veya Rebirth’ün müşteri için barındırdığı düğümde çalışır. Aynı müşterinin şirketleri ve mali yılları bu veritabanında yer alır. Yeni bir şirket kurduğunuzda veya yeni bir mali yıla başladığınızda ayrı bir veritabanı açmanız gerekmez.

<img src="gorseller/baglam-musteri.svg" width="720" alt="Akdeniz Grubu’nun iki şirketi ve üç mali yılı aynı veritabanında. Diğer müşteri Kuzey Yazılım’ın veritabanı ayrı.">

Akdeniz Grubu’nda Mobilya A.Ş. ve Tasarım A.Ş. aynı altyapıyı kullanır. Mobilya A.Ş.’ye verilen erişim, Tasarım A.Ş.’nin faturalarını görme hakkı sağlamaz. Rebirth, şirket sınırını hem uygulamada hem de veritabanında korur. Örneğin Mobilya A.Ş.’nin satış belgesine yanlışlıkla Tasarım A.Ş.’nin deposu bağlanamaz.

## Şirketinizi kendi çalışma düzeninize göre tanımlayın

Mobilya A.Ş. hem perakende hem toptan satış yapıyor. Antalya şubesi her iki işletmeye de hizmet veriyor. Yönetici şubeyi bir kez tanımlıyor ve iki işletmeyle ilişkilendiriyor. Yalnızca perakende satış yetkisi olan çalışanın önüne toptan satış seçeneği çıkmıyor.

| Yapı | Hangi soruyu yanıtlar? | Örnek |
|---|---|---|
| Şirket | Belgenin hukuki ve mali sahibi kim? | Mobilya A.Ş. |
| İşletme | İş hangi ticari faaliyet kapsamında yapılıyor? | Perakende veya toptan satış |
| Şube | İşlem nerede yürütülüyor? | Antalya şubesi |
| Depo | Hangi şirkete ait stok hareket ediyor? | Mobilya A.Ş. ana deposu |
| Tesis | Hangi fiziksel alan kullanılıyor? | Antalya dağıtım merkezi |
| Birim | İşten hangi ekip sorumlu? | Satış ekibi |

Yetkili yöneticiler bu ilişkileri [Yönetim Merkezi](../urunler/yonetim.md) üzerinden düzenler. Bir ekibin aynı tesiste çalışması veya bir şubenin birden fazla işletmeye hizmet vermesi, çalışanların erişim alanını kendiliğinden genişletmez.

## Aynı ürün, aynı tesis, ayrı stoklar

Akdeniz Grubu iki şirketi için M2 sandalyenin ürün kodunu ve ölçülerini ortak kullanıyor. Antalya’daki dağıtım merkezinde 100 sandalye var. Bunların 80’i Mobilya A.Ş.’ye, 20’si Tasarım A.Ş.’ye ait.

<img src="gorseller/baglam-stok.svg" width="720" alt="Aynı ürün tanımını kullanan Mobilya A.Ş. ana deposunda 80, Tasarım A.Ş. proje deposunda 20 sandalye var.">

Mobilya A.Ş. adına satış yapan kişi kendi deposunda 80 sandalye görür. Diğer şirkete ait 20 sandalye bu satışta kullanılabilir stoğa eklenmez.

Şirketler varsayılan olarak ayrı çalışır. Yetkili yönetici hangi şirketlerin hangi tanımları paylaşacağını açıkça belirler. Bir müşterinin kimlik bilgileri ortak kullanılabilir. O müşteriye kesilen faturalar, cari hareketler ve tahsilatlar ise ilgili şirkete ait kalır.

## Tek etkin şirket, grup genelinde raporlama

Ece, [Hub](../urunler/hub.md) üzerinden Mobilya A.Ş.’den Tasarım A.Ş.’ye geçer. Rebirth yeni şirketteki üyeliğini, uygulama hakkını ve işlem yetkilerini kontrol eder. Mobilya A.Ş.’de hazırladığı teklif kendi şirketinde kalır. Ece teklifi düzenlemeye devam etmek için önce Mobilya A.Ş.’ye döner.

<img src="gorseller/baglam-etkin.svg" width="720" alt="Ece’nin etkin şirketi Mobilya A.Ş. Tasarım A.Ş.’ye geçebilir veya yetkili olduğu şirketlerin salt okunur grup raporunu inceleyebilir.">

**Aynı anda tek şirket etkindir.** Her kayıt işlemi tek şirket adına yapılır. Yetkili bir yönetici, grup raporunda şirketlerin satışlarını birlikte inceleyebilir. Bu görünüm salt okunurdur. Bir faturayı değiştirmek için ilgili şirkete geçmek ve o işlem için yetkili olmak gerekir.

## Her uygulama yalnızca ihtiyacı olan bilgiyi sorar

Çalışma bağlamı, o anda kimin adına ve hangi koşullarda işlem yaptığınızı belirler. [Rebirth Login](../urunler/login.md) kimliğinizi doğrular. Uygulama, yaptığı işe göre gereken seçimleri sunar.

| Uygulama | Çalışma bağlamı |
|---|---|
| [ERP](../urunler/erp.md) | Şirket, gerektiğinde işletme, şube ve mali dönem |
| [POS](../urunler/pos.md) | İlgili şirketin satış noktasındaki terminal, kasa ve vardiya |
| [CMS](../urunler/cms.md) | Yönetilen site ve çalışma ortamı |
| [AI Mail](../urunler/ai-mail.md) | Kişisel posta kutusu için şirket üyeliği gerekmez. Kurumsal kutuda ilgili şirketin izinleri geçerlidir. |

Bu ortak yetenek sistem çekirdeğinde yer alır ve ayrı lisans gerektirmez. CMS kullanmak için ERP satın almanız veya mali yıl seçmeniz gerekmez. [Store](../urunler/store.md) üzerinden uygulama hakkı edinmek de tek başına şirket verilerine erişim sağlamaz.

## Aralıkta kesilen fatura, ocakta gelen ödeme

Mobilya A.Ş. 28 Aralık 2026’da Deniz Otelcilik’e 100.000 TL’lik bir fatura keser. Yıl sonunda alacak hâlâ açıktır. 15 Ocak 2027’de ödeme geldiğinde muhasebeci tahsilatı doğrudan aralık ayındaki faturayla eşleştirir.

<img src="gorseller/baglam-donem.svg" width="720" alt="28 Aralık 2026 tarihli F-1048 faturası 15 Ocak 2027’de 100.000 TL tahsilatla kapanıyor. Kalan alacak sıfır.">

Aralık sonu raporunda açık alacak görünür. Ocak ayındaki tahsilattan sonra aynı faturanın kalan bakiyesi sıfırdır. Ödeme ocak ayına kaydedilir ve kapalı aralık dönemi korunur.

Mali yıl seçimi çalışma tarihlerini ve rapor filtrelerini belirler. Cari hesap, stok, kasa, banka, çek ve senet hareketleri yıllar boyunca aynı geçmişte izlenir. Bu kayıtları yeni yıla kopyalamak gerekmez. Muhasebenin dönem sonu kontrolleri, kapanış ve açılış kayıtları ayrıca yürütülür.

---

[Sistem çekirdeği](cekirdek.md) · [Yönetim Merkezi](../urunler/yonetim.md) · [Rebirth Login](../urunler/login.md) · [Tezgâh](tezgah.md)
