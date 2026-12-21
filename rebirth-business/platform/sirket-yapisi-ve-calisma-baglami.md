# Şirket Yapısı ve Çalışma Bağlamı

**Çok şirketli görüntüleme, tek şirketli işlem.**

21 Aralık 2026 · [Rebirth Business](../README.md) · [Katman 1 · Sistem çekirdeği](cekirdek.md)

Rebirth, tek şubeli bir işletmeden çok şirketli bir holdinge kadar aynı kurallarla çalışır. Ortak bir ekranda yetkili olduğunuz şirketlerin işlerini birlikte izleyebilirsiniz. Bir teklif hazırlarken hangi şirket adına işlem yaptığınızı, hangi şubede olduğunuzu ve hangi döneme kayıt girdiğinizi görürsünüz. Tek geçerli seçenek varsa Rebirth sizi doğrudan işinize götürür.

## Müşteriye özel veritabanı, şirkete ait kayıtlar

Her kurumsal müşterinin (*tenant*) kendine ait bir veritabanı vardır. Kurumsal verileriniz kendi sunucunuzda veya Rebirth’ün sizin için barındırdığı müşteri düğümünde tutulur. Aynı müşterinin şirketleri ve mali yılları bu veritabanında yer alır. Yeni bir şirket kurduğunuzda veya yeni bir mali yıla başladığınızda ayrı bir veritabanı açmanız gerekmez.

<img src="gorseller/baglam-musteri.svg" width="720" alt="Akdeniz Grubu’nun iki şirketi ve üç mali yılı aynı veritabanında. Diğer müşteri Kuzey Yazılım’ın veritabanı ayrı.">

Akdeniz Grubu’nda Mobilya A.Ş. ve Tasarım A.Ş. aynı altyapıyı kullanır. Mobilya A.Ş.’ye verilen erişim, Tasarım A.Ş.’nin faturalarını görme hakkı sağlamaz. Rebirth, şirket sınırını hem uygulamada hem de veritabanında korur. Örneğin Mobilya A.Ş.’nin satış belgesine yanlışlıkla Tasarım A.Ş.’nin deposu bağlanamaz.

Şirketsiz bir [Rebirth Hesabı](../urunler/hesap.md) kişisel alanda kullanılabilir. Bu hesap tek başına hiçbir şirketin verilerine erişim sağlamaz.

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

Şirketler varsayılan olarak ayrı çalışır. Yetkili yönetici hangi şirketlerin hangi tanımları paylaşacağını açıkça belirler. Bir müşterinin kimlik bilgileri ortak kullanılabilir. Paylaşımı grup yöneticisi önerir, iki şirketin yetkilisi ayrı ayrı onaylar ve karar [Denetim](denetim.md)’e yazılır. O müşteriye kesilen faturalar, cari hareketler ve tahsilatlar ise ilgili şirkete ait kalır.

## Birden fazla şirketi görün, tek şirket adına işlem yapın

| Nerede çalışıyorsunuz? | Birlikte ne görürsünüz? | İşlem hangi şirkette yapılır? |
|---|---|---|
| [Home](../urunler/home.md) | Yetkili olduğunuz şirketlerin satış özetleri | Seçtiğiniz kaydın sahibi olan şirkette, ilgili uygulamada |
| [Destek Masası](../urunler/destek-masasi.md) | Ortak ekibe gelen, şirket adıyla işaretlenmiş talepler | Açtığınız talebin şirketinde, o şirketin yetkili hattından |
| [AI Mail](../urunler/ai-mail.md) | Erişebildiğiniz kurumsal kutular ve kişisel iletiler | Kurumsal yanıtta iletinin geldiği şirketin yetkili hesabıyla |
| [ERP](../urunler/erp.md) | Grup raporunda şirketlerin karşılaştırmalı sonuçları | Grup raporu salt okunur. Belgeyi açtığınızda işlem yetkiniz belgenin şirketinde kontrol edilir. |

## Yeni bir işlem hangi şirkette başlar?

**Çalışma şirketiniz yalnızca siz değiştirdiğinizde değişir.** Örneğin Mobilya A.Ş.’de çalışırken İnşaat A.Ş.’nin destek bildirimi geldi. Talebi açıp İnşaat A.Ş.’nin yetkili hattından yanıtladınız. Ardından ERP menüsünden **Yeni fatura** seçtiğinizde formda yine Mobilya A.Ş. görünür.

<img src="gorseller/baglam-calisma.svg" width="720" alt="Mobilya A.Ş. çalışma şirketi olarak kalır. İnşaat A.Ş. adına 2182 numaralı talep yanıtlanır. Menüden açılan yeni fatura Mobilya A.Ş. adına başlar.">

| Kavram | Neyi belirler? |
|---|---|
| Görüntüleme kapsamı | Hangi şirketlerin kayıtlarını birlikte görebileceğinizi belirler. |
| Çalışma şirketi | Bir kayda bağlı olmadan başlattığınız yeni işlemlerde formun hangi şirket adına açılacağını belirler. |
| Kayıt bağlamı | Mevcut kaydın sahibini ve o kayıt üzerinde hangi şirketin yetkilerinin uygulanacağını belirler. |

**Kaydın içinden başlatılan işlemlerde kaynak belge önemlidir.** İnşaat A.Ş.’nin siparişinden fatura oluşturursanız Rebirth faturanın İnşaat A.Ş. adına düzenleneceğini gösterir. İşlem şirketi çalışma şirketinizden farklıysa yeni belge oluşturmadan veya mali sonuç doğuran bir işlemi gerçekleştirmeden önce şirketi teyit etmenizi ister. Bu teyit [bağımsız onayın](karar-ve-onay.md#teyit) yerini tutmaz. [ERP’de örneği görün.](../urunler/erp.md#siparişten-fatura-oluşturma)

Bir kaydı görüntülerken veya rutin destek yanıtı verirken şirket farkı tek başına teyit gerektirmez. Kaydın şirketi görünür ve her işlemde yetkiniz kontrol edilir. Şirketi teyit etmek size ek yetki vermez.

## Çalışma şirketini değiştirme

Üst çubuktaki şirket adına dokunun veya hesap menüsünden **Çalışma şirketini değiştir** komutunu seçin. [Hub](../urunler/hub.md) üzerinden uygulama değiştirmek ya da [Tezgâh](tezgah.md) üzerinde önceki bir teklife dönmek bu seçimi değiştirmez. Teklif kendi şirketinde kalır.

<img src="gorseller/baglam-etkin.svg" width="720" alt="Ece’nin çalışma şirketi Mobilya A.Ş. Ece, Tasarım A.Ş.’yi seçebilir veya iki şirketin salt okunur grup raporunu inceleyebilir.">

**Varsayılan şirket yalnızca başlangıç seçiminizdir.** [Lisans Merkezi](lisans-sistemi.md)’nde onayı bekleyen veya reddedilen şirketler seçilemez. Geçici kullanım izni, onay beklenirken tanınan sınırlı izindir. Bu izinle şirket seçilebilir, ancak yeni şirket, kapasite artırma gibi [genişleme işlemleri](lisans-denetimi.md#islem-siniflari) kapalıdır. Rebirth üyeliği, uygulama hakkını, lisansı ve işlem yetkisini kontrol eder. Erişiminiz kaldırıldığında önceki seçiminizle çalışmaya devam edemezsiniz. Lisans yalnızca okumaya izin veriyorsa kayıtları değiştiremezsiniz.

<a id="kurulus"></a>

## Şirketinizi kurarken

1. **Müşteri alanı ve düğüm.** Kurum kendi müşteri alanını ve şirketlerin çalışacağı düğümü seçer.
2. **İlk yetkililer.** İlk sistem sahibi ve ilk şirket yöneticisi davetle atanır. İkisi aynı kişi olmak zorunda değildir.
3. **Şirket onayı.** Yeni şirket lisans kapasitesi içindeyse kural kendiliğinden onaylar. Kapasiteyi aşıyorsa ticari onay gerekir; bu sürede geçici kullanım izniyle çalışılır. Kapalı ağda onay canlı bağlantı beklemez, düğüme yüklenen çevrimdışı tahsis belgesiyle yürür.
4. **Kişisel kayıtlar.** Kişisel AI Contacts, AI Drive ve AI Mail kayıtlarından hangilerinin kuruma aktarılacağını kişi tek tek seçer. Seçilmeyenler kişisel alanında kalır.

## Gece çalışan iş hangi şirket adına yürür?

**Oturumda sizin adınıza çalışan ajan** sizinle aynı şirket ve işlem sınırlarına uyar. Başka bir şirkette yeni belge üretecek veya mali sonuç doğuracak bir adım için şirketi teyit etmenizi ister. Özerklik düzeyi, vermediğiniz bir yetkiyi ajana kazandırmaz.

**[Otomasyon](../urunler/otomasyon.md)** ise işin şirketini ve yetkisini kendi tanımından alır. Mobilya A.Ş. için pazartesi 09.00’a kurduğunuz kontrol, siz başka bir şirkette çalışırken veya oturumunuz kapalıyken de Mobilya A.Ş. adına yürür. Onay gereksinimini akışın kuralları ve şirket politikası belirler. Üst çubuktaki seçiminiz bu kararı etkilemez.

| İşlem kaynağı | Şirket ve yetki nasıl belirlenir? |
|---|---|
| Sıfırdan başlattığınız işlem | Çalışma şirketiniz ve o şirketteki güncel haklarınız kullanılır. |
| Mevcut kayıt | Kaydın sahibi olan şirket ve o kayıttaki işlem yetkiniz kontrol edilir. |
| Sizinle çalışan ajan | İşleminize ait bağlam ve ajana devrettiğiniz sınırlı yetki birlikte uygulanır. |
| Zamanlanmış akış | Kuraldaki şirket ve çalıştıran kimlik esas alınır. |
| Olayla başlayan akış | Kaynak olayın doğrulanmış şirketi kuralın izin verdiği kapsamla eşleşmelidir. |
| [Kuyrukta bekleyen iş](olay-ve-isleme-altyapisi.md) | Şirket verisine dokunan işin şirketi korunur. Kişisel ve sistem olayları şirket seçimi gerektirmez. Çalıştırma anında yetki ve gerekli onaylar yeniden doğrulanır. |

## Her uygulama yalnızca ihtiyacı olan bilgiyi sorar

Çalışma bağlamı, o anda kimin adına ve hangi koşullarda işlem yaptığınızı belirler. [Rebirth Login](../urunler/login.md) kimliğinizi doğrular. Uygulama, yaptığı işe göre gereken seçimleri sunar.

| Uygulama | Çalışma bağlamı |
|---|---|
| [ERP](../urunler/erp.md) | Şirket, gerektiğinde işletme, şube ve mali dönem |
| [POS](../urunler/pos.md) | Tek şirkete bağlı mağaza kasası (terminal) ve vardiya. Başka bir şirketi alıcı olarak seçmek satıcı şirketi değiştirmez. |
| [CMS](../urunler/cms.md) | Yönetilen site ve çalışma ortamı |
| [HR](../urunler/hr.md#gecis) | Her istihdam tek şirkete bağlıdır. Grup listesinde açılan işlem kaydın şirketinde yürür. Yeni işe giriş çalışma şirketinde başlar. |
| [WORK](../urunler/work.md#ekip) | Projenin sahibi olan şirket ve proje rolü. Ortak listeden başka bir şirketin görevini tamamlamak çalışma şirketinizi değiştirmez. Yeni proje çalışma şirketinizde başlar. |
| [AI Mail](../urunler/ai-mail.md) | Kişisel posta kutusu için şirket üyeliği gerekmez. Kurumsal kutuda ilgili şirketin izinleri geçerlidir. |

Bu ortak yetenek sistem çekirdeğinde yer alır ve ayrı lisans gerektirmez. CMS kullanmak için ayrıca ERP edisyonu satın almanız veya mali yıl seçmeniz gerekmez. [Store](../urunler/store.md) üzerinden uygulama hakkı edinmek de tek başına şirket verilerine erişim sağlamaz.

## Mali yıl değiştiğinde

Mali yıl, şirketin takviminde bir kayıttır. Yeni yılda aynı veritabanıyla çalışmaya devam edersiniz. [ERP’de aralık faturasının ocak tahsilatıyla nasıl eşleştiğini görün.](../urunler/erp.md#aralıkta-kesilen-fatura-ocakta-gelen-ödeme)


---

[Sistem çekirdeği](cekirdek.md) · [Yönetim Merkezi](../urunler/yonetim.md) · [Rebirth Login](../urunler/login.md) · [Tezgâh](tezgah.md)
