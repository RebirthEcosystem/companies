# Ortak dosya hizmeti

**Teklifin eki, çalışanın özlük belgesi, iş emrinin çizimi: dosya nerede durur, hangi sürümü kullanılır, ne zaman imha edilir?**

23 Aralık 2026 · [Ortak hizmetler](hizmetler.md) · [Rebirth AI Files](../urunler/ai-files.md) · [Rebirth Business](../README.md)

Katman 2’deki bu hizmeti bütün uygulamalar kullanır. **Ayrı bir ürün değildir, her kurulumda bulunur.** Yalnız HR kullanan bir şirket özlük belgelerinde saklama süresi ve imha uygular; Destek Masası talebe ek alır; MRP üretim iş emrine çizim bağlar. Yapay zekâ kapalıyken de çalışır. [Depolama kapasitesi](lisans-sistemi.md#kapasite) kurulumun nerede barındırıldığına bağlıdır.

## Ortak yetenekler ve uygulama yetenekleri

| Ortak dosya hizmeti | [Rebirth AI Files](../urunler/ai-files.md) uygulaması |
|---|---|
| Dosya seçme, yükleme ve kayda bağlama | Kişisel ve ekip kitaplıklarında gezinme |
| Sürüm ve kullanılan sürümün sabitlenmesi | [Dosya Kâhyası](../urunler/ai-files.md#yardım) ve akıllı dosyalama |
| Erişim ve kullanım defteri | [Dosya Soy Ağacı](../urunler/ai-files.md#dosya-soy-ağacı) ve [Zaman Çizgisi](../urunler/ai-files.md#zaman-çizgisi) |
| Koruma, saklama süresi ve yasal bekletme | [Dosya Talep Odası](../urunler/ai-files.md#dosya-talep-odası) ve akıllı koleksiyonlar |
| İnsan onayıyla kalıcı imha | [Paylaşım önizlemesi](../urunler/ai-files.md#paylaşmadan-önce-alıcının-göreceği-dosyayı-inceleyin) |
| Dışarıdan gelen dosyanın taranması | Belge karşılaştırma ve güncellik radarı |
| Olağandışı dosya hareketinin tespiti | Olayın incelenmesi ve [kurtarma provası](../urunler/ai-files.md#olağandışı-hareket-ve-kurtarma) |
| Belge kesinleştirme: imza, doğrulama ve zaman damgası | — |

<a id="yuzeyler"></a>

## Dosyaya nereden ulaşırsınız?

| Ekran | Ne için? |
|---|---|
| Ortak seçici | ERP ürün kartında, CMS sayfasında veya destek talebinde uygun dosyayı seçer ya da yüklersiniz. |
| Kaydın dosyaları | Açık faturanın veya görevin belgelerini görürsünüz. |
| Dış teslim ekranı | Bayi, dış katılımcı veya davet ettiğiniz mimar yalnız istenen dosyayı yükler. Şirket kitaplıklarını görmez. |
| [Rebirth AI Files](../urunler/ai-files.md) | Bütün dosyalarınız üzerinde çalışırsınız. |

Dış teslim daveti AI Files’ı açmaz. Şirkette ayrıca yetkisi olan kişi kendi yetkisiyle girer.

## Kayıt dosyayı nasıl kullanır?

Uygulama, kaydın hangi dayanağı istediğini ve ne zaman kesinleşeceğini belirler. Dosya kayda bağlanırken kullanım kaydı da aynı anda oluşur; biri olmadan öteki tamamlanmaz. Sonradan ekleme ve değiştirme de böyledir. Önizlemek veya seçimden vazgeçmek kullanım kaydı oluşturmaz.

Uygulamalar kendi iş bilgilerini tutar: sayfadaki yerleşim, faturadaki satır, e-postadaki ek. Dosyanın kimliği, sürümü, erişimi ve koruması için tek asıl kayıt bu hizmettedir. Gerekli sürüm korunamıyorsa kesinleşme durur. Dosya sonradan değişse de kesinleşmiş kayıt kendi sürümünü gösterir.

Bir dosyanın birden çok koruma nedeni olabilir: kesinleşmiş fiş, saklama süresi, hukuki koruma. Her birinin kaynağı ve denetlenebilir bir sona erme koşulu vardır; biri sona erdiğinde ötekiler sürer. Koruma, onu gerektiren işlemle birlikte başlar: fiş kesinleşirken, teklif gönderilirken, sayfa yayımlanırken. Dış sistemdeki işlemin sonucu belirsizse koruma kalır ve inceleme açılır. Saklama süresinin yasal alt sınırı [ülke paketinden](yerellestirme.md) gelir, gerisini şirketin yetkilisi belirler. Bu kural [Yapılandırma’da](yapilandirma.md) belge türü başına bir kez tanımlanır; HR ve Servis Yönetimi gibi uygulamalar aynı kuralı kullanır. Uygulamanın eski bir sürüme dönebilmesi, o sürümün süresiz saklanacağı anlamına gelmez.

**Dışarıdan gelen dosya** (e-posta eki, portal yüklemesi, tedarikçi raporu) güvenlik taraması bitmeden kayda bağlanmaz ve açılmaz.

**Her şirketin dosyası kendisindedir.** Bir şirketin kaydı başka şirketin dosyasına bağlanmaz. Grup içi işlemde her şirket kendi nüshasını saklar.

**Kalıcı imha** ayrı yetki ve insan onayı ister. Bütün korumalar ve tarihsel kullanımlar denetlenir. Koruma durumu doğrulanamıyorsa imha başlamaz, sağlayıcı sonucu doğrulayamıyorsa tamamlanmış görünmez. İş kaydında imhanın durumu, tarihi ve dayandığı kural kalır; tam kanıt [Denetim](denetim.md)’dedir. İkisinde de dosya adı ve içerik bulunmaz. Kanıt, bu hizmet çalışmıyorken de okunur. [Silme ve imha adımları](../urunler/ai-files.md#bağlantıyı-kaldırmak-arşivlemek-ve-imha-etmek)

<a id="imza"></a>

## İmza ve kayıtlı elektronik posta

İmza, doğrulama ve zaman damgası ortak dosya hizmetinin belge kesinleştirme yeteneğidir. İmza talebini ve sırasını kaynak uygulama ile Karar ve Onay yönetir. Kayıtlı elektronik posta gönderimi [İletişim Merkezi](../urunler/iletisim.md#kayıtlı-elektronik-posta)’nin kanalıdır. [Sahiplik tablosu](hizmetler.md#imza)

[Ortak hizmetler](hizmetler.md) · [Denetim](denetim.md) · [Rebirth AI Files](../urunler/ai-files.md)
