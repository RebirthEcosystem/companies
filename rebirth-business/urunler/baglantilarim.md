# Rebirth Bağlantılarım

**Hangi hesap bağlı, kim kullanıyor, bağlantıyı kaldırırsanız ne durur?**

23 Aralık 2026 · [Rebirth Business](../README.md) · [Ortak çalışma deneyimi](../platform/deneyim.md)

Bağlantılarım, [Entegrasyon Merkezi](entegrasyon.md) üzerinden çalışan hesapları, hatları ve izinleri yönettiğiniz ortak ekrandır. Bir bağlantıyı açtığınızda sahibini, bağlantıyı kuran kişiyi, kullanan uygulamaları, son işlemleri ve tüketimi görürsünüz.

<img src="gorseller/baglantilarim-liste.svg" width="720" alt="Yazılım A.Ş. şirket bağlantılarında mesajlaşma ve banka bağlantıları etkin. Kargo hesabının yetkisinin yenilenmesi gerekiyor. Kişisel bağlantılar ayrı sekmede.">

Kişisel bağlantılarınızı [Rebirth Hesabı](hesap.md) üzerinden açarsınız. Şirket bağlantılarını yönetmek için [Yönetim Merkezi](yonetim.md) içindeki **Bağlantılar** bölümünü kullanırsınız. Her iki giriş de Bağlantılarım ekranını ilgili kapsamda açar.

## Kişisel hesap ve şirket hesabı

Kendi bulut depolama hesabınızı **Kişisel bağlantılarım** bölümünden yönetirsiniz. Yazılım A.Ş.’nin destek hattı ve kargo hesabı **Şirket bağlantıları** bölümünde görünür. Bir şirkette çalışmanız, kişisel dosyalarınızı şirket uygulamalarına açmaz.

[Store](store.md) üzerinden bir bağlayıcı kurduktan sonra **Bağlantı ekle** ile hesabı seçer, hangi kapsamda kullanılacağını belirler ve bağlantıyı sınarsınız. Aynı sağlayıcı hesabını ikinci bir şirket için kullanırken o şirket adına ayrı bir bağlantı kurarsınız.

### Bağlantı anahtarını kim görebilir?

Kişisel bağlantıda erişim izni size, şirket bağlantısında ilgili şirkete bağlıdır. [Gizli Anahtarlar](../platform/gizli-anahtarlar.md) her bağlantının teknik erişim bilgisini kendi kapsamında korur. Yönetim ekranında kayıtlı değer gösterilmez. Yetkiniz varsa bağlantıyı sınayabilir, yenilemenin etkisini inceleyebilir veya kullanımı durdurabilirsiniz. [AI Identity](ai-identity.md) kasanıza kaydettiğiniz parola bağlantıya otomatik aktarılmaz.

### Bulut depolama hesabını depolama hedefi seçerken

[Rebirth AI Files](ai-files.md#dosyanın-nerede-tutulacağını-siz-seçin) için hesabı ve sahiplik alanını seçersiniz. Sürüm koruması, dış paylaşım, saklama, kurtarma ve imha koşullarını inceleyin. Bağlantıyı kesmeden önce etkilenecek kullanımları kontrol edin. Zorunlu korumayı sağlayamayan bir hedef, kesinleşecek dayanak için kullanılamaz. Kısıtlı ve kapalı ağdaki düğümlerde dış depolama bağlantısı açılmaz.

## Aynı hatla farklı işler

Yazılım A.Ş.’nin mesajlaşma hattında her uygulama, ajan ve otomasyon kuralına ayrı izin verebilirsiniz. Örneğin satış ekibinin mesaj gönderebilmesi, destek görüşmelerinin tamamını okuyabileceği anlamına gelmez.

| Kullanıcı veya uygulama | Örnek izin | Sınır |
|---|---|---|
| Destek Masası | Destek mesajlarını alır ve yanıtlar. | Yalnızca yetkili ekibin görüşmelerini açar. |
| [CRM](crm.md#ilk-temas) | Hazırlanan teklifi CRM fırsatından İletişim Merkezi ile gönderir. | Destek görüşmesini devralamaz. |
| Destek ajanı | İzin verilen mesajdan yanıt taslağı hazırlar. | Taslağı müşteriye gönderemez. |
| Teknik destek kuralı | Gelen mesajla yönlendirme başlatır. | Hat ayarlarını değiştiremez. |

Bir işlem için bağlantı izni, işlemi yapan kişinin veya ajanın yetkisi ve lisans hakları birlikte kontrol edilir. İzni daraltabilir veya geri çekebilirsiniz.

## Bir bağlantı aksadığında

Kargo hesabının yetkisi sona erdiğinde, bağlantı kartından son başarılı işlemi ve hata nedenini inceleyin. **Yetkiyi yenile** ile hesabı yeniden doğrulayın. İşlem geçmişinde, hangi gönderiler için sağlayıcıdan yanıt alındığını kontrol edin. Bağlantıyı yenilemek kargo kaydını yeniden oluşturmaz. [Tekrar politikası](../platform/olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır) kapsamında önce mevcut gönderinin durumunu doğrulayın.

Bağlantının yeniden çalışması, bekleyen tüm gönderimlerin tamamlandığı anlamına gelmez. [Sistem Sağlığı](../platform/sistem-sagligi.md) üzerinden olayın etkisini, ilgili uygulamadan işlem sonuçlarını izleyebilirsiniz.

## Kurumsal akışta kişisel bağlantı kullanılırsa

Şirket adına çalışan [otomasyonlar](otomasyon.md) için şirket bağlantısını seçin. İstisna olarak kişisel posta kutusu seçerseniz kurulum sırasında hangi adımın bu kişiye bağlı olduğunu görürsünüz. Kişi şirketten ayrılırsa bu adımdaki gönderim durur. Yetkili yönetici, devir sırasında ilgili adımı uygun bir şirket bağlantısına bağlayabilir. Kişisel kutu veya erişim izni şirkete aktarılmaz.

### Bağlantının sorumlusu veya hesabı değişirse

Sorumluyu değiştirdiğinizde bağlı hesap aynı kalır. Bağlantıyı başka bir hesaba geçirmek ayrı bir işlemdir: yeni hesabı bağlar, verdiği izinleri ve etkilenecek akışları görür, kullanımı yeniden onaylarsınız. Eski izinler yeni hesaba kendiliğinden geçmez. Yetkisi yakında bitecek bağlantılar için sorumluya önceden haber gider.

## Kaldırmadan önce etkisini görün

<img src="gorseller/baglantilarim-etki.svg" width="720" alt="Mesajlaşma hattını kaldırmadan önce Destek Masası, CRM ve teknik destek kuralında hangi işlemlerin duracağı gösteriliyor.">

Satış ekibi artık bu hattı kullanmayacaksa yalnızca CRM’in gönderme iznini kaldırabilirsiniz. Destek Masası mesaj almaya ve teknik destek kuralı çalışmaya devam eder. Hattı tamamen kapatacaksanız etkilenen uygulamaları ve kuralları önce başka bir bağlantıya geçirebilirsiniz.

---

[Entegrasyon Merkezi](entegrasyon.md) · [Veri Entegrasyon Stüdyosu](veri-entegrasyon-studyosu.md) · [Hub](hub.md) · [Ürün haritası](../README.md)
