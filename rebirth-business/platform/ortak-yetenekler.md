# Ortak yetenekler

**“Servis formunu bir yerde, bayi başvuru formunu başka yerde mi tasarlayacağım?”** Hayır. Form, ödeme, araç kaydı veya adres gibi her uygulamada karşınıza çıkan işler Rebirth’te bir kez kurulur. Uygulamalar aynı yeteneği kendi ekranlarında kullanır.

23 Aralık 2026 · [Formlar](#form) · [Ödeme alma](#odeme) · [Araç ve ekipman](#varlik) · [Adres ve harita](#adres) · [Müşteri alanı](#musteri-alani) · [Yorumlar](#yorum) · [Ek alan ve etiket](#ek-alan) · [Ortak hizmetler](hizmetler.md)

*Şirketler ve kayıtlar örnektir.*

Bunlar ayrı uygulama değildir, [Hub’da](../urunler/hub.md) kutucukları yoktur ve ayrıca satılmaz. Hangi uygulamayı kullanıyorsanız içinde hazır bulursunuz. İkinci bir uygulama eklediğinizde tanımlarınızı yeniden girmezsiniz.

<a id="form"></a>

## Aynı bilgiyi kaç farklı formla topluyorum?

<img src="gorseller/ortak-form.svg" width="800" alt="Site başvurusu, saha kontrol listesi ve memnuniyet sorusu aynı form yeteneğiyle toplanıyor. Yanıtlar CRM, Servis Yönetimi ve Destek Masası’nda ilgili kayda bağlanıyor.">

Formu bir kez hazırlar, nerede sorulacağını seçersiniz. Zorunlu alanları, koşullu soruları, dosya ekini, dilini ve aydınlatma metnini aynı ekranda belirlersiniz.

| Nerede sorulur? | Örnek | Yanıt nereye gider? |
|---|---|---|
| Sitede | [Teklif iste, bize yazın](../urunler/cms.md#formlar) | CMS, CRM veya Destek Masası |
| Bayi portalında | [Bayilik başvurusu](../urunler/b2b.md) | B2B’de inceleme |
| Sahada, internetsiz de | [Servis kontrol listesi](../urunler/servis-yonetimi.md#saha) | Servis iş emri |
| Şirket içinde | [İş isteme formu](../urunler/work.md), [çalışan anketi](../urunler/hr.md) | WORK görevi, HR özeti |
| Bir iş bitince | Talep sonrası memnuniyet sorusu, [eğitim anketi](../urunler/lms.md) | Destek Masası, LMS |

**Form bilgiyi toplar, işi uygulama yapar.** Teklif isteği kendiliğinden fırsat, başvuru kendiliğinden cari olmaz. Formu sonradan değiştirdiğinizde eski yanıtlar sorulduğu sürümle kalır. Gelen dosya güvenlik taramasından geçmeden açılmaz. İsimsiz ankette kimin ne yazdığı gösterilmez; yanıt sayısı kişiyi belli edecek kadar azsa sonuç açılmaz.

Sınav form değildir, soruları ve değerlendirmesi [LMS’tedir](../urunler/lms.md). Yazdırılan belgenin düzeni [Çıktı Merkezi’ndedir](../urunler/cikti.md).

<a id="odeme"></a>

## Müşteriden ödemeyi nasıl alırım?

Bayi portalda, müşteri sitede, servis müşterisi kapıda ödeyebilir. Vadesi gelen faturayı bir **ödeme bağlantısıyla** da gönderirsiniz. Hepsi aynı ödeme kaydını kullanır. Bu kayıt ödemenin yöntemini, tutarını, sağlayıcı referansını ve sonucunu tutar.

| Durum | Anlamı |
|---|---|
| Bekliyor | Müşteri henüz ödemedi |
| Onaylandı | Ödeme kuruluşu ödemeyi doğruladı |
| Sonuç belirsiz | Yanıt gelmedi. İlk referansla sorgulanır, ikinci çekim yapılmaz |
| Başarısız | Ödeme alınamadı, müşteri yeniden deneyebilir |
| İade edildi | Tamamı veya bir bölümü geri verildi |

**Ödeme bağlantısı** tutarı kaynak belgeden alır. Fatura bu arada ödendiyse bağlantı kapanır, aynı borç iki kez ödenmez. **Kart bilgisi Rebirth’e uğramaz**, müşteri onu ödeme kuruluşunun sayfasına yazar.

Ödeme kuruluşu ve sanal POS hesabınızı [Bağlantılarım’da](../urunler/baglantilarim.md) bir kez bağlarsınız, yetki verdiğiniz uygulamalar aynı bağlantıyı kullanır. Mağazadaki kart cihazı ve mali cihaz [POS’un](../urunler/pos.md) kendi bağlantısıyla çalışır, sonucu aynı ödeme kaydına düşer. Alacağı kapatmak, komisyonu işlemek ve paranın bankaya geçtiğini doğrulamak ERP’nin ya da harici ERP’nizin işidir. **Ödemenin onaylanması ile paranın hesaba geçmesi ayrı durumlardır.**

<a id="varlik"></a>

## Araç 04 bugün kimde?

Araç, bilgisayar, kalıp veya toplantı odası için tek **varlık kartı** vardır. Kartta nerede olduğunu, kimde olduğunu, bakım ve muayene tarihlerini, ne zaman boş olduğunu görürsünüz.

| Uygulama | Aynı kartla ne yapar? |
|---|---|
| [HR](../urunler/hr.md) | Bilgisayarı veya aracı çalışana tutanakla zimmetler, geri alır |
| [Lojistik](../urunler/lojistik.md) | Aracı sefere verir, kapasitesini dikkate alır |
| [Servis Yönetimi](../urunler/servis-yonetimi.md) | Aracı teknisyene ayırır, içindeki parçaları araç deposunda izler |
| [AI Calendar](../urunler/ai-calendar.md) | Aracın, odanın veya ekipmanın boş saatini gösterir ve ayırır |
| [ERP](../urunler/erp.md) | Alış belgesini ve muhasebe kaydını karta bağlar |

Kart her kurulumda [Ticari Çekirdek](lisans-sistemi.md#edinim) ile gelir, ERP edisyonu gerekmez. Servisteki araç takvimde boş görünmez. Muayene veya bakım tarihi yaklaşınca sorumluya görev açılır.

Müşterinizde kurulu cihazlar burada değildir; onları [kurulu cihaz kaydı](../urunler/erp.md#kurulu-cihaz) izler. Üretim makinesinin kapasitesini [MRP](../urunler/mrp.md#plan) planlar.

<a id="adres"></a>

## Adres yanlışsa kim fark eder?

Ekin Bayi’nin teslim adresini bir kez doğrularsınız, sevkiyat da servis ziyareti de aynı adrese gider. Adresler [Kişi ve Kuruluş Hizmeti’nde](kisi-ve-kurulus.md) kuruluşa bağlı durur: fatura, teslim, şube ve şantiye adresi ayrı ayrı. Eski sipariş ve faturadaki adres, belge kesinleştiği gündeki hâliyle kalır.

Harita sağlayıcınızı bağladığınızda her uygulama konumu, mesafeyi ve tahmini yol süresini aynı yerden alır. **Hangi durağa önce gidileceğine uygulama karar verir:** Lojistik araç kapasitesine, Servis Yönetimi teknisyenin becerisine ve randevu saatine, CRM ziyaret planına bakar. Çalışanın veya aracın konumu sürekli izlenmez.

<a id="musteri-alani"></a>

## Müşterim siparişini, talebini ve servisini ayrı yerlerden mi takip edecek?

<img src="gorseller/ortak-musteri.svg" width="800" alt="Müşteri Mobilya A.Ş.’nin alanına bir kez giriyor. Siparişlerim, Taleplerim, Servislerim ve Eğitimlerim bölümlerini aynı yerde görüyor.">

Müşteriniz **Müşteri alanına** bir kez girer. Hangi bölümleri göreceğini kullandığınız uygulamalar belirler.

| Bölüm | Hangi uygulamadan gelir? |
|---|---|
| Siparişlerim ve iadelerim | [E-Ticaret](../urunler/e-ticaret.md), [B2B](../urunler/b2b.md) |
| Taleplerim | [Destek Masası](../urunler/destek-masasi.md) |
| Servislerim ve cihazlarım | [Servis Yönetimi](../urunler/servis-yonetimi.md) |
| Eğitimlerim | [LMS](../urunler/lms.md) |
| Teklif, fatura ve ödemelerim | Ticari Çekirdek ve ERP |
| Bilgilerim ve izinlerim | [Kişi ve Kuruluş Hizmeti](kisi-ve-kurulus.md) |

Alan sizin markanızı ve alan adınızı taşır. Müşteri mevcut mağaza hesabıyla veya [Rebirth Hesabı](../urunler/hesap.md) ile girer. Yalnız sizin şirketinizdeki kendi kayıtlarını görür; başka bir firmanın müşteri alanı buraya karışmaz.

**Bayinin sipariş ekranı değişmez.** Bayi B2B portalında çalışır, talep ve servis bölümlerini aynı girişle orada bulur. C2C Pazaryeri’nin üyelik ve satıcı paneli ayrıdır, çünkü orada alıcı ve satıcı sizin müşteriniz değil pazarın üyesidir.

Müşteri alanı şirketin [satış ve yayın noktalarıyla](satis-ve-yayin-noktalari.md#profil) aynı ortamda yayımlanır ve yalnız Bağlı profilde açılır.

<a id="yorum"></a>

## Bu notu müşteri de görecek mi?

Teklife, talebe, göreve, servis iş emrine veya sayfaya aynı biçimde yorum yazarsınız. Yorum, bağlı olduğu kayıttan daha geniş bir kitleye açılmaz; kişisel sayfanızdaki yorum yalnız sizin ve paylaştığınız kişilerindir.

Müşteriye açık yüzü olan kayıtlarda **iç not** varsayılandır ve yalnız ekibinize açıktır. Müşteriye veya dış katılımcıya açık yanıt ayrı düğmedir, rengi ve alıcısı farklı görünür. Bir iç not sonradan müşteriye açılmaz.

Bir iş arkadaşınızdan `@` ile bahsettiğinizde haberi [Bildirimler’in](../urunler/bildirim.md) **Bahsedilenler** sekmesine düşer. Bahsetmek o kişiye kaydı görme yetkisi vermez; yetkisi yoksa bunu yazarken görürsünüz. Kaydın altında yorumlar, durum değişiklikleri ve gönderilen iletiler tek zaman çizgisinde sıralanır. Yorum sohbet odası değildir, her zaman bir kayda bağlıdır.

<a id="ek-alan"></a>

## Bizim sektörde “kumaş kartelası” da yazılması lazım

Kayda kendi alanınızı eklersiniz. [Yapılandırma’da](yapilandirma.md) adını, türünü (metin, sayı, tarih, liste, evet/hayır) ve hangi kayıtta görüneceğini seçersiniz. **Ek alan** formda, listede, aramada, içe aktarmada, raporda ve çıktıda kullanılabilir. Görme yetkisini ayrıca sınırlayabilirsiniz.

**Etiketler** kayıtları gruplamak içindir: “Fuar 2026”, “Öncelikli bayi”. Etiket listesi şirketin ortak listesidir, aynı etiket cari kartta, fırsatta ve talepte aynı anlama gelir. AI Mail ve AI Contacts’taki kişisel etiketleriniz size kalır.

Ek alan ve etiket fiyatı, stoku, vergiyi veya muhasebe kaydını değiştirmez. Alanı kaldırdığınızda yeni kayıtlarda görünmez, eski kayıtlardaki değeri korunur.

## Kapalı ağda hangileri çalışır?

| Yetenek | Kapalı ağda |
|---|---|
| Formlar | Kurum içinde çalışır; dışarıdan yanıt alınmaz |
| Ödeme alma | Ödeme bağlantısı ve sanal POS sunulmaz |
| Araç ve ekipman | Çalışır |
| Adres ve harita | Adresler çalışır; harita ve yol süresi sunulmaz |
| Müşteri alanı | Sunulmaz |
| Yorumlar | Kurum içinde çalışır |
| Ek alan ve etiket | Çalışır |

Kısıtlı profilde de dışarıdan yanıt, ödeme ve müşteri alanı kapalıdır.

## Hangi işin sahibi zaten belli?

| İhtiyaç | Sahibi |
|---|---|
| Fatura ve e-belge | [ERP’nin faturalama yeteneği](lisans-sistemi.md) |
| Dosya, sürüm, imza ve saklama | [Ortak dosya hizmeti](dosya-hizmeti.md) |
| Onay, görev atama ve hatırlatma | [Otomasyon hizmeti](hizmetler.md) ve [Karar ve Onay](karar-ve-onay.md) |
| Zaman, davet ve müsaitlik | [Ortak takvim](hizmetler.md#takvim) |
| Rapor ve ölçü | [Raporlar ve Analiz](raporlar-ve-analiz.md) |
| Bildirim ve müşteriye ileti | [Bildirim](../urunler/bildirim.md) ve [İletişim Merkezi](../urunler/iletisim.md) |
| Ticari ileti izni ve açık rıza | [Kişi ve Kuruluş Hizmeti](kisi-ve-kurulus.md) |
| Belge, etiket ve fiş baskısı | [Çıktı Merkezi](../urunler/cikti.md) |
| Dosyadan veri alma | [Veri Entegrasyon Stüdyosu](../urunler/veri-entegrasyon-studyosu.md) |
| Dış hesap bağlama | [Bağlantılarım](../urunler/baglantilarim.md) |

**Nasıl edinilir?** Ayrıca satılmaz. Her kurumsal kurulumda bulunur, kullandığınız uygulamaların içinde çalışır.

[Ürün haritası](../README.md) · [Ortak hizmetler](hizmetler.md) · [Ortak deneyim](deneyim.md)
