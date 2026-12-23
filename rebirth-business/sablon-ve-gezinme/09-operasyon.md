# Operasyon ailesi gezinmesi · Taslak 3

Taslak 3 (23 Aralık): dış inceleme ve Mustafa'nın onayları işlendi. **M** 23 Aralık'ta onaylanan yeni davranıştır. **Raporlar** ortak ekranı ürüne süzülü açar (15 §2).

23 Aralık 2026 · Tur 4; ChatGPT değerlendirmesi işlendi, sonuçlar bölüm 9'da. Çalışma belgesi; bu klasör dışında hiçbir depoya aktarılmaz. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.7'ye ve [ortak ekranlara](06-ortak-ekranlar.md) dayanır; onlarda yazılan burada yinelenmez.

**Kapsam:** [Destek Masası](#destek) · [Servis Yönetimi](#servis) (planlama, saha, atölye) · [MRP](#mrp) (planlama, istasyon) · [C2C Pazaryeri](#c2c) (operatör, moderatör). Bir ürünün ekranını yapan yalnız bölüm 1'i ve o ürünün bölümünü okur.

**Kaynaklar:** Companies'in dört ürün sayfası, `erp.md`, `sozluk.md`; Design Lab 1.2 DS 03, 12. **K** kaynakta yazılı · **Ö** öneri · **B** belirsiz. Kaynağı yazılmamış satır **Ö**'dür.

---

## 1. Ortak zemin

### 1.1 Dört ayrı "iş"

Bu ailede en çok karışan şey sözcüktür. Menüde, düğmede ve bildirimde yalın "iş emri" ve yalın "talep" **yazılmaz**.

| Kayıt | Soru | Sahibi | Kim kapatır |
|---|---|---|---|
| **Destek talebi** `#2184` | Müşterinin sorunu çözüldü mü? | Destek Masası | Temsilci, müşteriden doğrulayınca |
| **Servis iş emri** `SE-36` | Teknik müdahale yapıldı mı? | Servis Yönetimi | Teknik tamamlama; talebi kapatmaz (K) |
| **Üretim iş emri** `İE-41` | Ürün üretildi mi? | MRP | Yetkili kişi, kontroller bitince. **Son operasyonun bitmesi iş emrini kapatmaz** (§4.2) |
| **Görev** | Ekipten kim, ne yapacak? | WORK | Görevin sahibi |

### 1.2 Bir arıza dört ürünü nasıl geçer?

| Adım | Ekran | Ötekilerde görünen |
|---|---|---|
| 1 · Bayi yazar | Destek Masası, `#2184` | — |
| 2 · **Servis iş emri aç** | Servis Yönetimi, `SE-36`; talep dolu gelir | Talepte "SE-36 · planlanıyor" |
| 3 · Teknisyen gider, imza alır | Teknisyenin telefonu | Talepte "SE-36 · tamamlandı"; talep **açık kalır** |
| 4 · Temsilci bayiyi arar, kapatır | Destek Masası | — |
| 5 · Aynı lotta üç arıza | Servis › Arıza analizi → **Üretime inceleme öner** | MRP'de üretim iş emrinin sürümü ve lotu |

Her geçişte dönüş yeri açılan kayıttır (U4). Aynı istek yinelenirse yeni kayıt açılmaz, var olan öne gelir (K).

### 1.3 Kipler

| Yüz | Kip | Hub'da | Başlangıç |
|---|---|---|---|
| Destek temsilcisi | Tek yüzey, standart, klavye | Evet | Gelen kutusu |
| Servis planlama | Tek yüzey, standart | Evet | Bugün |
| Saha teknisyeni | Cep, dokunmatik, **çevrimdışı** (P9) | Kendi telefonu | Bugünkü ziyaretler |
| Servis atölyesi | İstasyon, dokunmatik | Hayır | Sıradaki cihaz |
| MRP planlama | **Tezgâh**, yoğun | Evet | `ANA` |
| MRP istasyonu | İstasyon, dokunmatik, **çevrimdışı** (P9) | Hayır | Sıradaki iş |
| C2C operatörü ve moderatörü | Tek yüzey, standart | Evet | Başlangıç |

**Neden yalnız MRP Tezgâh?** Planlamacı aynı anda plan, reçete, stok ve siparişi karşılaştırır; öteki üçünde kullanıcı bir listeden tek kayda iner.

### 1.4 Ortak kayıtlar (K8)

En geniş hâli; ekran 01 K8'in üç koşuluyla daralır:

| Ürün | Listeler |
|---|---|
| Destek Masası | **Kişi ve kuruluşlar** (15 §3) · Cariler · Siparişler · Hizmet faturaları (tekil paketin kendi faturası, K) |
| Servis Yönetimi | **Kişi ve kuruluşlar** (15 §3) · Cariler · Teklifler · Hizmet ve işçilik fiyatları · Stok ve araç deposu · Servis faturaları |
| MRP | Ürünler · Stok durumu · Siparişler · Satın alma talepleri |
| C2C Pazaryeri | Ürünler · Cariler (kurumsal satıcılar) · Komisyon faturaları |

### 1.5 Kaynaklardaki çelişkiler

| # | Çelişki | Bu belgede |
|---|---|---|
| Ç6 | `servis-yonetimi.md` çoğu yerde yalın "iş emri" diyor; `sozluk.md` ve `mrp.md` niteleyici istiyor | **Servis iş emri**, **Üretim iş emri** |
| Ç7 | **Çözüldü (22 Aralık).** `servis-yonetimi.md` fotoğrafın imhasını dosya uygulamasına yazıyordu | İmha **ortak dosya hizmetinindir**; AI Files onun üzerindeki uygulamadır, ayrıca edinilmez |
| Ç8 | `destek-masasi.md` "SLA" ve "hizmet taahhüdü" diyor; `sozluk.md` **Hizmet seviyesi** | **Hizmet seviyesi** |
| Ç9 | `mrp.md` ve `erp.md` ERP'nin **Tedarik masası**ndan söz ediyor; menü v5'te ve `03-erp.md`'de yoktu | `03-erp.md` Satın Alma › Bekleyenler'e eklendi |
| Ç10 | `c2c.md` mutabakatın "ERP'de" izlendiğini yazıyor; tekil pakette ERP yok | Operasyonel inceleme C2C'de (08 §1.1); finansal kesinleşme ERP'de ya da harici ERP'de |

---

<a id="destek"></a>

## 2. Destek Masası

**Soru:** Sıradaki müşteri kim, ne istedi, hangi şirket adına ne yanıt vereceğim?

### 2.1 Sol gezinme

Temsilci bütün gün kuyrukta çalışır; bu yüzden gelen kutusunun görünümleri **menüde klasör olarak** durur. G4'ün bilinçli istisnasıdır (P7).

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Gelen kutusu** › Bana atanan talepler · Atanmamış · Yanıt bekleyenler · Süresi yaklaşan · Tümü · **Masalarım** (yalnız birden çok masa varsa, K) · **Ertelenen** (M) | Sıradaki talebi açmak | Bildirim; İşlerim (yalnız bana atananlar) | Başlangıç. Başında **Talep aç** durur (telefonla gelen talep, K). Tek temsilcide Bana atanan ve Atanmamış yerine tek **Açık talepler** (M) | K |
| **Ön kabul** (yalnız kayıt varsa sayı) | Şirketi belirsiz mesajı doğru şirkete vermek | Gelen kutusu uyarısı | Müşteri geçmişi açılmadan karar verilir (K). Görünüm: **İstenmeyenler**, geri alınabilir | K |
| **Bilgi bankası** | Çözümü bulmak, makale yazmak | Talepte öneri | Makalede görünürlük seçilir: **Müşteriye açık · Yalnız ekip** (M). Kurum bilgisinin yeri Meridian'dır | K |
| **Hizmet kalitesi** | İlk yanıt, çözüm, memnuniyet; geciken talepler | Hub › Raporlar ve Analiz | Yöneticinin ekranı | K |
| **Ayarlar** | Masalar ve ekipler · hizmet seviyeleri ve takvim · **kurallar ve hatırlatmalar** (yönlendirme, alındı bildirimi, süre dolmadan uyarma ve devralacak ekip; K) · hazır yanıtlar · **memnuniyet sorusu** (talep kapanınca tek soru) · **müşteri portalı** | Komut | A7; hatlar Bağlantılarım'da | K |

**Sade:** Gelen kutusu · Bilgi bankası · Ayarlar. Hedefler (T2a): *Destek adresimi bağla · İlk talebimi yanıtla · Bir çalışma arkadaşımı ekle*.
**Gizli İK kategorisi** yetkisi olmayana çizilmez; sayısı da yansımaz (K, Y).

**Müşteri portalı** işletmenin kimliğindedir, bu dilin ve prototipin dışındadır. Bölümleri: **Taleplerim · Yeni talep · Yardım makaleleri** (K).

### 2.2 Talep ekranı

| Bölge | İçerik | Kural |
|---|---|---|
| Sol | Kuyruk | Kayıt açılınca kapanmaz |
| Orta | Zaman çizgisi: bütün kanallar tek akışta; altında yanıt alanı | — |
| Sağ (P8) | **Kişi ve kuruluş** · siparişler, koliler, faturalar (yetkiyle) · bağlı servis iş emri · AI Asistan | Cari yoksa açılmaz; talep cari oluşturmaz (K) |

**Hazır yanıt** yazım alanında `/` ile gelir. **Durum adları:** Açık · Yanıt bekleniyor · Beklemede · Çözüldü · Kapandı; çözüldü demek müşterinin doğruladığı anlamına gelmez.

**Yanıt alanı iki kiptir ve karıştırılamaz:** *Müşteriye yanıt* ("Mobilya A.Ş. mesajlaşma hattından") ile *İç not*. Kip adı düğmede de yazar: **Müşteriye gönder** / **Not ekle**. İç notun zemini farklıdır, ama ayrımı yalnız renk taşımaz.

Ayrım davranışta da vardır:

- Yanıt ve iç not **ayrı taslaklardır**. Kip değişince yazılan metin öteki alana taşınmaz; geri dönünce yerinde durur.
- Taslak talebe bağlıdır. Başka talebe geçince o talebin kendi taslağı gelir.
- `Ctrl Enter` yalnız etkin talebin etkin kipindeki eylemi çalıştırır.

### 2.3 Eylemler

| Kayıt | Birincil | Dönüşümler | Daha fazla |
|---|---|---|---|
| Destek talebi | **Yanıtla** | **Servis iş emri aç** · İkinci talep ayır (aynı konuşmadan) · Var olan talebe bağla · **Mükerrer olarak bağla** (M) | Üstlen · Devret · **Ertele** (tarihli, M) · **Dışarıya sor** (M) · Öncelik · Kategori · Fırsat öner (CRM) · Ödeme sözü öner (cari kartta aday) · Kapat |
| Ön kabuldeki mesaj | **Şirketi doğrula** | — | İstenmeyen |
| Makale | Yayımla | Talepten makale çıkar | Kullanıldığı talepler |

- **Kapat**, bağlı servis iş emri açıksa uyarır; servis tamamlandığında talep kendiliğinden kapanmaz (K).
- Servis Yönetimi yoksa düğme yerine **Dış servis referansı ekle** durur (K).
- Banka hesabı değişikliği istenirse talepte yalnız uyarı vardır, eylem yoktur (K).
- **Mükerrer olarak bağla:** ikinci talep kapanır, konuşması ilkinde görünür, geçmiş silinmez. **Yalnız aynı müşterinin** taleplerinde; başka müşterinin konuşması açılmaz.
- **Ertele** hizmet seviyesi saatini durdurmaz; tarihi gelince talep kuyruğa döner.
- **Dışarıya sor:** alıcı, metin ve ekler ayrı ayrı seçilir; iç not ve müşteri konuşması kendiliğinden gitmez. Yanıt aynı talepte ayrı iz olarak durur, müşteri görmez.

**Kısayollar:** `J` / `K` sonraki, önceki · `R` yanıtla · `N` iç not · `A` üstlen · `Ctrl Enter` gönder. Ajan yazdıysa ya da taahhüt içeriyorsa son kontrol açılır (E5).
**Sağ tık:** Aç · Üstlen · Devret · Öncelik › · Numarayı kopyala.
**Telefon:** `Bana atanan | Gelen kutusu | Ara`. `+` yoktur: talebi müşteri başlatır; telefonla gelen için "Talep aç" Gelen kutusu'nun başındadır.
**AI Asistan:** özet, benzer talep, taslak. Gönderim temsilcidedir (K); yapay zekâ müşteriye kendi başına yanıt vermez (bilinçli sınır).
**Sonraya bırakılanlar:** temsilci müsaitliği (ortak takvim oturunca) · etiket ve süre · toplu olay, talep türü, makro · makalenin dil sürümleri.

---

<a id="servis"></a>

## 3. Servis Yönetimi

### 3.1 Planlama (ofis)

**Soru:** Hangi işe kim gidecek, eksiği var mı, dönen işin parası ve raporu tamam mı?

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Bugün** | Yoldakiler, geciken ziyaret, eksikli iş, süresi yaklaşan tamir | Home kartı | Başlangıç | K içerik |
| **Servis iş emirleri** (görünümler: Planlanacak · Eksiği var · Kabul bekleyen · Faturaya aday · **Müşteri onayı bekleyen** (M) · **Dönüş bekleyen parça** (yalnız parça dönüşü izleniyorsa, K) · **Dış serviste** (servis ağı varsa, K)) | İşi bulmak, durumunu görmek | Destek talebi; cihaz kartı; komut | Ana kayıt. Başında **Servis iş emri aç** durur: Destek Masası olmadan da başlar (K) | K |
| **Takvim** (Gün · Hafta · **Harita**) | Teknisyen × saat; boşluk ve çakışma | İş emrindeki "Randevu ver" | Ortak takvimi Servis'e süzülü açar (15 §1). Harita işlerin adresini ve sırasını gösterir; **teknisyenin canlı konumu yoktur** (bilinçli sınır). **Plan öner** taslaktır, sıralanacak birden çok ziyaret varsa çıkar (K) | K |
| **Teknisyenler** | Becerisi, bölgesi, aracı | Takvim satırı | Servis'in kaydı; mesai ve izin HR'da | K |
| **Atölye** | Teslim alınan cihazlar, tamir süresi sayacı | İş emri | Kargo ve kabul akışı sahadan farklı. Başında **Cihaz kabul et** | K |
| **Bakım sözleşmeleri** | Kalan ziyaret hakkı, yaklaşan periyodik iş | Cari kart | Sözleşme ortak kayıttır; kullanım burada sayılır | K |
| **Cihazlar** | Seri no ile geçmiş ve garanti | Seri no komutta | Ortak kurulu cihaz kaydı | K |
| **Servis ağı** | Yetkili servisler, belge tarihleri, geri ödeme | Yönetim › Dış taraflar | Yalnız dış servisi olan kurumda (T1) | K |
| **Arıza analizi** | Hangi arıza tekrarlıyor; lot ya da seri izleniyorsa hangi lotta | Cihaz kartı | Üretime dönen bilgi | K |
| **Raporlar** | Çözüm süresi, tekrar ziyaret, garanti yükü | Hub | 15 §2 | M |
| **Ayarlar** | Beceri ve bölgeler · şikâyet ve çözüm listeleri · **iş türleri** (tahmini süre, beceri, form; M) · formlar · **müşteri iletileri** (randevu hatırlatma, yola çıkış; tek gönderim, Destek Masası varsa oradan) · fotoğraf saklama süresi (Yapılandırma'ya kısayol) | Komut | A7 | K |

**Sade:** Bugün · Servis iş emirleri · Cihazlar · Ayarlar.

**Servis iş emri** kartında iki şerit vardır. **Etkin aşama ayrıntılı, öteki tek satır özettir** ("Kapanış: henüz başlamadı", "Hazırlık tamamlandı"); özet tıklanınca açılır.

| Şerit | İçerik |
|---|---|
| **Hazır mı?** | Parça · teknisyen · garanti · randevu teyidi. Eksik olan yazar; **Parça ayır · Parça iste** (Ticari Çekirdek, K). **Eksikle yola çıkar** gerekçe ister (K) |
| **Kapanış** | Teknik tamamlama · müşteri kabulü · fatura · tahsilat. Dördü ayrıdır, tek "Tamamlandı" yoktur (K). Garanti ya da sözleşme kapsamında fatura ve tahsilat **Gerekmiyor** yazar |

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Servis iş emri | Duruma göre: Randevu ver · Raporu incele · **Teklif hazırla** (garanti dışı onarım, M) · Fatura adayını gönder | Teknisyen ekle · İkinci ziyaret · Garantiyi değerlendir · Talebi aç · Koliler |
| Ziyaret | Taşı ya da ata | Müşteriyi ara · Ziyareti iptal et (nedenli) |
| Atölyedeki cihaz | Sıradaki adımı başlat | Teslim alma belgesi · Muadil ürün iste · Dönüş gönderisi |

**Garanti dışı onarım (M):** tanı → **Teklif hazırla** (Ticari Çekirdek, ERP şart değil) → "Müşteri onayı bekliyor" → kabul edilince onarım sürer.

**Takvimde sürükle bırak** taslaktır; planlamacı kesinleştirir. Aynı teknisyene aynı saat verilemez (K). Klavye karşılığı: kaydı seç, `Randevu ver`.
**Sağ tık (takvim):** Aç · Teknisyen değiştir · Müşteriyi ara. **Ofisin telefonu:** `Bugün | Servis iş emirleri | + | Ara`; `+`: Servis iş emri aç.

### 3.2 Saha teknisyeni

**Soru:** Şimdi nereye, ne yapmaya, yanımda ne var?

`Bugün | Araçtaki parçalar | Ara`

Ziyaret tek akıştır; bir sonraki adım hep en alttaki büyük düğmedir:

`Yola çıktım → Vardım → Kontrol listesi → Fotoğraf → Parça → Rapor → İmza → Bitirdim`

| Yer | Kural |
|---|---|
| Çevrimdışı (P9) | Form, fotoğraf ve parça **ayrı ayrı** durum yazar: Bekliyor · Aktarıldı · Tamamlandı (K) |
| Parça | Takıldı · Araçta kaldı · Söküldü (emanet, garanti iadesi, hurda). Çevrimdışı sarf "geçici" yazar (K) |
| İmza | Hangi rapor sürümünün imzalandığı yazar. İmzadan sonra satır eklenirse **yalnız fark** yeniden imzalatılır (K) |
| Müdahale yapılamadı | Her adımda görünür; neden ister, ikinci ziyaret önerir |
| **Yeni arıza bildir** (M) | Başka cihazdaki arıza planlamacıya taslak düşer; ziyaret kendiliğinden açılmaz |
| İşçilik süresi (M) | Rapor adımında, ziyaret saatlerinden önerilir; teknisyen düzeltir. Faturalanacak süre yetkilinindir, kişi performansına dönüşmez |
| **Tahsilat al** (M) | Kapanışta, yalnız ücretli işte ve tahsilat yetkisi olanda. Yöntem seçilir, kayıt Ticari Çekirdek'tedir. Çevrimdışıyken doğrulanmamış kart ödemesi "alındı" görünmez. Yetkisi olmayan yalnız tahsilat talebi gönderir |
| Konum | Yalnız Yola çıktım, Vardım, Bitirdim anında; ekranda söylenir (K) |

Teknisyen yalnız o günkü kendi işlerini ve izinli cihaz geçmişini görür; iç maliyet çizilmez (K). Yetkili servisin teknisyeni aynı akışı kendi kuruluşu adına kullanır; İşlerim yerine kendi atamalarını görür (K).
**AI Asistan:** Rapor taslağı ve önceki onarımlardan adımlar. **Parça önerebilir**, dayanağıyla (K); sarfı kesinleştiremez. Garanti, ücret, stok hareketi ve fatura kararı yetkili kişidedir (K).

### 3.3 Atölye istasyonu

MRP istasyonuyla aynı düzendir (bölüm 4.3): kişi kart ya da PIN ile tanınır, tek cihaz açılır, büyük düğmeler. Fark: adet yerine **adımlar** (tanı, onarım, sınama), müşteriye görünen tamir süresi sayacı ve **cihazın geçmişi ile garantisi** (K).
**Sonraya bırakılanlar:** internetten randevu · yol masrafı · ürün geri çağırma · sayaca göre bakım.

---

<a id="mrp"></a>

## 4. MRP / Üretim

### 4.1 Planlama · Tezgâh rayı

**Soru:** Ne üreteceğim, ne zaman biter, önünde ne engel var?

Rayı MRP getirir (06 §9). Alan panelleri dört yuvalıdır (P2): Başlat · Kayıtlar · Bekleyenler · İzleme ve analiz.

| Öğe | Başlat | Kayıtlar | Bekleyenler | İzleme ve analiz |
|---|---|---|---|---|
| `ANA` Başlangıç | — | — | Bugün başlayacak, durmuş hat, malzeme bekleyen, geciken sipariş | Kokpit |
| `İŞ` İşlerim · `FAV` Favoriler | — | — | Ortak (06 §5) | — |
| `PL` **Planlama** | Yeni plan taslağı · Tarih provası · **İhtiyaç hesabını çalıştır** (M; sonuç öneridir, hangi andaki veriyle hesaplandığı yazar, ikinci kez başlatılmaz) | **Çizelge** · Yayımlanmış planlar | Onay bekleyen plan · Fazla çalışma talebi | Kapasite doluluğu · Plan–gerçekleşen |
| `İE` **Üretim iş emirleri** (ne üreteceğiz, hazır mı?) | Yeni üretim iş emri | Üretim iş emirleri | **Önerilen üretim iş emirleri** (gece hesabı, dayanağıyla: kabul et, değiştir, reddet; K) · **Planlanmamış siparişler** (ERP'deki "planlanmadı" buraya gelir; satırda sipariş miktarı değil, plana bağlanmamış miktar yazar) · Malzeme bekleyen · Başlayabilir · Kapanışı bekleyen · Anormal fire onayı | Gecikme nedenleri |
| `RÇ` **Reçeteler** | Yeni reçete · Yeni sürüm | Reçeteler · Rotalar · İş merkezleri (kartında **vardiya takvimi**, K) · **Seçenek kuralları** (yalnız ölçü, kumaş, renk gibi seçenekli üründe, K) | Eksik bilgi (kurulum doğrulayıcısı) | Nerede kullanılıyor |
| `AT` **Atölye** (canlı durum: şu anda ne oluyor?) | — | İstasyonlar · Bildirimler | Kalite kararı bekleyen · İncelemeye düşen bildirim | İş merkezi durumu · **Duruş nedenleri** (M; iş merkezi bazında, kişi bazında değil) |
| `FS` **Fason** | Gidiş irsaliyesi hazırla | Fason partileri | Eksik dönen · Geciken | Fasoncu performansı |
| `ML` **Maliyet** (yalnız yetkiyle, K) | — | Maliyet kartları | — | Plan–gerçekleşen fark · Fire |
| `TÜM` Tümü | — | Keşfet · Çalışma düzenim · **Üretim Ayarları** (A7) · Yönetim bağlantıları | — | — |

ERP'de açamadığı yetkili listeler varsa raya `KY` **Ortak kayıtlar** eklenir (K8).

**Sade profil (tek kişilik atölye):** `ANA` · `İŞ` · `İE` · `RÇ` · `TÜM`. İş merkezi, kapasite, fason ve lot kullanılmaya başlanınca belirir (K: "ihtiyaç duydukça"). Hedefler: *İlk reçetemi yaz · İlk üretim iş emrimi aç · Üretildi de*.

### 4.2 Çizelge ve kayıt eylemleri

| Yer | Davranış |
|---|---|
| Çizelge penceresi | İş merkezi × gün; tam genişlikte açılır, siparişe ve reçeteye yan pencerede bakılır |
| Taslak ve yayımlanmış plan | Başlıkta sürekli yazar. Atölye **yalnız yayımlananı** görür (K) |
| Taşıma | Taslağı değiştirir. Sağ panel: kayan siparişler, öne çekilecek satın alma, fazla çalışma |
| **Karşılaştır** | İki plan yan yana (K) |
| **Yayımla** | Etkilenen iş ve siparişlerle son kontrol. Ajan yayımlayamaz (K) |

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Üretim iş emri | Duruma göre: Atölyeye ver · Kalite kararı ver · Kapat | **Kullanılan malzeme** (M) · **Kullanılan lotlar** (lot izleniyorsa, M) · Böl · Alternatif bileşen · Satın alma talebi hazırla · Yeni reçete sürümüne geçir · Föy ve etiket bas · Siparişi aç |
| Tarih provası | **Dayanakları gör** | Satışa "Tahmin" olarak bildir. Söz verme eylemi yoktur; sözü satış verir (K) |
| Reçete | Yeni sürüm | Etkilenen üretim iş emirleri · Kullanıldığı yerler |
| İş merkezi | Düzenle | **Kapasiteden çıkar · Geri al** (nedenli; geri almaya yetkili karar verir, K) · Vardiya takvimi |
| Fason partisi | Dönüşü kaydet | Eksik için inceleme aç. "Fireye yaz" sonuç netleşmeden kapalıdır (K) |

**Kullanılan malzeme:** miktar reçeteden **öneri** olarak gelir; bildirilmeden gerçek sarf sayılmaz. Tüketim, fire, iade ve fark ayrı yazar; stok hareketi Ticari Çekirdek'tedir (K8).
**Lot izi iki yönlüdür:** hammadde lotundan mamule, mamulden hammaddeye; ürünün lot kartında da görünür.
İnsan vardiyası HR'da, iş merkezinin kapasitesi buradadır.

**Üretim iş emri dört ayrı durumdan geçer:**

| Durum | Ne zaman | Kim |
|---|---|---|
| Operasyon tamamlandı | Usta **Bitir** dedi; yalnız o operasyon | Usta |
| Üretim tamamlandı | Bütün operasyonlar bitti, miktar girildi | Sistem hesaplar |
| Kontroller tamamlandı | Kalite, üretim girişi, sarf ve bekleyen çevrimdışı bildirimler | İlgili yetkililer |
| **Kapatıldı** | Eksik kalmadı | Yetkili kişi; "Kapat" eksik varken nedenini yazar ve kapalıdır |

Sade profildeki **Üretildi** bu durumları tek adımda geçirir; açık kontrol varsa geçirmez ve hangisinin eksik olduğunu yazar.

**Kısayollar:** Tezgâh'ınkiler (06 §9.4) ve çizelgede `← → ↑ ↓` seçim, `Shift ←/→` bir gün kaydır (yalnız çizelge odaktayken, taslakta; CRM panosuyla aynı, `Alt ←` tarayıcıda geri gider), `Enter` ayrıntı.
**Telefon (planlamacı):** `Başlangıç | Üretim iş emirleri | Ara`. Çizelge okunur; plan masaüstünde yayımlanır.
**AI Asistan:** "Profil üç gün gecikirse?" → etkilenen siparişler ve taslak plan. Tarihi, kapasiteyi ve maliyeti MRP hesaplar, asistan açıklar (K).

### 4.3 Atölye istasyonu

**Soru:** Önümdeki iş ne, kaç yaptım?

| Bölge | İçerik |
|---|---|
| Üst | İstasyon adı · kişi · bağlantı ve **bekleyen bildirim sayısı** · Değiştir |
| Orta | Ürün, çizim, büyük sayaç: **84 / 120** |
| Alt | Altı büyük düğme: **Başlat / Duraklat · Adet bildir · Fire · Kalite · Talimat · Bitir**. Bitir yalnız **bu operasyonu** bitirir |

- Giriş kart ya da PIN ile; cihazın tanınması kişiye yetki vermez (K). Hareketsizlikte kişi düşer, **iş ve sayaç durur sanılmaz**: sayacın sürdüğü yazar.
- Duraklat neden ister; en sık dört neden büyük düğmedir.
- Yanlış bildirim silinmez: **Son bildirimi düzelt** yeni kayıt ekler (K).
- Menü, Hub, bildirim ve AI Asistan yoktur. Sıradaki iş "Bitir"den sonra kendiliğinden gelir; usta yayımlanmış sırayı görür, değiştiremez.

**Başka işe geç (Mustafa onayladı, 21 Aralık).** Duran bir iş bütün istasyonu bekletmez. Yedinci düğme değildir; Duraklat'ta neden seçilince çıkar.

| Adım | Ekran |
|---|---|
| 1 · Duraklat | Neden seçilir; süre ve gerçekleşen miktar korunur |
| 2 · **Başka işe geç** | Yayımlanmış planda bu istasyonda yapılabilecek **hazır** işler |
| 3 · Seç | Politika serbestse iş açılır; değilse "Vardiya amirinin kararı bekleniyor" |
| 4 · **Önceki işe dön** | Üstte duran iş çubuğu; kaldığı adet, reçete sürümü ve bildirimler aynen |

- Usta yayımlanmamış işe başlayamaz, başka istasyonun işini alamaz, operasyon sırasını ve malzeme tahsisini değiştiremez, kalite ve güvenlik engelini aşamaz, planı yayımlayamaz.
- Çevrimdışıyken yalnız önceden yetkilendirilmiş, cihazda doğrulanabilen işler görünür; ötekiler için geçiş isteği bekler.
- Planlamacı geçişi Atölye › Bildirimler'de görür; çizelge kendiliğinden değişmez.
- Uygun iş yoksa boş liste yerine nedeni yazar: "Bu istasyonda hazır başka iş yok".

---

<a id="c2c"></a>

## 5. C2C Pazaryeri (pazarı işleten)

**Soru:** Pazarımda hangi ilan, satıcı ya da anlaşmazlık karar bekliyor?

Alıcı ve satıcının pazarı işletmenin kimliğindedir, bu dilin dışındadır. Aşağıdaki **işletenin** ekranıdır.

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Başlangıç** | Karar bekleyen dosyalar, süresi yaklaşan, sonucu belirsiz ödeme | Home kartı | Günlük giriş | K içerik |
| **Moderasyon** (görünümler: Bildirilen ilan · Hak sahibi şikâyeti · Doğrulama · **İtirazlar** (kaldırma kararına; yeniden yayımlama ayrı kayıttır, K) · **Bildirilen değerlendirme** (K) · **Bildirilen mesaj ve üye** (M)) | İlanı kaldırmak ya da bırakmak | İşlerim (bana atananlar) | Süreli kuyruk | K |
| **Uyuşmazlıklar** | İki tarafın kanıtıyla karar vermek | İşlem kartı | Parayı durduran iş; ayrı yetki | K |
| **İlanlar** | Yayındaki ilanı bulmak | Komut | Bütün ilanlar | K |
| **Üyeler** (görünümler: Satıcılar · **Alıcılar** · **Silme istekleri**, K) | Doğrulama, kapasite, risk işareti | İlan; kişi kartı | Etkin satıcı lisansla sayılır | K |
| **İşlemler** (görünümler: Sonuç belirsiz · **Serbest bırakılacak** · **Durdurulan**, nedeniyle (K) · **Gönderilmeyenler** (M)) | Para nerede bekliyor | Uyuşmazlık | Ödeme kuruluşundaki durum; Rebirth para tutmaz (K) | K |
| **Mutabakat** | Kuruluşun hesap özeti ile işlemler | Başlangıç uyarısı | Operasyonel inceleme (08 §1.1). **Dönemsel bildirim** burada hazırlanır, biçimi ülke paketinden (K) | K |
| **Pazar sayfaları** | Vitrin ve tasarım | — | Pazar CMS'e bağlıysa CMS'i açar (08 §5.1 ile aynı kural) | K |
| **Raporlar** | Pazarın hacmi, iade ve uyuşmazlık oranı | Hub | 15 §2 | M |
| **Ayarlar** | Kategoriler, **kategoriye özel alanlar** ve kurallar · **ücret politikası (sürümlü)** · serbest bırakma kuralı · satıcı kabulü | Komut | A7 | K |

**Yetki bölünmesi menüyü belirler (K):** Pazar yöneticisinde Uyuşmazlıklar'ın mesajları çizilmez; moderatörde Mutabakat ve ücretler yoktur; finansta ilan kaldırma yoktur. Küçük işletmede hepsi aynı kişide olabilir, menü yine aynıdır.

### 5.1 Uyuşmazlık dosyası

| Bölge | İçerik |
|---|---|
| Üst | Tutar nerede bekliyor · kalan süre · iki taraf |
| Orta | **Karşılaştırma:** satış anındaki ilan · alıcının kanıtı · **satıcının kanıtı**, eşit ağırlıkta. Satıcı kanıt sunmadıysa "Yanıt bekleniyor" ve son tarih yazar. İlanın bugünkü hâli gösterilmez (K) |
| Sağ | Yazışma (yalnız dosyaya bağlı) · kargo hareketleri · AI Asistan: Doğrulandı, Çelişki, İncelenemedi (K) |
| Alt | **Karar ver ▾** Tam iade · Ürün iadesiyle iade · Kısmi iade · Satıcı lehine |

Karar düğmesi sonucu yazar: "Kısmi iade · alıcıya 3.000 TL, satıcıya 8.280 TL". Gerekçe zorunludur. Karar vermeden önce önizleme, geçerli olanları gösterir: ürün iadesi koşulu · iade kargosunu ödeyecek taraf · komisyon ve koruma bedelinin durumu · ödeme kuruluşuna gidecek talimat · bağımsız onay gereği.

**Karar ile para ayrı durumlardır:** Karar verildi → Onay bekliyor → Talimat iletildi → **Para aktarıldı** (yalnız ödeme kuruluşu doğrulayınca).

Para talimatı **bağımsız onaya** gider (K). Küçük pazarda aynı kişi hem moderatör hem finans olabilir; kendi kararını yine de onaylayamaz, ikinci bir yetkili gerekir. Moderatör taraflardan biriyse dosya açılmaz, başka yetkiliye geçer (K). Ajan karar veremez (K).

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Bildirilen ilan | Bırak ya da Kaldır (nedenli) | Satıcının öteki ilanları · Toplu kaldır → Birlikte incele |
| Üye | Doğrulamayı gör | Risk işareti · Yeni işlemi durdur · Kapasiteden düşür · **Askıya al** · **Ödemeyi beklet** (M; iki ayrı yetki, nedenli ve süreli; bekletme bağımsız onaya gider) |
| Yayındaki ilan | Kaldır (nedenli) | **Marka doğrulamasını geri çek** (K; işaret kalkar, taraflara haber gider) · Yeniden yayımla |
| Gönderilmeyen satış (M) | Satıcıya hatırlat | **Uyuşmazlık olmadan iptal**: iki taraf ister, kargo ve ödeme durumu uygunsa. Belirsizse kendiliğinden iade olmaz |
| Belirsiz ödeme | Durumu sorgula | İncelemeye al. "Yeniden tahsil et" yoktur (K) |

**Bildirilen mesaj:** yalnız bildirenin seçtiği mesajlar açılır; yazışmanın kalanı moderatöre kapalıdır.
**Satıcının ekranı** işletmenin kimliğindedir, **prototip kapsamında değildir**. Bölümleri: İlanlarım · Satışlarım · Tekliflerim · İtirazlarım · Ödemelerim · Hesabım.
**Sonraya bırakılanlar:** ücretli öne çıkarılan ilan (gelince ilanda "Öne çıkarıldı" yazar) · pazarı üyenin gözüyle görme.

**Kısayollar:** Moderasyon ve uyuşmazlık listesinde `J` / `K`; karar için tuş yoktur.
**Telefon:** `Başlangıç | Moderasyon | Uyuşmazlıklar | Ara`. Karar telefonda verilebilir, karşılaştırma alt alta dizilir.
**Kapalı ağ:** Yalnız ödemesiz pano: İlanlar ve Ayarlar kalır; işlem, uyuşmazlık ve mutabakat çizilmez (K).

---

## 6. Kısa kodlar

`gk` Gelen kutusu · `sie` Servis iş emirleri · `tkv` Takvim · `uie` Üretim iş emirleri · `czl` Çizelge · `mod` Moderasyon. Denetim: 13 §3.

## 7. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü.

| Kullanıcı | Senaryo | Sonuç |
|---|---|---|
| İlk kez kullanan işletme sahibi | Tek kişilik atölyede ilk üretimi kaydetmek | Reçete → üretim iş emri → Üretildi. **Risk:** Tezgâh rayı beş düğmeyle bile tek kişiye fazla görünebilir; sade profilde tam metin ray (T5) şart |
| Deneyimli operasyon çalışanı | Günde 80 talep | `J` `R` `Ctrl Enter` ile eller klavyede. **Risk:** iç notu müşteriye göndermek; düğme adı ve kip ayrımı bunun için |
| Kurumsal yönetici | Üç şirketin taleplerini tek ekiple yönetmek | Kutu ortak, yanıt talebin şirketinden; rapor şirket bazında |
| Yapay zekâya iş devreden | "Montaj 1 durdu, Ekin Bayi'yi kurtar" | Taslak plan ve gecikme iletisi; yayım ve gönderim insanda |

## 8. En sık işlemler (R2)

Hepsi **varsayım**.

| Ürün | İşlemler |
|---|---|
| Destek Masası | Yanıtlamak · üstlenmek · kapatmak · servis iş emri açmak · talebi bağlamak |
| Servis planlama | Randevu vermek · eksiği gidermek · raporu incelemek |
| Saha teknisyeni | Vardım · parça · fotoğraf · imza |
| MRP planlama | Malzeme bekleyene bakmak · işi taşımak · yayımlamak · tarih provası |
| İstasyon | Adet bildirmek · duraklatmak · bitirmek |
| C2C | İlan kararı · uyuşmazlık kararı · satıcı doğrulamak |

## 9. Değerlendirme sonucu (ChatGPT, 21 Aralık)

| Konu | Sonuç |
|---|---|
| Yalnız MRP Tezgâh | Kabul. Servis takvimi tam genişlikte açılabilir, ürün tek yüzey kalır |
| Destek klasörleri (G4 istisnası) | Kabul; aynı kutunun görünümleridir, öteki ürünlere yayılmaz |
| Hazırlık ve Kapanış | Etkin aşama ayrıntılı, öteki özet; "Gerekmiyor" durumu eklendi |
| Atölye ve Üretim iş emirleri | Ayrı kalır; aynı kayıtlara bağlıdır |
| Ustanın başka işe geçmesi | Kontrollü geçiş. **Onaylandı** (Mustafa) |
| Moderasyon ve Uyuşmazlıklar | Ayrı kalır; Başlangıç'ta özetleri birlikte |
| K8 | Kayıt türü bazında karar; yinelenen listeler çıkarıldı (01, 1.3) |
| İş emrinin kapanması · iç not taslağı · P9 sınırı · parça önerisi · satıcı kanıtı | Düzeltildi (§4.2, §2.2, 01 P9, §3.2, §5.1) |

## 10. Katalog sayfalarına sonra işlenecekler

**İşlendi (23 Aralık).** Bu listedeki maddeler katalog sayfalarına aktarıldı.

- `servis-yonetimi.md`: yalın "iş emri" → "servis iş emri" (Ç6); ~~fotoğraf imhası ortak dosya hizmetinde (Ç7)~~ işlendi, 22 Aralık.
- `destek-masasi.md`: "SLA", "hizmet taahhüdü" → "hizmet seviyesi" (Ç8).
- `c2c.md`: mutabakatın operasyonel ve finansal kısmı (Ç10).
- Genel: "ERP'de açılır" cümleleri kural K8 ile gözden geçirilir.
