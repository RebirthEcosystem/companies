# Rebirth Gizli Anahtarlar

**Kargo bağlantısını bir kez kurun. Ekibiniz gönderileri sorgulasın, API anahtarı ekranda dolaşmasın.**

20 Aralık 2026 · [Sistem çekirdeği](cekirdek.md) · [Rebirth Business](../README.md)

Mobilya A.Ş. kargo hesabını bağladığında satış ekibi gönderinin durumunu siparişten, destek ekibi müşteri talebinden takip eder. İki ekibin de kargo şirketinin API anahtarını bilmesi gerekmez. Durum sorgulama izni, gönderi oluşturma veya iptal etme yetkisi vermez.

<img src="gorseller/anahtar-baglanti.svg" width="760" alt="Mobilya A.Ş. BG-01 kargo bağlantısında anahtar maskeli. Son sınama, son kullanım ve durum sorgulama izni görünüyor.">

## İlk bağlantınızı kurarken

[Bağlantılarım](../urunler/baglantilarim.md) ekranında sağlayıcıyı seçin, bağlantının kime ait olduğunu belirleyin ve sağlayıcının istediği doğrulamayı tamamlayın. Yetkili uygulamaları seçip bağlantıyı sınayın. **Gizli Anahtarlar ek kurulum veya lisans gerektirmez. AI Identity’yi kullanmadan da bağlantı kurabilirsiniz.**

Gizli Anahtarlar, uygulamaların ve bağlantıların kullandığı teknik parolaları, API anahtarlarını, erişim belirteçlerini ve gelen iletilerin kaynağını doğrulayan imza anahtarlarını koruyan ortak çekirdek hizmetidir.

| Nerede? | Ne yönetilir? |
|---|---|
| Gizli Anahtarlar | Gizli değer, sürümleri ve hangi hizmetin onu kullanabileceği |
| [Entegrasyon Merkezi](../urunler/entegrasyon.md) | Sağlayıcı, bağlantının sahibi, izinler ve gizli değere işaret eden referans |
| [Yapılandırma](hizmetler.md) ve [Bağlantılarım](../urunler/baglantilarim.md) | Değerin tanımlı olup olmadığı, bağlantı durumu, sınama ve yenileme seçenekleri |
| [Yönetim Merkezi](../urunler/yonetim.md) | Şirket bağlantısını kimlerin yönetebileceği ve hangi hizmetlerin kullanabileceği |

Bağlantının çalıştığı ortam saklama yerini belirler. Müşteri düğümündeki bağlantının sırrı o düğümde kalır. Bulutta çalışan bağlantının sırrı ilgili bulut hizmetinin yetkili alanında korunur. İki şirket aynı sağlayıcı hesabını kullansa bile bağlantılarını ve izinlerini ayrı yönetir.

## AI Identity ile farkı

**Belirleyici olan, bilginin ne için kullanıldığıdır.** Bir API anahtarını geliştirici kendi kasasında saklayabilir. Bir uygulamanın gece çalışırken kullandığı bağlantı anahtarı ise teknik sır olarak yönetilir. Kasa kaydı oluşturmak bir uygulamaya o kaydı kullanma izni vermez.

<img src="gorseller/anahtar-ayrim.svg" width="760" alt="Kargo portalında desteklenen web oturumunu AI Identity yönetir. Resmî API bağlantısı için Entegrasyon Merkezi, Gizli Anahtarlar hizmetini kullanır.">

| Örnek | [Rebirth AI Identity](../urunler/ai-identity.md) | Gizli Anahtarlar |
|---|---|---|
| Kargo | Kurumsal kasadaki portal hesabı ve desteklenen izole web oturumu | BG-01 bağlantısının API anahtarı |
| Kişisel e-posta | Kişinin kasasına kaydettiği giriş parolası | [AI Mail](../urunler/ai-mail.md) için sağlayıcının verdiği kişisel erişim belirteci |
| Yazılım geliştirme | Geliştiricinin sakladığı özel erişim bilgileri | Gelen webhook iletilerini doğrulayan hizmet anahtarı |

İki alan arasında gizli değerler kendiliğinden kopyalanmaz. AI Identity kasasının anahtarları kendi güvenlik alanında kalır. Bir ajan desteklenen web panelinde işlem yaptırdığında oturumu AI Identity yönetir. Resmî API üzerinden sorgu yaptığında ise yetkili bağlantı kullanılır. Her iki yolda da ajan yalnızca izin verilen sonucu alır.

## Saat 03.00’te kim oturum açıyor?

Mobilya A.Ş. her gece banka hareketlerini ERP’ye alır. Muhasebe ekibinin bilgisayarları kapalıdır. [Zamanlayıcı](olay-ve-isleme-altyapisi.md) işi başlattığında Rebirth, şirketin hizmet kimliğini ve banka bağlantısının güncel izinlerini kontrol eder. Kişisel kasalar kilitli kalır.

<img src="gorseller/anahtar-gece.svg" width="760" alt="Gece 03.00’te şirketin hizmet kimliğiyle banka hareketleri okunur. Kişisel oturum açılmaz, ödeme yetkisi verilmez.">

Çalışan ayrıldığında kurumsal bağlantının izinleri ve geçerliliği sürüyorsa iş devam eder. Akış kişisel bir izne dayanıyorsa bu izin kalktığında ilgili adım durur. Sorumluyu değiştirmek eski çalışanın erişimini yeni kişiye devretmez.

## Anahtarı değiştirmeden önce etkisini görün

Bir SMS anahtarını yenileyeceksiniz. Aynı bağlantı üzerinden 37 tahsilat hatırlatması ve 12 destek mesajı bekliyor. Dört otomasyon akışı da bu bağlantıyı kullanıyor. Güvenlik uyarıları için kritik kanal olduğunu yenilemeden önce görüyorsunuz.

<img src="gorseller/anahtar-etki.svg" width="760" alt="Örnek SMS bağlantısında 49 bekleyen SMS, dört etkin akış ve kritik güvenlik bildirimleri ayrı gösteriliyor.">

**Şirket sahibi dahil hiçbir kullanıcı kaydedilmiş teknik sırrı yönetim ekranından yeniden okuyamaz veya kopyalayamaz.** Yetkili yönetici ne zaman kullanıldığını, son sınamanın sonucunu ve etkilenen hizmetleri görebilir. İşlem geçmişi kimin hangi bağlantıda ne yaptığını gösterir. Anahtarın açık değeri olaylara, hata mesajlarına ve denetim kayıtlarına yazılmaz.

## Planlı yenileme ve acil iptal

<img src="gorseller/anahtar-yenileme.svg" width="760" alt="Planlı yenilemede yeni anahtar sınanır. Sızıntı şüphesinde önce kullanım durdurulur, sağlayıcıdaki iptal doğrulanır ve etkilenen işler incelenir.">

**Planlı yenilemede** sağlayıcı iki anahtarın birlikte geçerli olmasına izin veriyorsa yenisini tanımlayıp sınayın. Yeni anahtarı etkinleştirdikten sonra eskisini devreden çıkarın. Uygulamalar bağlantı referansını kullanmaya devam eder. Her akışı tek tek düzenlemeniz gerekmez.

**Sızıntı şüphesinde** etki incelemesini beklemeden eski anahtarın Rebirth’te kullanımını durdurun. Sağlayıcı tarafındaki iptali de doğrulayın. Rebirth’te erişimi kesmek başka bir yerde alınmış kopyayı kendiliğinden geçersiz kılmaz.

Yeni anahtar hazır olduğunda etkilenen işleri inceleyin. Anahtar yenilemek bekleyen bütün gönderimleri baştan başlatmaz. Her işlem için önceki sonuç, güncel yetki, gerekli onaylar ve [tekrar politikası](olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır) dikkate alınır.

### Düğümdeki anahtara erişilemiyorsa

Düğüm teknik sırları açamadığında ilgili işler bekler. Düğüm yöneticisi [Node Admin](node-admin.md) üzerinden [sağlık uyarısını](sistem-sagligi.md) ve etkilenen hizmetleri görür. Sır gerektirmeyen işler kendi koşulları uygunsa devam eder. Bu durumda kişisel kasanızı açmanız veya Rebirth Hesabı parolanızı sıfırlamanız gerekmez.

[Çekirdek](cekirdek.md) · [Bağlantılarım](../urunler/baglantilarim.md) · [AI Identity](../urunler/ai-identity.md) · [Ürün haritası](../README.md)
