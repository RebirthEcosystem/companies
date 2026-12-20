# Katman 1 · Sistem çekirdeği

**İki şirketin işlerini aynı ekranda izleyebilirsiniz. Her işlem kendi şirketinin yetkileriyle yürür.**

20 Aralık 2026 · [Rebirth Business](../README.md) · [Katman 2 · Ortak hizmetler](hizmetler.md)

Elif, Mobilya A.Ş. için teklif hazırlarken Servis A.Ş.’ye gelen bir destek talebini açıyor. Yanıtı Servis A.Ş.’nin yetkili hesabından gönderiyor. Teklife döndüğünde çalışma şirketi hâlâ Mobilya A.Ş. Gönderim sırada beklerken Elif başka bir şirkete geçse bile yanıtın ait olduğu şirket değişmiyor.

Rebirth bu sürekliliği uygulamaların paylaştığı sistem çekirdeğiyle sağlar. Çekirdek kimliği doğrular, işlemin kapsamını korur ve arka planda yürüyen işi izler. Kişisel kullanımda veya sistemin kendi bakım işlerinde gereksiz bir şirket seçimi istemez.

<img src="gorseller/cekirdek-haritasi.svg" width="760" alt="Hesap ve Login oturumu doğrular. Üyelik, yetki ve kayıt bağlamı birlikte denetlenir. Olaylar ilgili hizmetlere ulaşır, kuyruk işi aynı kapsamda yürütür. Gizli Anahtarlar ve Sistem Sağlığı süreci destekler.">

## Kim giriş yaptı, hangi işlemi yapabilir?

**[Rebirth Hesabı](../urunler/hesap.md)** — Her şirket kullanıcısı bir hesaba bağlıdır. Rebirth Hesabı şirket üyeliği olmadan da kullanılabilir. Kapalı ağda yerel hesap kullanılır.

**[Rebirth Login](../urunler/login.md)** — Geçerli oturumla yetkili olduğunuz uygulamalara ve kayıtlara doğrudan ulaşırsınız. Yalnızca gerekli seçimler gösterilir.

**[Hesap türleri](../urunler/hesap.md)** — Kişisel hesap (sahibi kişidir), yönetilen hesap (şirket alan adını doğrular ve hesapları yönetir) ve kapalı ağdaki yerel hesap.

**[Üyelik ve yetki](../urunler/yonetim.md)** — Kişinin şirketle ilişkisini, rollerini ve şirket içinde yapabileceği işlemleri düğümde tutar.

Bir oturumun açık olması, her uygulamayı kullanma veya her belgeyi görme hakkı vermez. [Lisans Denetimi](lisans-denetimi.md) kuruluşun ticari hakkını değerlendirir. Çekirdek, kişinin üyeliğini ve işlem yetkisini doğrular.

## Birden fazla şirketle çalışırken

**[Tenant ve şirket](sirket-yapisi-ve-calisma-baglami.md)** — Her kurumsal müşterinin ayrı bir veritabanı vardır. Şirketler kendi kayıtlarını korur ve yalnızca açıkça belirlenen tanımları paylaşır.

**[Çalışma bağlamı](sirket-yapisi-ve-calisma-baglami.md)** — **Çok şirketli görüntüleme, tek şirketli işlem.** Ortak kutular ve özetler yetkili olduğunuz şirketleri birlikte gösterebilir. Sıfırdan başlatılan işlem çalışma şirketinize, mevcut kayıt üzerindeki işlem kaydın şirketine aittir. Bir kaydı açmak çalışma şirketinizi değiştirmez. Grup raporları salt okunurdur.

| Elif’in yaptığı işlem | Geçerli kapsam |
|---|---|
| Ortak kutuya bakar | Yetkili olduğu şirketlerin taleplerini birlikte görür. |
| Açık talebi yanıtlar | Talebin şirketi ve yetkili gönderen hesabı kullanılır. |
| Sıfırdan fatura açar | Formda çalışma şirketi gösterilir. |
| Diğer şirkete ait siparişten fatura oluşturur | Şirket farkı açıkça gösterilir. Yetki doğrulanır ve Elif işlemi onaylar. |

## Ekran kapandıktan sonra

**[Olay ve İşleme Altyapısı](olay-ve-isleme-altyapisi.md)** — Bir uygulamada gerçekleşen olayı ilgilenen hizmetlere iletir. Örneğin Login yeni cihazdan girişi kaydeder, Bildirim Merkezi hesap sahibine nasıl ulaşılacağını belirler.

**[İş kuyruğu ve zamanlayıcı](olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır)** — Arka plan işlerini her işlemin kendi tekrar politikasına göre yürütür. Kritik bir uyarıyı izin verilen sınırda yeniden deneyebilir. Her denemede işin kapsamını korur, yetkileri ve gerekli onayları yeniden kontrol eder. Sonucu belirsiz bir ödemeyi tekrarlamaz, mümkünse bankadan durumunu sorgular. Sonuç doğrulanamazsa [Otomasyon hizmeti](hizmetler.md) yetkili kişiye inceleme görevi atar.

Arka planda işin kimin adına yürüdüğü de korunur. Kişisel yetki, görev sahibinin ayrılmasıyla şirket yetkisine dönüşmez. Kurumsal iş ise açıkça tanımlı hizmet kimliği ve geçerli izinlerle yürür.

## Bağlantılar ve hizmet sürekliliği

**[Gizli Anahtarlar](gizli-anahtarlar.md)** — Sistemin ve bağlantıların kullandığı teknik sırları çalıştıkları ortamda korur. Kişisel [AI Identity](../urunler/ai-identity.md) kasanızı açmadan yetkili şirket bağlantıları çalışabilir.

**[Sistem Sağlığı](sistem-sagligi.md)** — Düğüm ve hizmetlerdeki aksaklıkları izler. Teknik kesintinin bitişini ve etkilenen işlerin tamamlanmasını ayrı ayrı takip eder. [Node Admin](node-admin.md) üzerinden teknik müdahaleleri yönetir, [Rebirth Status](status.md) üzerinden [genel hizmet durumunu](sistem-sagligi.md#rebirth-status) izlersiniz.

[Katman 2’de bir teklifin onaydan teslimata yolculuğu](hizmetler.md) · [Ürün haritası](../README.md)
