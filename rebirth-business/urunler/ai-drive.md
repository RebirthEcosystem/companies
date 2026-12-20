# Rebirth AI Drive

**Bir dosya seçin. Nerelerde kullanıldığını ve değiştirdiğinizde nelerin etkileneceğini görün.**

20 Aralık 2026 · [Rebirth Business](../README.md)

Rebirth AI Drive, kişisel dosyalarınızı ve ekibinizin belgelerini düzenlediğiniz bağımsız dosya yönetim uygulamasıdır. ERP kullanmadan da kitaplıklar kurabilir, klasörlerinizi taşıyabilir, fotoğraflarınızı galeride inceleyebilir ve seçtiğiniz dosyaları paylaşabilirsiniz.

Aynı dosyayı bir ürün kartında, web kataloğunda ve satış teklifinde kullandığınızda Drive her bağlantıyı izler. Hangi kaydın en güncel fotoğrafı gösterdiğini, hangisinin belirli bir sürümü koruduğunu tek yerde görürsünüz.

<img src="gorseller/drive-gezgin.svg" width="720" alt="Pazarlama kitaplığındaki M2 sandalye klasöründe iki ürün fotoğrafı ve ölçü belgesi var. Seçili yeşil sandalye fotoğrafı üç yerde kullanılıyor.">

## Klasörlerinizi çalışma biçiminize göre düzenleyin

Pazarlama ekibi yeni koleksiyonun fotoğraflarını sürükleyip şirket kitaplığına bırakır. Galeride renkleri karşılaştırır, ayrıntılı listede dosyaları sıralar, seçtiği görselleri topluca ürünlerle eşleştirir. Bir fotoğrafı başka bir klasöre taşıdığında ürün kartındaki bağlantı korunur.

Kişisel alanınızda tuttuğunuz taslakla şirket kitaplığındaki onaylı belgeyi ayrı yönetirsiniz. Bir klasörü departmanla, tek bir dosyayı seçtiğiniz kişilerle paylaşabilirsiniz. Üst klasörden gelen izinleri ve taşıma sonrasında kimlerin erişim kazanacağını işlemden önce görürsünüz.

## ERP’de Gözat dediğinizde

[ERP](erp.md) ürün kartında **Gözat** düğmesine bastığınızda Rebirth AI Drive seçim için açılır. M2 sandalye klasöründen yeşil modeli önizleyip **Bu görseli kullan** seçeneğine basarsınız. Ürün kartında hemen küçük bir önizleme belirir.

<img src="gorseller/drive-secici.svg" width="720" alt="Gözat ile açılan AI Drive’dan M2-yesil.jpg seçiliyor. ERP alanına yalnızca D-1048 kimliği, küçük önizleme ve dosya adı dönüyor.">

**Dosya yerinde kalır.** ERP alanına yalnızca dosya kimliği (`id`), küçük önizleme (`thumbnail`) ve dosya adı gelir. ERP bu referansla çalışır. Fotoğrafın aslını kendi deposuna kopyalamaz. Dosyayı açmak istediğinizde Drive, o anki şirket kapsamını ve erişim yetkinizi kontrol eder. Dosya kimliğini bilmek erişim sağlamaz.

[AI Mail’den](ai-mail.md#gelen-e-postadan-iş-kaydına) bir sözleşme ekini kaydederken şirketi, klasörü ve bağlanacak kaydı önizlersiniz. Onayınızla dosya Drive’a kaydedilir. İlgili kayda dosyanın referansı eklenir. Dosyayı paylaşmak kaynak yazışmayı paylaşmaz.

## Yeni fotoğraf nerelerde görünecek?

Fotoğrafçı yeşil sandalyeyi yeniden çekti. **Kullanım defteri** mevcut görselin bağlı olduğu kayıtları ve kullandıkları sürümleri gösterir. Yeni fotoğrafı yayımlamadan önce **etki önizlemesi** ile sonucu inceleyebilirsiniz.

<img src="gorseller/drive-surum.svg" width="720" alt="D-1048 dosyasının dördüncü sürümü yayımlandığında ERP ve CMS güncelleniyor. Gönderilmiş T-826 teklifi üçüncü sürümü koruyor.">

- **Güncel sürümü izleyenler** — Ürün kartı ve [CMS](cms.md) kataloğu dördüncü sürümü gösterir.
- **Sürümü sabitlenenler** — Deniz Otelcilik’e gönderilen T-826 teklifi, müşterinin gördüğü üçüncü sürümü korur.

Bir kayıttan bağlantıyı kaldırdığınızda diğer kullanımlar devam eder. Kesinleşmiş bir muhasebe kaydının dayanağını içeren klasörü silmek, o belgenin korumasını kaldırmaz. Arşiv, çöp kutusu ve geri yükleme işlemlerinde de dosyanın kullanım geçmişini izleyebilirsiniz.

## Dosyanın nerede tutulacağını siz seçin

**Rebirth AI Drive** kullanıcıların açtığı uygulamadır. **Rebirth Drive** ise uygulamanın ve diğer Rebirth ürünlerinin kullandığı standart dosya hizmetidir. Depolama hedefi değişse de dosya kimliğini, sürümleri, erişim izinlerini, dosya işlemlerini ve kayıtlarla bağlantıları Rebirth yönetir.

<img src="gorseller/drive-depolama.svg" width="720" alt="AI Drive, ERP, CMS ve Destek Masası ortak Rebirth Drive hizmetini kullanır. Dosyalar özel bulut sunucusunda, hibrit veya yerel ortamda ya da bağlı Google Drive hesabında tutulabilir.">

| Seçim | Dosya nerede tutulur? |
|---|---|
| Bulut | Rebirth Bulutu’nda, size ayrılmış özel sunucuda (dedicated). |
| Hibrit | Dosyanın içeriği kendi sunucunuzda kalır. Arayüz, dosya adı ve klasör bilgileri buluttadır. Dosyayı doğrudan kendi sunucunuzdan indirirsiniz. |
| Yerel | İçerik, dosya bilgileri ve yönetim arayüzü kendi düğümünüzde çalışır. |
| Google Drive | [Store](store.md) üzerinden isteğe bağlı bağladığınız Google Drive hesabı dosya içeriğini saklar. Dosyayı yine Rebirth AI Drive’dan seçer ve yönetirsiniz. |

Aynı holdingin iki şirketinde çalışsanız bile bir şirketteki dosyanın adı, önizlemesi ve kullanım geçmişi diğer şirkete kendiliğinden açılmaz. Bir iş kaydını görebilmek de hassas eklerini açma yetkisini otomatik olarak vermez.

Dosya önizlemesindeki [AI özetinde](../platform/rebirth-ai.md#bir-yanıtı-kimler-görebilir) yalnızca güncel kaynak izinlerinizin kapsadığı bilgiler görünür.

## Drive ve Meridian birlikte nasıl çalışır?

“Deniz Otelcilik’e hangi fotoğrafı gönderdik?” sorusunun yanıtı Drive’daki teklif bağlantısında ve sabitlenmiş sürümdedir. “Müşteri neden yeşil modeli seçti?” sorusu için [Meridian](meridian.md), yetkiniz kapsamındaki görüşme notlarını, seçenekleri ve kararı aynı belgeyle ilişkilendirir.

---

[Rebirth Business](../README.md) · [Ortak hizmetler](../platform/hizmetler.md) · [Hub](hub.md) · [Tezgâh](../platform/tezgah.md) · [Store](store.md)
