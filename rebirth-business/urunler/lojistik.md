# Rebirth Lojistik

**Her kolinin nerede olduğunu, kime teslim edildiğini ve kaça mal olduğunu tek yerden bilin.**

21 Aralık 2026 · [Rebirth Business](../README.md) · [ERP](erp.md#belge-akisi) · [Orbit](orbit.md) · [Destek Masası](destek-masasi.md)

Rebirth Lojistik ile depodan çıkan ürünlerin alıcıya teslimini ve geri dönenlerin iade yolculuğunu izlersiniz. Hangi sipariş satırının hangi kolide olduğunu, taşıyıcının son bildirimini ve teslim kanıtını aynı gönderide görürsünüz.

**Müşteriye verdiğimiz teslimat sözünün ne kadarını, ne zaman ve hangi maliyetle tuttuk?** Satış noktası, bayi ve taşıyıcı bazında zamanında teslim oranını, ortalama teslim süresini ve taşıma maliyetinin satışa oranını karşılaştırırsınız. Geciken gönderileri açıp son hareketi inceleyebilirsiniz. **Tahmin** etiketli tarihleri doğrulanmış teslimlerden ayrı görürsünüz.

*Mobilya A.Ş., M2 sandalye siparişi, tarihler ve tutarlar örnektir.*

## 01 · Müşterim tek koli geldi diyor. Diğeri nerede?

Bayi 100 adet M2 sandalye sipariş etti. Ana depo ilk 50 sandalyeyi iki kolide gönderdi. Bayi “Tek koli geldi” diye yazdığında temsilci [Destek Masası’ndaki](destek-masasi.md) talebin içinden K1’i kimin teslim aldığını ve K2’nin son hareketini görür. Siparişin kalan 50 adedi henüz depodan çıkmadı.

<img src="gorseller/lojistik-koli.svg" width="880" alt="İlk sevkte K1’deki 30 sandalye teslim edildi. K2’deki 20 sandalye için son bildirim aktarma merkezinden geldi.">

Her olayın kaynağını ve son güncelleme saatini görürsünüz. K2 için yeni bilgi yoksa kolinin şu an nerede olduğu bilinmiyor olarak gösterilir. Aynı bildirim tekrar geldiğinde ikinci bir hareket oluşmaz. Geç gelen eski bir kayıt teslim edilmiş koliyi yeniden yolda göstermez.

**İstisna masası** hareketsiz, hasarlı, adresi hatalı veya teslim edilemeyen gönderileri sorumlu kişinin [İşlerim](../platform/islerim.md) listesine taşır. [AI Asistan](../platform/ai-asistan.md) “72 saattir hareket görmeyen 12 gönderinin 9’u aynı aktarma merkezinde” dediğinde ilgili olayları açabilirsiniz. Müşteriye gönderilecek yorum içeren açıklamayı bir insan onaylar.

## 02 · Bu gönderiyi hangi taşıyıcıyla göndermeliyim?

Teklifleri maliyet, tahmini teslim tarihi ve bölgedeki gerçekleşen teslim süreleriyle karşılaştırırsınız. Şirketinizin kuralı teslim hızına öncelik veriyorsa önerilen taşıyıcının daha pahalı olmasının gerekçesini görürsünüz.

<img src="gorseller/lojistik-teklif.svg" width="880" alt="Üç tekliften B, bölgedeki teslim süresi nedeniyle öneriliyor. Etiket bedeli bağımsız onay bekliyor.">

Kendi sözleşmenizle ve pazaryeri anlaşmasıyla çıkan gönderiler aynı listede görünür. Her gönderide kullanılan anlaşma belirtilir. Pazaryerinin anlaşmalı etiketi [Orbit’in](orbit.md) pazaryeri bağlantısından gelir.

Etiket almak maliyet doğurur. Şirket sınırı içinde yetkili sevkiyat sorumlusu etiketi alır. Sınır aşıldığında başka bir yetkilinin [bağımsız onayı](../platform/karar-ve-onay.md#teyit) gerekir. Teklif değişirse önceki onay geçersiz olur. Aldığınız etiketi [Çıktı Merkezi](cikti.md) ile yazdırır, gerektiğinde Lojistik’ten iptal edersiniz.

## 03 · Depodan çıkan mal ile kargoya verilen mal aynı mı?

[ERP’nin Stok ve Depo alanında](erp.md) depo çalışanı ürünleri lokasyon, lot ve seri bilgileriyle toplar, paketlerken kolileri okutur. Lojistik’te her kolinin içeriğini sevkiyat satırlarıyla karşılaştırırsınız. İlk sevkiyatın 50 sandalyesi de kolilere dağıtılmıştır.

<img src="gorseller/lojistik-sevk.svg" width="880" alt="ERP’de sevkiyat ve irsaliye ayrı, bağlantılı kayıtlardır. Tek stok çıkışı 50 adettir. Lojistik’te iki koli aynı sevkiyata bağlıdır.">

ERP’de **Sevk et** dediğinizde sevkiyat ile irsaliye birbirine bağlanır ve stoktan tek seferde 50 adet düşer. Lojistik, ERP’nin satır bağlantılarını kullanır. Kargo etiketi almak veya koliyi taşıyıcıya teslim etmek ikinci bir stok çıkışı yaratmaz. Taşıyıcı kolileri aldığında önceden yetkilendirdiğiniz takip mesajı [İletişim Merkezi](iletisim.md) üzerinden bayiye gider.

Alıcı adresi çıkış anında kaynak belgeden gönderiye alınır. Cari karttaki adres daha sonra değişse bile çıkan kolinin adresi korunur. Lojistik yeni cari veya adres kartı açmaz.

## 04 · Bayi hasarlı koliyi geri çevirdi. Şimdi ne olacak?

K2 ulaştığında bayi 20 sandalyenin 10’unu kabul eder, hasarlı 10’unu geri çevirir. Teslim alan kişiyi, kabul ve ret miktarlarını, açıklamayı ve fotoğrafı aynı kolide görürsünüz. İlk sevkiyatta toplam 40 sandalye kabul edilmiştir.

<img src="gorseller/lojistik-ret.svg" width="880" alt="K2’de 10 kabul, 10 ret var. Reddedilen miktar ERP’de yeniden sevk, iade veya kalanı kapatma kararı bekliyor.">

Ret kaydı siparişi veya stoku kendiliğinden değiştirmez. ERP’de reddedilen miktar **Karar bekliyor** olarak görünür. Yetkili kişi yeniden sevk, iade veya kalanı kapatma seçeneklerinden birini seçer.

Teslim fotoğrafı ERP’ye kanıt olarak önerilir. Yetkili kişi veya bu işlem için yetkilendirilmiş ajan kanıtı kabul eder. Teslim olayını ERP kaydeder ve faturalama süresini ilgili ülke paketinin kurallarına göre hesaplar.

## 05 · Kargo faturasındaki tutar doğru mu?

Ay sonunda taşıyıcının fatura satırlarını gönderi ve koli başına beklediğiniz tutarlarla karşılaştırırsınız. Üç kolide taşıyıcının hesapladığı desi beyanınızdan yüksek. Farkı açtığınızda hangi kolinin toplamı ne kadar değiştirdiğini görürsünüz.

<img src="gorseller/lojistik-fatura.svg" width="880" alt="Ay içindeki üç farklı kolinin beyan edilen ve faturalanan desileri karşılaştırılıyor. Toplam fark 150 TL. İtiraz taslağı gönderilmedi.">

İtiraz taslağını ilgili koli kayıtlarıyla inceleyebilirsiniz. Taslak kendiliğinden gönderilmez. Alış faturası, taşıyıcı cari hesabı ve ödeme ERP’de izlenir.

**Alıcıya gösterilen kargo bedelini** satış tarafı belirler. Lojistik taşıma maliyetini ve teslim seçeneklerini hesaplar. Müşterinin ödeyeceği tutarı ERP fiyat kuralları belirler. [Pazarlama ve Sadakat](pazarlama-sadakat.md) ücretsiz kargo avantajını ilgili kurala bağlayarak duyurur. Müşteriye ücretsiz sunulan teslimatın şirkete maliyeti görünür kalır.

## 06 · Kapıda tahsil edilen paralar hesabıma geçti mi?

Kapıda ödeme beklediğiniz her gönderiyi taşıyıcının aktardığı tutarla eşleştirirsiniz. 20 gönderide beklenen 40.000 TL’nin 39.200 TL’si aktarılmış. Kalan 800 TL’yi oluşturan gönderileri açabilirsiniz.

<img src="gorseller/lojistik-tahsilat.svg" width="880" alt="Beklenen 40.000 TL ile aktarılan 39.200 TL arasındaki 800 TL incelemede. Banka kanıtıyla tahsilatı ERP kapatır.">

Fark açıklanana kadar incelemede kalır. Kendiliğinden gider yazılmaz. Tahsilat ve ilgili açık kalem ERP’de banka kanıtıyla kapatılır.

## 07 · Kendi aracımla bugün hangi bayilere gideceğim?

Seferde aracı, şoförü ve sıralı durakları görürsünüz. Şoför önerilen sırayı değiştirebilir. Her durakta telefonundan imza veya fotoğraf alır, teslim edilen ve geri çevrilen miktarları ayrı kaydeder. Ürün yerinde kurulduysa **Kurulum yapıldı** bilgisini ekler.

<img src="gorseller/lojistik-sefer.svg" width="880" alt="Şoförün sırasını değiştirebildiği üç durak ve her durağın teslim kanıtı. Plaka ile şoför bilgisi ERP’ye önerilir.">

Seferdeki plaka ve şoför bilgileri ERP’deki irsaliyeye önerilir. İlgili ülke paketinin gerektirdiği taşıma bildirimleri sefer bilgilerinden hazırlanır. İrsaliye ve e-İrsaliye ERP’de düzenlenir.

## 08 · İki şirketimiz aynı kargo sözleşmesini kullanıyor. Gönderiler karışır mı?

[Entegrasyon Merkezi’nde](entegrasyon.md) Mobilya A.Ş. sevkiyatları için K-01, Yazılım A.Ş. cihaz iadeleri için K-02 bağlantısını kullanır. İki şirkette de yetkiliyseniz gönderileri aynı listede görebilirsiniz. Etiket alma, iptal ve toplu işlemleri her seferinde tek şirket adına yaparsınız.

<img src="gorseller/lojistik-sirket.svg" width="880" alt="Ortak listede Mobilya A.Ş. seçili. K-01 için yapılan etiket işlemi Yazılım A.Ş. K-02 gönderilerini kapsamıyor.">

Yalnızca Mobilya A.Ş. yetkiniz varsa Yazılım A.Ş.’nin gönderilerini, takip numaralarını veya gönderi sayısını göremezsiniz. Yapay zekâ özetleri de aynı [şirket sınırına](../platform/sirket-yapisi-ve-calisma-baglami.md) uyar.

## 09 · Müşteri iade etmek istiyor. Hangi taşıyıcıyla, kim öder?

Satış noktasında beyan edilen iade taşıyıcısını ve ilgili ülke paketindeki kurala göre taşıma bedelini kimin üstleneceğini görürsünüz. İade kodunu oluşturur, kolinin müşteriden alınmasından depoya ulaşmasına kadar hareketlerini izlersiniz.

<img src="gorseller/lojistik-iade.svg" width="880" alt="Satış noktasının iade taşıyıcısı ve masraf kuralından iade koduna, dönüş takibine ve ERP mal kabulüne geçiş.">

Dönüş gönderisini ERP’deki mal kabulüne bağlarsınız. Taşıyıcının “Teslim edildi” bildirimi ürünü satışa açmaz. Kabul, karantina ve iade belgesini ERP’de yönetirsiniz.

## 10 · İnternet bağlantısı olmayan depomda ne yapabilirim?

Koli ve sefer kayıtlarınızı yerel ağda yönetebilir, teslim kanıtlarını işleyebilir ve taşıma faturalarını karşılaştırabilirsiniz. Canlı taşıyıcı bağlantısı olmadan teklifleri yerel tarifeden hesaplarsınız. Dosyadan gelen son hareketin zamanı görünür kalır.

| İşlem | Bağlı | Kısıtlı | Kapalı ağ |
|---|---|---|---|
| Etiket ve takip | İzinli taşıyıcı bağlantısıyla canlı | Taşıyıcının kendi panelinden veya dosyadan aktarım | Dışarıda hazırlanan dosyanın yerel aktarımı |
| Teklif karşılaştırma | Canlı teklif | Yerel tarife | Yerel tarife |
| Koli, sefer, teslim kanıtı ve mutabakat | Kullanılabilir | Kullanılabilir | Yerel ağda kullanılabilir |
| Takip mesajı | İletişim Merkezi | Profilin ve kurumun izin verdiği kanal varsa | Yalnızca yerel ağ |
| Yapay zekâ | İzinli model | Yerel model varsa | Yerel model varsa |

Kapalı ağdaki düğüm dış sağlayıcıya bağlanmaz. Saha kayıtlarını yerel ağa aldığınızda ilgili sefere bağlarsınız.

## ERP ile Lojistik nasıl birlikte çalışır?

ERP’nin temel kargo işlevi tek taşıyıcıdan etiket ve takip numarası almanızı sağlar. [Store](store.md) üzerinden edindiğiniz kargo bağlantısını [Entegrasyon Merkezi’nde](entegrasyon.md) ilgili şirket için yetkilendirirsiniz. Birden çok taşıyıcıyı karşılaştırmak, kolileri izlemek, seferleri ve iadelerin taşımasını yönetmek, maliyetleri karşılaştırmak ve mutabakat yapmak için Lojistik’i kullanırsınız.

[Orbit](orbit.md), [E-Ticaret](e-ticaret.md) ve [B2B](b2b.md) siparişleri önce Rebirth ERP’nin ticari çekirdeğine kaydedilir. Mevcut ERP’nizle çalışıyorsanız Entegrasyon Merkezi dış veriyi Rebirth modeline eşler. Lojistik aynı şirketin ortak ticari kayıtlarını kullanır.

| İş | ERP | Lojistik |
|---|---|---|
| Sipariş ve depo | Siparişi, stokları, rezervasyonları, toplama ve paketlemeyi yönetir. | Koli içeriğini sevkiyat satırlarına bağlar. |
| Sevk | Sevkiyatı, irsaliyeyi ve stok çıkışını kaydeder. | Gönderiyi, taşıyıcıyı, etiketi ve seferi yönetir. |
| Teslim ve ret | Teslim olayını, faturalama süresini ve ret sonrası kararı yönetir. | Koli hareketlerini, istisnaları ve teslim kanıtını kaydeder. |
| İade | Mal kabulünü, karantinayı ve iade belgesini yönetir. | İade kodunu ve dönüş gönderisini izler. |
| Finans | Faturayı, cari hesabı, ödemeyi ve tahsilatı kaydeder. | Taşıma maliyetini hesaplar, fatura ve kapıda ödeme farklarını gösterir. |

[Ürün haritası](../README.md) · [Rebirth ERP](erp.md) · [Rebirth Orbit](orbit.md) · [Rebirth Destek Masası](destek-masasi.md)
