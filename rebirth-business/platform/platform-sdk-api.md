# Rebirth Platform SDK / API

**Yeni bir uygulamayı Rebirth’e bağladığınızda kullanıcılar aynı kimlikle giriş yapar, aynı aramadan kayıt bulur ve aynı karar kartıyla işlem onaylar.** API, uygulamaların ortak hizmetlerle nasıl konuşacağını tanımlar. SDK, geliştiricinin bu sözleşmeleri kendi uygulamasında kullanmasını kolaylaştırır.

20 Aralık 2026 · [Rebirth Business](../README.md) · [Store](../urunler/store.md)

## Bir destek talebinin yolculuğu

Bir müşteri teslim edilen sandalyenin fotoğrafını gönderiyor. [Destek Masası](../urunler/destek-masasi.md) talebin hangi ekibe gideceğini ve ne zaman yanıtlanacağını yönetir. Fotoğrafı ortak dosya hizmetinde saklar, kayda referansını bağlar. Temsilci talebi ortak aramayla bulur. Yeni bir inceleme gerektiğinde sorumlunun İşlerim listesine aynı kaydın bağlantısı gelir.

<img src="gorseller/sdk-talep.svg" width="800" alt="Destek Masası talebi, ortak SDK ve API ile çalışma deneyimine, hizmetlere ve sistem çekirdeğine bağlanır.">

Destek ekibi yalnızca kendi uygulamasıyla çalışabilir. Şirket ERP de kullanıyorsa yetkili temsilci talebe bağlı siparişi açabilir. Sipariş bağlantısının bulunması temsilciye siparişi değiştirme hakkı vermez.

## Uygulama kendini nasıl tanıtır?

Uygulamanın yetenek bildirimi hangi koşullarda çalıştığını ve ortak araçlara neler sunduğunu açıklar. Örneğin bir yapılandırma beyanında ayarın geçerli olduğu kapsam ve kimlerin değiştirebildiği yer alır.

| Bildirim | Destek Masası örneği |
|---|---|
| Çalışma bağlamı | Şirket ve destek ekibi. Mali dönem seçilmez. |
| Kayıt ve arama | Yetkili kullanıcıya talep numarası, konu ve kayda dönüş bağlantısı |
| Eylem ve izin | Talebi aç, ekibe ata, yanıt hazırla ve gönder ayrı yeteneklerdir. |
| Ayar ve olay | Yanıt süresi politikası ve süre yaklaşınca üretilen olay |
| Ortak deneyim | Home’da ekip özeti, İşlerim’de atanmış inceleme, Hub’da uygulama girişi |
| Ajan erişimi | Hangi eylemlerin kimin adına, hangi sınır ve onayla çağrılabildiği |

## İnsan ve ajan aynı işlemi kullandığında

**“#9042’yi teknik desteğe ata.”** Temsilci menüden seçtiğinde de yetkilendirilmiş ajan ekran açmadan çağırdığında da ortak eylem kataloğundaki aynı benzersiz işlem kodu kullanılır. Uygulama, kullanıcıya sunduğu her işlemi yetkili ajanın da çağırabileceği şekilde tanımlar.

[Çekirdek](cekirdek.md) şirketi ve yetkiyi doğrular. Uygulama hedef ekibin uygunluğunu kontrol eder. Ajanın devraldığı yetki ayrıca sınanır. İnsan kararı gerekiyorsa [ortak onay](karar-ve-onay.md) beklenir. [Denetim kaydı](denetim.md) işlemi kimin, kimin adına yaptığını gösterir. Ajanın bir komutu çağırabilmesi zorunlu insan kararını ortadan kaldırmaz.

Bu sözleşmeler [ortak hizmetleri](hizmetler.md) ve [çalışma deneyimini](deneyim.md) Rebirth uygulamalarına açar. Store’da ürün yayımlama ve ticari dağıtım yetkileri ayrıca yönetilir. SDK kullanımı üçüncü taraflara mağazada yayın hakkı vermez.
