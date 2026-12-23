# Rebirth B2C / E-Ticaret

**“Bu sandalyeyi sitenizde gördüm. Ceviz rengi hâlâ var mı? Dört tane alacağım.”**

Dün Mobilya A.Ş.’nin sitesinde bu soruyu satış ekibine gönderiyordunuz. Bugün aynı bağlantıyı açıp ceviz rengini seçiyor, kaç tane alabileceğinizi görüyor ve siparişi veriyorsunuz. Sandalyeler ayrı kolilerde gelse de hangi parçanın yolda olduğunu, hangisini iade ettiğinizi ve hesabınıza ne kadar döneceğini aynı sayfadan izliyorsunuz.

<img src="gorseller/eticaret-vitrin.svg" width="800" alt="Mobilya A.Ş.’nin aynı M2 sayfasında Teklif iste yerini Sepete ekle düğmesine bırakıyor. Ürün atandı, hazır, yayında ve satışta aşamalarından geçiyor.">

Rebirth E-Ticaret, kendi markanızla açtığınız çevrimiçi mağazadır. Müşteri vitrinden ödeme adımına kadar sizin tasarımınızı görür. Siz Rebirth’te siparişleri, ödemeleri, iadeleri, terk edilen sepetleri, yorumları ve site ayarlarını yönetirsiniz.

23 Aralık 2026 · [Rebirth Business](../README.md) · [Vitrin](#vitrin) · [Stok](#stok) · [Fiyat](#fiyat) · [Ödeme](#odeme) · [İade](#iade) · [İletişim](#izin) · [Yetkiler](#yetki) · [Yayın](#yayin)

*Şirketler, ürünler, tutarlar ve tarihler örnektir. Fiyat değişikliği, indirim ve parçalı teslim senaryoları ayrı alışverişleri gösterir.*

Mobilya A.Ş. yeni sandalyeyi kendi mağazasında sattığında sipariş kendi Ticari Çekirdek’ine girer. Müşterisi aynı sandalyeyi markanın [C2C Pazaryeri’nde](c2c.md) başka bir üyeye sattığında Mobilya A.Ş. pazarı işletir. Bu kez şirket kendi komisyonunu ve hizmet ücretlerini kaydeder.

<a id="vitrin"></a>

## Vitrinimden satışa nasıl geçerim?

[CMS](cms.md#vitrin) ile kurduğunuz siteye E-Ticaret eklediğinizde sayfalarınız, eski bağlantılarınız ve [satış noktası kaydınız](../platform/satis-ve-yayin-noktalari.md) korunur. Ürün kartında ürünü siteye atar, eksiklerini tamamlar, yayını doğrular ve satışa açarsınız. Böylece bir koleksiyonun satışına başlarken diğerinde teklif toplamaya devam edebilirsiniz.

Doğrudan E-Ticaret ile de başlayabilirsiniz. **CMS veya Orbit gerekmez.** Mağazanız için sayfa yönetimi, tema ve kendi tasarım paketinizi kullanma imkânı dahildir. Sepeti ve ödeme sayfalarını da tasarlayabilirsiniz. Zorunlu bilgiler ve ödeme güvenliği adımları tasarımla kaldırılamaz. CMS bağladığınızda sayfaların, temanın ve metinlerin tek yeri CMS olur.

**Ürünlerin sırasını** mağaza ekranında kategoriye göre süzüp sürükleyerek belirler, istediğinizi üste sabitler veya gizlersiniz. Kategoriler ortak ürün sınıflandırmasından hazır gelir. Orbit eklerseniz aynı sıralama orada sürer. Eski sitenizden taşınırken değişen adresleri yenilerine yönlendirebilirsiniz.

Müşteri mağazanızda hesap açabilir veya misafir olarak alışveriş yapabilir. Rebirth Hesabı gerekmez. Misafirden yalnız sipariş, fatura ve zorunlu saklama için gereken bilgiler alınır. Üyelik, [kişi kaydı](../platform/kisi-ve-kurulus.md) ve pazarlama izni ayrı tutulur.

<a id="stok"></a>

## Ceviz rengini seçen müşteri neden 12 adet görüyor?

<img src="gorseller/eticaret-stok.svg" width="800" alt="Depodaki 100 sandalyeden 15’i siteye ayrıldı. Ödeme adımında tutulan üçü çıkarıldığında 12 adet satılabilir. Bağlantı kesilince son bilinen miktar tarih ve saatiyle gösteriliyor.">

Siteye ayrılan miktar [Ticari Çekirdek’teki](erp.md#stok) stok tahsisinden gelir. Orbit kullanıyorsanız tahsisi ve o siteye özgü sunumu Orbit’ten yönetirsiniz; Orbit olmadan da siteye temel tahsis yapabilirsiniz. Tahsis yapılmamışsa kullanılabilir stok esas alınır. “Son iki ürün” ifadesi de bu hesaptan gelir. Bağlantı kesilirse son bilinen miktar, güncellendiği zamanla birlikte görünür.

**Son ceviz sandalyeyi iki kişi sepete eklerse** ödeme adımına önce geçen müşteri için kısa süreli rezervasyon yapılır. Rezervasyon, yayın ortamında siteye ayrılmış **satış kotasından** anında düşer; düğüm isteği çektikçe Ticari Çekirdek’teki rezervasyona dönüşür. İlk başarılı rezervasyon kazanır. Diğer müşteri ödeme başlamadan stok durumunu öğrenir. Süreyi şirket belirler. Ödeme kesinleşince rezervasyon siparişe bağlanır, kullanılmayan rezervasyon süresi dolunca serbest kalır.

Düğüm şirketin belirlediği süreden uzun sessiz kalırsa kota sıfırlanır ve yeni ödeme başlamaz. O anda ödeme adımındaki müşteri ödemesini tamamlarsa sipariş korunur ve incelemeye düşer.

Renk, beden, kumaş ve ölçü seçenekleri ürün kartından gelir. Siparişten rezervasyona, irsaliyeden kargo kolisine kadar aynı varyant kimliği izlenir. E-Ticaret ayrı stok tutmaz veya stok düşmez.

<a id="fiyat"></a>

## İndirimli fiyatı nasıl gösteririm?

<img src="gorseller/eticaret-indirim.svg" width="800" alt="Sitenin ilgili dönemdeki en düşük fiyatı 9.200 TL. Kampanyada 8.900 TL’nin yanında bu fiyatın üzeri çiziliyor. Fiziksel mağazanın 10.000 TL’lik fiyatı hesaba katılmıyor.">

Üstü çizili tutarı elle girmezsiniz. Ticari Çekirdek, ülke paketinin belirlediği dönem içinde **bu sitede** uygulanan en düşük fiyatı sitenin fiyat geçmişinden bulur. Ani fiyat artışlarında sizi uyarır. Kampanya fiyatını da Ticari Çekirdek hesaplar. [Pazarlama ve Sadakat](pazarlama-sadakat.md#puan) kupon dağıtımını ve puan bakiyesini yönetir. Müşteri kuponunu veya puanını ödeme adımında kullanır.

### Sepetteki fiyat değişirse

<img src="gorseller/eticaret-odeme.svg" width="800" alt="Bir sandalye sepete 9.500 TL’den eklendi. Ödeme öncesinde yeni toplam 9.900 TL. Müşteri farkı görüyor ve henüz ödeme alınmadığını biliyor. İzinler ayrı.">

Müşteri eski fiyatı, güncel fiyatı ve kargo dahil yeni toplamı birlikte görür. Yeni tutarı teyit etmeden ödeme başlamaz. Ön bilgilendirmede ürün nitelikleri, vergiler, teslim süresi, iade taşıyıcısı ve cayma koşulları yer alır. Özel ölçüde üretilen masa için bir cayma istisnası geçerliyse müşteri bunu ödemeden önce görür. Sözleşme, kişisel veri onayı ve ticari ileti izni ayrı alınır. Pazarlama kutusu boş gelir.

### Şubatta hangi metni onayladığını martta nasıl gösteririm?

<img src="gorseller/eticaret-sozlesme.svg" width="800" alt="S-240 siparişinde şubatta onaylanan üçüncü sürüm, ceviz M2 görseli ve fiyatı korunuyor. Martta sitede dördüncü sürüm yayımlanmış.">

Site yönetiminde ön bilgilendirme ve sözleşme sürümlerini saklarsınız. CMS kullanıyorsanız metinleri oradan yönetirsiniz. E-Ticaret, müşterinin onayını o anki metin, fiyat ve ürün görseliyle birlikte satış siparişine bağlar. Siparişi açtığınızda müşterinin gördüğü hâli inceleyebilirsiniz.

Uygulanan ülke kuralının kaynağını ve geçerlilik tarihini görürsünüz. İşletmenizin müşteriye tanıdığı ek haklar, örneğin daha uzun iade süresi, ayrıca gösterilir.

<a id="odeme"></a>

## Müşteri kartını doğruladı ama banka yanıt vermedi. Ne olur?

**“Ödemenizin sonucunu kontrol ediyoruz. Yeniden ödeme yapmayın.”** Müşterinin ekranında bu bilgi görünür. Ekibiniz aynı işlemi ödeme referansıyla izler.

<img src="gorseller/eticaret-banka.svg" width="800" alt="P-582 için doğrulama dönüşü alınamıyor. İlk referans sorgulanıyor. Üç başarılı bildirim aynı 38.000 TL’lik işleme, tek siparişe, tek tahsilata ve tek rezervasyona bağlanıyor.">

3D Secure dönüşü alınamazsa işlem **Sonuç belirsiz** durumunda kalır. İlk referansla sağlayıcıdan sonuç sorgulanır. Sonuç hâlâ belirsizse yetkili kişiye inceleme görevi açılır. Aynı başarılı bildirim tekrar gelse bile ikinci kez tahsilat, sipariş veya rezervasyon oluşmaz.

- **Taksit seçerken** müşteri kartın bankasına ve ailesine uygun seçenekleri, vade farkını ve toplam tutarı görür. Kategori sınırını aşan seçenek sunulmaz. Ülke kuralı değiştiğinde açık sepetler yeniden hesaplanır.
- **Ödeme alındığında** tek satış siparişi Ticari Çekirdek’te oluşur. E-Ticaret, ödeme sonucu ve müşteri onayını bu kayda bağlar. Sipariş teyidi sitede ve ülke paketine göre en az bir iletişim kanalında, reklamsız olarak verilir.
- **Ödeme kesinleşene kadar son sandalye mağazada satılmışsa** sipariş korunur. Yetkili kişi şirket politikasına göre yeni tedarikten ayırma veya iptal ve geri ödeme seçeneklerini değerlendirir. Müşteriye otomatik iptal bildirimi gitmez.

İşletme kendi sanal POS’unu veya ödeme kuruluşu hesabını bağlar. [B2B](b2b.md#ekstre) ile aynı ödeme hesabını kullanabilir. Ödemenin durumunu [ortak ödeme kaydı](../platform/ortak-yetenekler.md#odeme) tutar. Fiziksel kasanın kart cihazı ayrı bağlanır. **Rebirth müşteri parasını tutmaz ve ödemeye aracılık etmez.** Hangi ödeme yönteminin ve taksidin sunulacağını mağaza ayarında seçersiniz. Tahsilat, komisyon ve mutabakat ERP’de ya da harici ERP’de yönetilir.

### Müşteri telefonla sipariş vermek istiyor

Ekibiniz **Yeni sipariş** ile siparişi mağazanın adına açar. Siparişi kimin, hangi yoldan aldığı kayıtta yazar. Sözleşme onayını çalışan müşterinin yerine veremez; müşteri kendi bağlantısından onaylar.

<a id="iade"></a>

## Dört sandalyeden biri iade, biri iptal. Para ne zaman geri gider?

S-240 siparişinde müşteri dört sandalye için 38.000 TL ödedi. İlk kolide iki, ikinci kolide bir sandalye geldi. Müşteri ikinci kolideki sandalyeyi geri gönderdi. Henüz yola çıkmayan dördüncü sandalyeyi de iptal etti.

<img src="gorseller/eticaret-iade.svg" width="800" alt="Müşteride iki sandalye kaldı. Teslim edilip dönen sandalye için 9.500 TL iade, henüz gönderilmeyen için 9.500 TL iptal kaydı var. Toplam 19.000 TL tek seferde geri ödeniyor.">

Müşteri cayma bildirimini [Müşteri alanındaki](../platform/ortak-yetenekler.md#musteri-alani) sipariş sayfasından iletir. İade ve iptal siparişte ayrı satırlarda izlenir. Bu örnekte iade kargo bedeli düşülmeden **19.000 TL tek geri ödeme** olarak finansa iletilir, kesinleşene kadar finansın bekleyen işlerinde görünür.

<img src="gorseller/eticaret-sayac.svg" width="800" alt="Örnekte son kolinin müşteriye teslimi cayma süresini, iade ürününün belirlenen taşıyıcıya verilmesi geri ödeme süresini başlatıyor. Son günden önce görev açılıyor.">

Bu siparişte uygulanan ülke kuralına göre son kolinin teslimi cayma süresini başlatır. Müşterinin sandalyeyi satıcının belirlediği taşıyıcıya verdiği gün geri ödeme süresi başlar. Sayacı açan [Lojistik kaydına](lojistik.md#teslimat) ulaşabilirsiniz. Son günden önce [İşlerim](../platform/islerim.md) görevi gelir. Geri ödeme sonucu belirsizse talimat otomatik tekrarlanmaz.

**Mağazadan teslimi** seçen müşterinin siparişini mağaza deposu hazırlar. Çalışan [POS’ta](pos.md#teslim) sipariş numarasını açarak teslimi kaydeder. İnternetten alınan ürün [mağazaya iade edilirse](pos.md#iade) özgün satış satırı açılır. Ticari Çekirdek iade edilebilir miktarı doğrular. Ürün mağaza deposuna kabul edilir ve geri ödeme özgün yönteme yapılır.

<a id="izin"></a>

## Hangi müşteriye sepet hatırlatması gönderebilirim?

<img src="gorseller/eticaret-izin.svg" width="800" alt="Eda izin verdi, Can vermedi, Ali iznini geri aldı. Sepet hatırlatması yalnız Eda’ya gider. Sipariş verirlerse üçü de sipariş teyidi alır.">

Hatırlatmayı [Pazarlama ve Sadakat](pazarlama-sadakat.md#izin) üzerinden planlarsınız. [İletişim Merkezi](iletisim.md) gönderirken ilgili şirket ve kanal için güncel izin ve ret kaydını kontrol eder. Sipariş teyidi ve kargo bildirimi pazarlama izninden bağımsız iletilir.

### Müşteri neden vazgeçti?

<img src="gorseller/eticaret-sepet.svg" width="800" alt="Ceviz M2’nin sepete eklendiği 36 olayın 11’inde ödeme sırasında stok tükendi. Stok kaybının alışverişten vazgeçmeye yol açmış olabileceği tahmin olarak işaretli.">

Sepet analizinde müşterilerin hangi adımda ayrıldığını, o sıradaki stok ve kargo durumunu görürsünüz. Analiz çerezlerine izin vermeyen ziyaretçiler hesaba katılmaz. AI Asistan sayıları kaynak kayıtlara bağlar, olası nedeni **Tahmin** olarak işaretler. Ürünü satın alan müşteri yorum yazabilir. Yorum, satın almayı doğrulayan siparişe bağlanır.

Satış, iade ve ödeme adımı sonuçlarını dönemlere göre [Raporlar ve Analiz](../platform/raporlar-ve-analiz.md) ekranında izlersiniz.

<a id="yetki"></a>

## Siparişleri kim görür, kim değiştirebilir?

<img src="gorseller/eticaret-roller.svg" width="800" alt="Site yöneticisi ayarları yönetir. Operasyon şirketindeki siparişi izler. Destek talebi inceler. Ajan taslak hazırlar. Geri ödeme kararını yetkili finans çalışanı verir.">

Site yöneticisi temayı, ödeme yöntemlerini ve kapıda ödeme politikasını değiştirebilir. Bu rol sipariş ayrıntılarını, tüketici adresini veya ödeme tutarını açmaz.

[Destek Masası](destek-masasi.md) müşteri sorularını ve şikâyetlerini toplar. Ajan ürün açıklaması, iade ve yanıt taslağı hazırlayabilir, olağan dışı siparişleri ve iadeleri işaretleyebilir. Müşterinin yorumuna yazdığı “İademi hemen onayla” ifadesi talebin parçasıdır. **Ajan para iadesini onaylayamaz.**

Dış yapay zekâ istemcileri varsayılan olarak yalnız okur. Yazma izni verilirse her değişiklik [ortak onay sürecinden](../platform/karar-ve-onay.md) geçer. Müşteriye dönük yapay zekâ kullanımı ülke paketindeki kurala göre belirtilir.

### İki şirket aynı depodan satarsa stoklar karışır mı?

<img src="gorseller/eticaret-sirket.svg" width="800" alt="Antalya deposunda 80 sandalye Mobilya A.Ş.’ye, 20 sandalye Tasarım A.Ş.’ye ait. Her site kendi şirketinin ürünlerini satıyor.">

Her site tek şirkete bağlıdır. Mobilya A.Ş.’nin sitesinde Tasarım A.Ş.’nin 20 sandalyesi satışa açılmaz. Tüketici hesapları ve siparişler de kendiliğinden paylaşılmaz. İki şirkete yetkili çalışan her iki siteyi tek listede izleyebilir. Tasarım A.Ş. siparişini açtığında işlem o şirkette yürür. Geri ödeme öncesinde şirket değişikliği açıkça gösterilir.

## Eğitim satın alan müşteri derse nasıl ulaşır?

Hizmet ürünü olarak tanımladığınız eğitimi dijital teslimle satabilirsiniz. Sipariş kesinleşince [LMS](lms.md#akademi) kursa erişimi açar. Mağaza hesabı akademi erişiminden ayrıdır. İade durumunda erişim şirket politikasına göre kapanabilir. Tamamlama kaydı ve belge korunur.

<a id="yayin"></a>

## Kart bilgileri ve tüketici verisi nerede durur?

<img src="gorseller/eticaret-yayin.svg" width="800" alt="Düğüm ürün paketini yayımlar. Kart yalnız ödeme kuruluşu sayfasına girilir. Yayın ortamına sonuç ve referans döner. Düğüm siparişi kendisi çeker.">

Bağlı profilde işletmenin açık onayıyla vitrin, sepet ve ödeme dönüşü Rebirth’ün yayın ortamında çalışır. Düğümden çıkan pakete maliyet, kârlılık ve iç notlar girmez. Düğüme dışarıdan bağlantı açılmaz.

Müşteri ödeme kuruluşunun güvenli sayfasına geçer. **Kart bilgisi Rebirth’e uğramaz.** Ödeme hesabınızı [Bağlantılarım’da](baglantilarim.md) bağlarsınız, [Entegrasyon Merkezi](entegrasyon.md#sanal-pos) aktarımı izler, [Gizli Anahtarlar](../platform/gizli-anahtarlar.md) erişim bilgilerini korur. Ödeme sonucu yayın ortamında kuyruğa alınır. Düğüm siparişi çeker, Ticari Çekirdek rezervasyonu bağlar ve Finans tahsilatı ödeme referansıyla eşleştirir. Sipariş düğüme ulaştığında siparişe ait kişisel veriler yayın ortamından silinir. Kargo, iade ve geri ödeme durumları müşterinin sipariş sayfasına aynı yoldan yansır.

| Profil | Müşteri ne görür? | Sipariş ve ödeme |
|---|---|---|
| Bağlı | İşletmenin onayladığı çevrimiçi mağaza | Canlı satış yapılır. |
| Kısıtlı | Yalnız vitrin yayını; form ve teklif başvurusu alınmaz | Canlı satış kapalıdır. Ödeme alınmaz. |
| Kapalı ağ | Dosyayla taşınabilen statik vitrin | Canlı satış kapalıdır. Ödeme alınmaz. |

Ürün, stok, rezervasyon ve sipariş Ticari Çekirdek’te; fatura ve e-Arşiv kayıtları [ERP’de](erp.md) kalır. Siteyi satışa açarken bağlantı profili uygun değilse nedenini görürsünüz. Harici ERP kullanıyorsanız [Entegrasyon Merkezi](entegrasyon.md) üzerinden Ticari Çekirdek’e bağlarsınız. Her alanın kaynağını ayrı belirlersiniz. Fatura, e-Arşiv ve stok düşümü varsayılan olarak harici ERP’de yapılır; bağlantıyı kurarken belge türü bazında başka bir seçim yapabilirsiniz. Aktarım yapılsa da müşterinin sipariş numarası değişmez.

**Hesap silindiğinde** profil, adres defteri ve izinler kaldırılır. Saklanması gereken siparişler ve faturalar ilgili süre boyunca yalnız yetkili kişilere görünür.

<a id="edinim"></a>

**Nasıl edinilir?** Ayrı ürün hakkıyla edinilir ve gereken [Ticari Çekirdek](../platform/lisans-sistemi.md#edinim) yetenekleriyle gelir. Tam ERP değildir: fatura, muhasebe ve e-belge için ERP edisyonu ya da harici ERP bağlantısı gerekir.

**E-Ticaret lisansı bittiğinde** site vitrine döner ve yeni sepet açılmaz. Açık siparişlerin sevki ve iadesi Ticari Çekirdek’te, müşteriye geri ödeme [ortak ödeme yeteneğiyle](../platform/ortak-yetenekler.md#odeme), mali kaydı ERP’de ya da harici ERP’de tamamlanır. Müşterinin sipariş ve iade sayfası haklarını kullanabileceği süre boyunca açık kalır. Uygulama kaldırılsa da sözleşme onayları ve sipariş kayıtları zorunlu saklama süresince korunur.

[Ürün haritası](../README.md) · [CMS](cms.md) · [ERP](erp.md) · [Orbit](orbit.md) · [Lojistik](lojistik.md)
