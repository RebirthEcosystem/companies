# Sistem çekirdeği

20 Aralık 2026 · Kısa tanıtımdan

**[Rebirth Hesabı](../urunler/hesap.md)** — Her şirket kullanıcısı bir hesaba bağlıdır. Rebirth Hesabı şirket üyeliği olmadan da kullanılabilir. Kapalı ağda yerel hesap kullanılır.

**[Rebirth Login](../urunler/login.md)** — Geçerli oturumla yetkili olduğunuz uygulamalara ve kayıtlara doğrudan ulaşırsınız. Yalnızca gerekli seçimler gösterilir.

**Hesap türleri** — Kişisel hesap (sahibi kişidir), yönetilen hesap (şirket alan adını doğrular ve hesapları yönetir) ve kapalı ağdaki yerel hesap.

**Üyelik ve yetki** — Kişinin şirketle ilişkisini, rollerini ve şirket içinde yapabileceği işlemleri düğümde tutar.

**[Tenant ve şirket](sirket-yapisi-ve-calisma-baglami.md)** — Her kurumsal müşterinin ayrı bir veritabanı vardır. Şirketler kendi kayıtlarını korur ve yalnızca açıkça belirlenen tanımları paylaşır.

**[Çalışma bağlamı](sirket-yapisi-ve-calisma-baglami.md)** — **Çok şirketli görüntüleme, tek şirketli işlem.** Ortak kutular ve özetler yetkili olduğunuz şirketleri birlikte gösterebilir. Sıfırdan başlatılan işlem çalışma şirketinize, mevcut kayıt üzerindeki işlem kaydın şirketine aittir. Bir kaydı açmak çalışma şirketinizi değiştirmez. Grup raporları salt okunurdur.

**[Olay ve İşleme Altyapısı](olay-ve-isleme-altyapisi.md)** — Bir uygulamada gerçekleşen olayı ilgilenen hizmetlere iletir. Örneğin Login yeni cihazdan girişi kaydeder, Bildirim Merkezi hesap sahibine nasıl ulaşılacağını belirler.

**[İş kuyruğu ve zamanlayıcı](olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır)** — Arka plan işlerini her işlemin kendi tekrar politikasına göre yürütür. Kritik bir uyarıyı izin verilen sınırda yeniden deneyebilir. Her denemede işin kapsamını korur, yetkileri ve gerekli onayları yeniden kontrol eder. Sonucu belirsiz bir ödemeyi tekrarlamaz, mümkünse bankadan durumunu sorgular. Sonuç doğrulanamazsa [Otomasyon hizmeti](hizmetler.md) yetkili kişiye inceleme görevi atar.

**[Gizli Anahtarlar](gizli-anahtarlar.md)** — Sistemin ve bağlantıların kullandığı teknik sırları çalıştıkları ortamda korur. Kişisel [AI Identity](../urunler/ai-identity.md) kasanızı açmadan yetkili şirket bağlantıları çalışabilir.

**[Sistem Sağlığı](sistem-sagligi.md)** — Düğüm ve hizmetlerdeki aksaklıkları izler. Teknik kesintinin bitişini ve etkilenen işlerin tamamlanmasını ayrı ayrı takip eder. [Node Admin](node-admin.md) üzerinden teknik müdahaleleri yönetir, [Rebirth Status](status.md) üzerinden [genel hizmet durumunu](sistem-sagligi.md#rebirth-status) izlersiniz.

[Ürün haritası](../README.md)
