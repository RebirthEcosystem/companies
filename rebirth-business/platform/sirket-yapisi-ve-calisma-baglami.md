# Şirket Yapısı ve Çalışma Bağlamı

**Çok şirketli görüntüleme, tek şirketli işlem.**

20 Aralık 2026 · [Rebirth Business](../README.md) · [Katman 1 · Sistem çekirdeği](cekirdek.md)

Rebirth, tek şubeli bir işletmeden çok şirketli bir holdinge kadar aynı kurallarla çalışır. Ortak bir ekranda yetkili olduğunuz şirketlerin işlerini birlikte izleyebilirsiniz. Bir teklif hazırlarken hangi şirket adına işlem yaptığınızı, hangi şubede olduğunuzu ve hangi döneme kayıt girdiğinizi görürsünüz. Tek geçerli seçenek varsa Rebirth sizi doğrudan işinize götürür.

## Müşteriye özel veritabanı, şirkete ait kayıtlar

Her kurumsal müşterinin (*tenant*) kendine ait bir veritabanı vardır. Bu veritabanı müşterinin kendi sunucusunda veya Rebirth’ün müşteri için barındırdığı düğümde çalışır. Aynı müşterinin şirketleri ve mali yılları bu veritabanında yer alır. Yeni bir şirket kurduğunuzda veya yeni bir mali yıla başladığınızda ayrı bir veritabanı açmanız gerekmez.

<img src="gorseller/baglam-musteri.svg" width="720" alt="Akdeniz Grubu’nun iki şirketi ve üç mali yılı aynı veritabanında. Diğer müşteri Kuzey Yazılım’ın veritabanı ayrı.">

Akdeniz Grubu’nda Mobilya A.Ş. ve Tasarım A.Ş. aynı altyapıyı kullanır. Mobilya A.Ş.’ye verilen erişim, Tasarım A.Ş.’nin faturalarını görme hakkı sağlamaz. Rebirth, şirket sınırını hem uygulamada hem de veritabanında korur. Örneğin Mobilya A.Ş.’nin satış belgesine yanlışlıkla Tasarım A.Ş.’nin deposu bağlanamaz.

Kurumsal müşteriler aynı kurallarla kendi sunucularında veya Rebirth Bulutu’nda çalışır. Şirketsiz bir [Rebirth Hesabı](../urunler/hesap.md) kişisel alanda kullanılabilir. Bu hesap tek başına hiçbir şirketin verilerine erişim sağlamaz.

## Şirketinizi kendi çalışma düzeninize göre tanımlayın

Mobilya A.Ş. hem perakende hem toptan satış yapıyor. Antalya şubesi her iki işletmeye de hizmet veriyor. Yönetici şubeyi bir kez tanımlıyor ve iki işletmeyle ilişkilendiriyor. Yalnızca perakende satış yetkisi olan çalışanın önüne toptan satış seçeneği çıkmıyor.

| Yapı | Hangi soruyu yanıtlar? | Örnek |
|---|---|---|
| Şirket | Belgenin hukuki ve mali sahibi kim? | Mobilya A.Ş. |
| İşletme | İş hangi ticari faaliyet kapsamında yapılıyor? | Perakende veya toptan satış |
| Şube | İşlem nerede yürütülüyor? | Antalya şubesi |
| Depo | Hangi şirkete ait stok hareket ediyor? | Mobilya A.Ş. ana deposu |
| Tesis | Hangi fiziksel alan kullanılıyor? | Antalya dağıtım merkezi |
| Birim | Kişi hangi ekipte çalışıyor? | Satış ekibi |

Birimler, müşteri düzeyindeki ekip yapısını gösterir. Örneğin aynı satış ekibi iki şirkete hizmet verebilir. Her çalışanın erişimi şirket bazında belirlenir.

Yetkili yöneticiler bu ilişkileri [Yönetim Merkezi](../urunler/yonetim.md) üzerinden düzenler. Bir ekibin aynı tesiste çalışması veya bir şubenin birden fazla işletmeye hizmet vermesi, çalışanların erişim alanını kendiliğinden genişletmez.

## Aynı ürün, aynı tesis, ayrı stoklar

Akdeniz Grubu iki şirketi için M2 sandalyenin ürün kodunu ve ölçülerini ortak kullanıyor. Antalya’daki dağıtım merkezinde 100 sandalye var. Bunların 80’i Mobilya A.Ş.’ye, 20’si Tasarım A.Ş.’ye ait.

<img src="gorseller/baglam-stok.svg" width="720" alt="Aynı ürün tanımını kullanan Mobilya A.Ş. ana deposunda 80, Tasarım A.Ş. proje deposunda 20 sandalye var.">

Mobilya A.Ş. adına satış yapan kişi kendi deposunda 80 sandalye görür. Diğer şirkete ait 20 sandalye bu satışta kullanılabilir stoğa eklenmez.

Şirketler varsayılan olarak ayrı çalışır. Yetkili yönetici hangi şirketlerin hangi tanımları paylaşacağını açıkça belirler. Bir müşterinin kimlik bilgileri ortak kullanılabilir. O müşteriye kesilen faturalar, cari hareketler ve tahsilatlar ise ilgili şirkete ait kalır.

## Birden fazla şirketi görün, tek şirket adına işlem yapın

| Nerede çalışıyorsunuz? | Birlikte ne görürsünüz? | İşlem hangi şirkette yapılır? |
|---|---|---|
| [Home](../urunler/home.md) | Yetkili olduğunuz şirketlerin satış özetleri | Seçtiğiniz kaydın sahibi olan şirkette, ilgili uygulamada |
| [Destek Masası](../urunler/destek-masasi.md) | Ortak ekibe gelen, şirket adıyla işaretlenmiş talepler | Açtığınız talebin şirketinde, o şirketin yetkili hattından |
| [AI Mail](../urunler/ai-mail.md) | Erişebildiğiniz kurumsal kutular ve kişisel iletiler | Kurumsal yanıtta iletinin geldiği şirketin yetkili hesabıyla |
| [ERP](../urunler/erp.md) | Grup raporunda şirketlerin karşılaştırmalı sonuçları | Grup raporu salt okunur. Belgeyi düzenlemek için ilgili şirkete geçersiniz. |

**İşlem sırasında tek şirket etkindir.** Ortak listeden bir kayıt açtığınızda Rebirth kaydın şirketini gösterir ve o şirketteki erişiminizi doğrular. Yanıt vermek için ayrıca elle şirket değiştirmeniz gerekmez. Yeni bir kayıtta şirket belli değilse önce işlem yapacağınız şirketi seçersiniz.

## Şirketi nereden değiştirirsiniz?

Ece, üst çubukta görünen şirket adına dokunarak veya hesap menüsünde **Kapsam değiştir** komutunu seçerek Mobilya A.Ş.’den Tasarım A.Ş.’ye geçer. Mobilya A.Ş.’de hazırladığı teklif kendi şirketinde kalır. Ece teklifi düzenlemek için önce o şirkete döner. [Hub](../urunler/hub.md) ise uygulamalar arasında geçiş sağlar.

<img src="gorseller/baglam-etkin.svg" width="720" alt="Üst çubuktaki kapsam seçiminde Mobilya A.Ş. etkin. Ece Tasarım A.Ş.’ye geçebilir. İki şirketin grup raporu salt okunur.">

**Varsayılan şirket yalnızca başlangıç seçiminizdir.** Merkezde onaylanmamış bir şirketi çalışma alanı olarak seçemezsiniz. Rebirth, üyeliği, uygulama hakkını, lisans durumunu ve işlem yetkisini kontrol eder. Erişiminiz kaldırıldığında önceki seçiminizle çalışmaya devam edemezsiniz. Lisans yalnızca okumaya izin veriyorsa kayıtları değiştiremezsiniz.

Ajanlar ve arka plan işleri yalnızca açıkça yetkilendirildikleri şirket adına ve kendilerine verilen izinlerle işlem yapar. Bir ajanın iki şirketin raporunu görebilmesi, iki şirkette de kayıt oluşturabileceği anlamına gelmez.

## Her uygulama yalnızca ihtiyacı olan bilgiyi sorar

Çalışma bağlamı, o anda kimin adına ve hangi koşullarda işlem yaptığınızı belirler. [Rebirth Login](../urunler/login.md) kimliğinizi doğrular. Uygulama, yaptığı işe göre gereken seçimleri sunar.

| Uygulama | Çalışma bağlamı |
|---|---|
| [ERP](../urunler/erp.md) | Şirket, gerektiğinde işletme, şube ve mali dönem |
| [POS](../urunler/pos.md) | İlgili şirketin satış noktasındaki terminal, kasa ve vardiya |
| [CMS](../urunler/cms.md) | Yönetilen site ve çalışma ortamı |
| [AI Mail](../urunler/ai-mail.md) | Kişisel posta kutusu için şirket üyeliği gerekmez. Kurumsal kutuda ilgili şirketin izinleri geçerlidir. |

Bu ortak yetenek sistem çekirdeğinde yer alır ve ayrı lisans gerektirmez. CMS kullanmak için ERP satın almanız veya mali yıl seçmeniz gerekmez. [Store](../urunler/store.md) üzerinden uygulama hakkı edinmek de tek başına şirket verilerine erişim sağlamaz.

## Mali yıl değiştiğinde

Mali yıl, şirketin takviminde bir kayıttır. Yeni yılda aynı veritabanıyla çalışmaya devam edersiniz. [ERP’de aralık faturasının ocak tahsilatıyla nasıl eşleştiğini görün.](../urunler/erp.md#aralıkta-kesilen-fatura-ocakta-gelen-ödeme)


---

[Sistem çekirdeği](cekirdek.md) · [Yönetim Merkezi](../urunler/yonetim.md) · [Rebirth Login](../urunler/login.md) · [Tezgâh](tezgah.md)
