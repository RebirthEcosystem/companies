# Ticari aile gezinmesi · Taslak 2

Taslak 2: ChatGPT'nin 21 Aralık değerlendirmesi işlendi (bölüm 11). "Bayi gözüyle gör" ve şoförün çevrimdışı çalışması Mustafa tarafından onaylandı.

21 Aralık 2026 · Tur 3. Çalışma belgesi; bu klasör dışında hiçbir depoya aktarılmaz. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.2'ye ve [ortak ekranlara](06-ortak-ekranlar.md) dayanır; üst çubuk, İşlerim, Hub, AI Asistan paneli ve ortak kısayollar burada yinelenmez.

**Kapsam:** [Orbit](#orbit) · [POS](#pos) (kasa ve müdür) · [B2B](#b2b) (yönetim) · [E-Ticaret](#e-ticaret) (yönetim) · [Lojistik](#lojistik) (ofis ve şoför) · [Pazarlama ve Sadakat](#pazarlama). Bir ürünün ekranını yapan yalnız bölüm 1'i ve o ürünün bölümünü okur.

**Kaynaklar:** Companies'in altı ürün sayfası, `satis-ve-yayin-noktalari.md`, `sozluk.md`; Design Lab 1.2 DS 02, 03, 12. **K** kaynakta yazılı · **Ö** öneri · **B** belirsiz. Kaynağı yazılmamış satır **Ö**'dür.

---

## 1. Altı ürünün ortak zemini

### 1.1 Kim neyin ekranıdır?

Altısı da Ticari Çekirdek'in kayıtlarını kullanır. Menülerde aynı sözcük geçebilir; sahibi tektir.

| Kayıt ya da iş | Sahibi | Öteki ürünlerde nasıl görünür? |
|---|---|---|
| Sipariş | Ticari Çekirdek | Her ürün **aynı sipariş kartını** kendi başlangıç görünümüyle açar (K1); listesi kendi noktasına süzülüdür |
| Fiyat ve fiyat kampanyası | Ticari Çekirdek fiyat kuralları | Okunur. "Fiyatı değiştir" fiyat listesini açar |
| Stok, tahsis, rezervasyon | Ticari Çekirdek | Orbit çok noktalı yönetir; E-Ticaret ve B2B kendi noktasını görür |
| Satış ve yayın noktası | Ortak ekran (K6) | Altısından da açılır; Hub'da kutucuğu yoktur |
| Yayın hazırlığı | Ticari Çekirdek | ERP'de Yayına Hazırlık, Orbit'te Yayın Matrisi (aynı kayıt) |
| Fatura, tahsilat, geri ödeme, finansal kesinleşme | ERP Finans (ya da harici ERP) | Durumu okunur |
| Mesaj gönderimi, izin denetimi | İletişim Merkezi | Pazarlama planlar, İletişim gönderir |

**"ERP" yazan yollar kural K8'e göre açılır:** kullanıcının ERP erişimi yoksa aynı kaydın ortak Ticari Çekirdek ekranı gelir. Bu altı ürünün **Ortak kayıtlar** grubu (yalnız ERP erişimi olmayan kullanıcıda):

| Ürün | Listeler |
|---|---|
| Orbit | Ürünler · Fiyat listeleri · Stok durumu |
| POS müdürü | Ürünler · Stok durumu |
| B2B | Ürünler · Cariler · Fiyat listeleri ve koşullar · Teklifler |
| E-Ticaret | Ürünler · Fiyat listeleri ve koşullar · Stok durumu |
| Lojistik | Siparişler ve sevkiyatlar |
| Pazarlama ve Sadakat | Fiyat kuralları |

**Mutabakat iki aşamadır ve ayrı durum yazar.** *Operasyonel inceleme* ürünündür: Orbit pazaryeri hakedişini, Lojistik taşıyıcı farkını, POS kasa ve cihaz farkını kapatır. *Finansal kesinleşme* ERP Finans'ındır (ya da harici ERP'nin). "İncelendi · finansal kesinleşme bekliyor" ayrı bir durumdur.

### 1.2 "Bunu hangi ürünün menüsünde arayacağım?"

| İhtiyaç | Yer | Sanılan ama olmayan yer |
|---|---|---|
| Ürünü bir siteye ya da mağazaya atamak | Ürün kartı › Yayına Hazırlık; Orbit › Yayın Matrisi | E-Ticaret, B2B (yalnız kendi noktasında sonucu gösterir) |
| M2'de %10 indirim | İskonto ve kampanya koşulları (ERP › Ürünler; ERP yoksa Ortak kayıtlar) | Pazarlama (yalnız **duyurur**) |
| Bayinin limitini aşan siparişi onaylamak | İşlerim › Onayımda | B2B (durumu gösterir) |
| Koli nerede? | Lojistik; sipariş kartındaki bağlantı | ERP (sevkiyatı gösterir, koliyi değil) |
| Pazaryerinin yatırdığı tutar tutmuyor | Orbit › Mutabakat | ERP Finans (sonucunu alır) |

### 1.3 Kipler ve ortak kararlar

| Ürün | Kip | Hub'da | Başlangıç |
|---|---|---|---|
| Orbit | Tek yüzey, yoğun | Evet | Başlangıç |
| POS kasası | Kendi düzeni (P7), dokunmatik | Hayır; kasa kendi girişiyle açılır | Satış ekranı |
| POS müdürü | Tek yüzey; telefonda Cep | Evet | Bugün |
| B2B, E-Ticaret | Tek yüzey, standart | Evet | Başlangıç |
| Lojistik ofis | Tek yüzey, yoğun | Evet | Bugün |
| Lojistik şoför | Cep, dokunmatik | Kendi telefonu | Bugünkü sefer |
| Pazarlama ve Sadakat | Tek yüzey, standart | Evet | Başlangıç |

- **Orbit ve Lojistik ofisi Tezgâh değil tek yüzeydir.** DS ikisinde "T ya da Y" diyor. Gerekçe çalışma alışkanlığıdır: matris, gönderi listesi ve sefer bütün genişliği ister; kullanıcı aynı anda dört belgeyle değil tek listeyle çalışır. Kayıtları Tezgâh'ta pencere olarak açılır (U5).
- **Çalışma bağlamı:** şirket ve gerektiğinde nokta. Liste çok şirketli olabilir; toplu işlem tek şirkette yapılır (K).
- **Ayarlar** her ürünün sol gezinmesinin en altındadır (A7).
- **Bağlantı profili:** Kısıtlı ve kapalı ağda kapanan iş menüden silinmez; nedeni yazar (Y, "geçici olarak engelli"). Yalnız kurulumda hiç açılmayan bölüm çizilmez.

### 1.4 Kaynaklardaki çelişkiler

| # | Çelişki | Bu belgede |
|---|---|---|
| Ç1 | `orbit.md` başlangıcına **Kontrol Merkezi** diyor; `sozluk.md` "Merkez" sözcüğünü yalnız ürün ve hizmet adlarına ayırıyor | **Başlangıç** |
| Ç2 | `orbit.md` "kanal" diyor; sözlükte kanal yalnız iletişim yoludur | Menülerde **nokta** |
| Ç3 | "Ödeme belirsiz" (`pos.md`, `e-ticaret.md`) ile "Sonuç belirsiz" (`sozluk.md`) | İç ekranda **Sonuç belirsiz**; müşteriye **Ödeme sonucu doğrulanıyor** (sözlük) |
| Ç4 | Sayfa, tema ve sözleşme metni hem E-Ticaret'te hem CMS'te var | Mağaza CMS yönetimine **bağlanmışsa** tek yer CMS'tir; E-Ticaret'teki satır oraya götürür (bölüm 5.1) |
| Ç5 | "Kampanya" iki şeydir: fiyat kuralı (ERP) ve duyuru (Pazarlama) | Pazarlama'da menü adı **İletişim kampanyaları** |

---

<a id="orbit"></a>

## 2. Orbit

**Soru:** Hangi ürün hangi noktada, hazır mı, yayında mı, parası geldi mi?

### 2.1 Sol gezinme

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Başlangıç** (Ç1) | Müdahale bekleyenler: yayını bekleyen, eşitlemesi geciken, tutarı uyuşmayan | Home kartı; İşlerim (bana atananlar) | Günlük giriş | K |
| **Yayın Matrisi** | Ürün × nokta: atama, hazırlık, son yayın | ERP ürün kartı › Yayına Hazırlık | Ana ekran; aynı kayıt | K |
| **Tahsis ve eşitleme** | Hangi noktaya kaç adet; son eşitleme ne zaman | Matriste hücre; ürün kartı | Çok noktalı bakış yalnız burada | K |
| **Vitrin sıralaması** | Sitede ve portalda ürün sırası | CMS vitrininden bağlantı | Nokta bazında ayrı sıra | K |
| **Siparişler ve iadeler** | Pazaryeri siparişinin aktarımı, sevki, iadesi | Sipariş kartı; komut | Nokta süzgeçli ortak liste | K |
| **Mutabakat** | Beklenen ile yatan tutar | Başlangıçtaki uyarı | Pazaryeri hesabının tek yeri | K |
| **Kârlılık** | Nokta satışı ne bıraktı | ERP › Satış Noktası Performansı | Yalnız finans yetkisiyle (Y) | K |
| **Noktalar** | Mağaza, site, portal tanımı | Öteki ürünlerin Ayarlar'ı | Ortak ekranı açar (K6) | K |
| **Ayarlar** | Varsayılan tahsis kuralı, eşitleme aralığı, eşleme kuralları | Komut | A7 | Ö |

**Sade:** Başlangıç · Yayın Matrisi · Siparişler ve iadeler · Ayarlar. **Standart:** + Tahsis, Vitrin, Mutabakat. **Yoğun:** + Kârlılık, Noktalar. İlk hedefler (kural T2a): *İlk noktamı bağla · İlk ürünümü yayımla · İlk siparişimi gör*.

### 2.2 Yayın Matrisi

| Yer | Davranış |
|---|---|
| Hücre | Kapsam dışı · Eksik · Hazır · Yayında · Yayın doğrulanmadı. **Renk tek başına anlam taşımaz**, sözcük yazar |
| Hücreye dokunmak | Sağ panel: o noktadaki sunum, eksikler, son yayın sonucu, tahsis |
| Birincil eylem (panelde) | Eksik varsa **Eksiği tamamla**; hazırsa **Yalnız bu noktada yayımla** |
| Satır, sütun ya da çoklu seçim | **Birlikte incele** → etkilenen ürün ve noktalar → yayımla. Doğrudan toplu yayın yoktur (K) |
| Kapsam dışı bırak | Eksikler listesinden düşer (K) |
| Görünüm ▾ | Eksikler · Eşitlemesi geciken · Yayımlanmamış değişiklik · Kaydet |
| Klavye | Ok tuşları hücre · `Enter` panel · `Space` seç |

### 2.3 Kayıt eylemleri

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Noktadaki sunum | Kaydet | Ana karttan gelen değere dön · Önizle · Ürün kartını aç |
| Pazaryeri siparişi | Sevk bildir | Etiketi al · Hedefte durumu sorgula (sonuç belirsizse; yeniden aktarma ondan sonra) · Koliler (Lojistik) |
| Mutabakat farkı | Siparişlere in | İncelemeye al · Tamamla ve ERP'ye gönder. "Gider yaz" yoktur (K) |

**Sağ tık (hücre):** Aç · Kapsam dışı bırak / kapsama al · Ürün kartını aç · Son sonucu gör.
**Telefon:** `Başlangıç | Siparişler | Mutabakat | Ara`. Matris telefonda ürün başına nokta listesine döner; toplu yayın masaüstündedir.
**AI Asistan (Ticaret Kâhyası):** "A mağazasında neden yayında değil?" · "Eksik başlıkları öner". Öneri yayını değiştirmez (K).

---

<a id="pos"></a>

## 3. POS

İki ayrı yüz, tek ürün: **kasa** menüsüzdür, **müdür** ekranı sıradan bir uygulamadır.

### 3.1 Kasa

**Soru:** Müşteri bekliyor; bu satışı en az dokunuşla nasıl bitiririm?

| Bölge | İçerik | Kural |
|---|---|---|
| Müşteri alanı | **Üye bul** · seçili üye ve puanı | Satış listesinin üstünde, hep görünür |
| Üst | Kasa adı · mağaza · bağlantı durumu · kasiyer ve vardiya · Kilitle | Hub, bildirim ve AI Asistan **yok** (K) |
| Sol / orta | Tek satış listesi; altında **her zaman odakta** barkod alanı | Okutma için dokunmak gerekmez. Kasiyer adet, telefon ya da başka bir alan yazarken odak **zorla alınmaz**; alan kapanınca barkoda döner |
| Sağ | Dokunmatik ürünler ve arama; seçili satırda tuş takımı | — |
| Alt | Büyük toplam · **Öde** · **Beklet** · **Bekleyenler (2)** | Öde en büyük düğmedir; yerleri değişmez |

**Seyrek işler tek düğmede: `İşlemler`.** Menü ağacı yerine tek sayfa, büyük düğmeler:

| Grup | Eylem | Neden ayrı |
|---|---|---|
| Sepet | Sepeti devral · Sepeti iptal et | Devralmak açık bir eylemdir (K) |
| Müşteri | Alıcı seç (fatura) · Teslim edilecek sipariş | Mağazadan teslim yeni satış açmaz (K) |
| İade | Fişle iade · Fişi yok | Fişsiz iade politikaya ve müdür onayına bağlı (K) |
| Vardiya | Sayım · Kasayı devret · Vardiyayı kapat · Satışsız çekmece aç | Hepsi ayrı kayıt olur (K) |

**Satır eylemleri** (satıra dokununca): adet · indirim iste · şimdi / sonra teslim · etiket fiyatını uygula · sil.

| Durum | Ekranda |
|---|---|
| Ödeme yanıtı yok | **Sonuç belirsiz** tam ekran bandı: "İlk işlem sorgulanıyor". Öde kapanır, ikinci çekim başlamaz; çıkış yalnız Bekle ya da Başka yöntem (politikaya göre) (K). Başka yöntem ilk ödemeyi **başarısız saymaz**: ilk işlem referansıyla belirsiz kalır, yenisi ayrı izlenir; ikisi de gerçekleşirse inceleme açılır |
| Mali belge kesinleşmedi | "Tamamlandı" yazmaz (K) |
| Kasiyer sınırı aşıldı | Kasiyer ekranında "Müdür onayı bekleniyor · 0:45" ve **Sepeti beklet**. Müşteri ekranında geri sayım **yoktur**: "İşleminiz kontrol ediliyor". Müdür **telefonundan** ya da **aynı kasada kendi hesabıyla** onaylar; süre dolarsa onay sayılmaz (K). Süre bitince satış iptal olmaz: yalnız istek düşer, sepet durur, yeniden istenebilir |
| Düğüm bağlantısı kesik | Üstte sürekli yazar; kapanan işler düğmede nedenini söyler: iade, puan harcama, mağaza kredisi (K) |

**Klavye:** Yazı alanı hep odakta olduğu için harfli kısayol **kullanılmaz**; işlev tuşları (`F2`–`F9`) (K DS). Eşleme donanım kararıyla kesinleşir (**B**). `Esc` satışı silmez.
**Ayarlar:** kasada yoktur; yetkili yönetici erişimiyle açılır (A7).

### 3.2 Müdür

**Soru:** Bugün mağazamda ne oldu, hangi kaydı açmalıyım?

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Bugün** | Açık vardiyalar, onay bekleyenler, belirsiz ödemeler, gün özeti | Home kartı; İşlerim | Başlangıç | K |
| **Vardiyalar** | Kim, hangi kasada; sayım, devir, kapanış | Bugün | Kasanın sorumluluk kaydı | K |
| **Satışlar ve iadeler** | Fişi bulmak | Sipariş kartı; komut | Mağaza süzgeçli | K |
| **Gün sonu** | POS, mali cihaz, banka cihazı ve sayım yan yana | Bugün'deki fark | Dört kaynağın tek karşılaştırması | K |
| **Fiyat ve etiketler** | Uygulanan etiket farkları; basılacak etiketler | ERP › Etiket bas | Mağazanın raf işi | K |
| **Ayarlar** | Kasalar, indirim sınırları, fişsiz iade politikası | Komut | A7; numara serileri Yapılandırma'da | K |

**Gün sonu eylemleri:** Nedeni incele · Farkı açıklamayla kaydet · Vardiyayı kapat. Üç durum ayrı yazar: **sayım, vardiya kapanışı, finansal mutabakat** (K). "Farkı kapat" yoktur; karar ERP Finans'tadır (K).

**Müdürün telefonu:** `Bugün | Onaylar | Vardiyalar | Ara`. **Onaylar**, İşlerim › Onayımda'nın POS süzgeçli hâlidir (İ). Kasada müşteri beklediği için bildirimi doğrudan karar kartını açar.
**AI Asistan:** Yalnız müdürde; gün sonunu özetler, kişiyi "şüpheli" diye etiketlemez (K).

---

<a id="b2b"></a>

## 4. B2B (satıcının yönetim ekranı)

**Soru:** Hangi bayi neyi, hangi koşulla görüyor; siparişi nerede takıldı?

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Başlangıç** | Yeni siparişler, teyit ya da onay bekleyenler, itirazlar, eşleşmeyen dosyalar | Home kartı | Günlük giriş | K içerik |
| **Siparişler** (görünümler: Teyit gerekiyor · Onay bekliyor · Kısmi sevk) | Bayi siparişinin nerede durduğu | ERP › Satış; sipariş kartı | Portal süzgeçli ortak liste | K |
| **Bayiler** | Bayinin grubu, kullanıcıları, görebildikleri | Cari kart; Kişi ve Kuruluş | Portal ilişkisi; cari ERP'dedir | K |
| **Teklif istekleri** | Portaldan gelen özel fiyat talebi | CRM fırsatı | Teklif ERP'de hazırlanır | K |
| **İtirazlar ve dekontlar** | Ekstre itirazı, ödeme beyanı | Cari › mutabakat | Bayiden gelen beyan; kararı ERP verir | K |
| **Portal** (Görünürlük · Ürünler · Tasarım · Duyuru alanı) | Stok nasıl gösterilsin, bayi neyi görsün | Noktalar ortak ekranı | Bayinin deneyimi | K / Ö |
| **Ayarlar** | Kur sabitleme anı, plasiyer teyidi, yayımlanacak alanlar | Komut | A7 | K |

**"Bayi gözüyle gör"** üst araç çubuğunda durur (Mustafa onayladı, 21 Aralık). Bayi hesabına giriş **değildir**, salt okunur önizlemedir:

- Bayi, portal ve gerekirse bayi kullanıcı rolü seçilir.
- Üstte sürekli bant: "Önizleme · Ekin Bayi gözüyle · işlem yapılamaz". Sepete ekle, öde ve gönder çalışmaz.
- Bakan kişi kendi yetkisini aşan veriyi göremez. İki boşluk ayrı yazar: **"Bayi görmüyor"** ile **"Sizin yetkiniz yok"**. Portal yöneticisi bakiye ve siparişleri burada da görmez.

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Portal siparişi | Siparişi aç (Ticari Çekirdek) | **Koşul künyesi** · İşlem Zinciri (kim istedi, kim hazırladı) · Koliler |
| Bayi | Görünürlüğü düzenle | Bayi gözüyle gör · Grup değiştir · Kullanıcılar (dış taraf erişimi, Yönetim'de) · Cari kart |
| Plasiyer siparişi | Bayiye teyide gönder | Teyitsiz gönder (yalnız politika izin veriyorsa) |

**Portal yöneticisi bayi bakiyelerini görmez** (K): Siparişler ve İtirazlar o kişiye çizilmez.
**Plasiyerin telefonu:** `Bayiler | Siparişler | + | Ara`; `+`: Sepet hazırla. Limit istisnasını plasiyer onaylayamaz (K).
**Bayinin portalı** işletmenin kimliğini taşır, bu dilin dışındadır. En az şu bölümleri vardır: Ürünler · Sepet · Siparişlerim · Tekliflerim · Ekstre ve ödeme · Onaylar · Kullanıcılar (son ikisi yetkiyle) (K).
**AI Asistan:** "Sevk edilmiş ama faturalanmamış portal siparişleri" → taslak; fatura düzenlemez (K).

---

<a id="e-ticaret"></a>

## 5. E-Ticaret (mağaza yönetimi)

**Soru:** Mağazam satıyor mu; hangi sipariş, ödeme ya da iade benden bir şey bekliyor?

### 5.1 Sol gezinme

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Başlangıç** | Bugünkü sipariş, sonucu belirsiz ödeme, süresi yaklaşan iade | Home kartı | Günlük giriş | K içerik |
| **Siparişler** | Müşterinin siparişi, onayladığı metin ve fiyat | Sipariş kartı; Destek Masası | Site süzgeçli ortak liste | K |
| **İadeler ve iptaller** | Süre sayacı, geri ödeme durumu | Sipariş; İşlerim (son gün görevi) | Süreli iştir, siparişlerin içinde kaybolmaz | K |
| **Ödemeler** (görünüm: Sonuç belirsiz) | Banka yanıtı gelmeyen işlem | Başlangıç uyarısı | Referansla izlenir; tahsilat ERP'dedir | K |
| **Ürünler** | Siteye atanan, hazır, yayında, satışta | ERP › Yayına Hazırlık; Orbit | Bu sitenin süzgeci; atama aynı kayıt | K |
| **Bırakılan sepetler** | Müşteri nerede vazgeçti | Raporlar | Hatırlatma Pazarlama'da planlanır | K |
| **Yorumlar** | Satın alan müşterinin yorumu | Ürün sayfası | — | K |
| **Mağaza sayfaları** (Sayfalar · Tema · Sözleşme metinleri) | Vitrini ve ödeme sayfalarını düzenlemek | — | **Bu mağaza CMS yönetimine bağlıysa satır CMS'i aynı site ve şirketle açar** (Ç4). CMS'in edinilmiş olması yetmez. Tek site, tek içerik kaynağı, tek düzenleme ekranı | K |
| **Ayarlar** | Ödeme yöntemleri, kapıda ödeme, teslimat, rezervasyon süresi, kota kuralı | Komut | A7 | K |

**Sade:** Başlangıç · Siparişler · İadeler ve iptaller · Ürünler · Mağaza sayfaları · Ayarlar. Hedefler: *Ürünümü mağazaya koy · Ödeme hesabımı bağla · Sözleşme metinlerimi tamamla · Mağazamı aç*. **Mağazamı aç** eksikleri tek listede gösterir; ödeme hesabı ancak burada zorunlu olur (T2).

**Siteyi aç** üst araç çubuğundadır (CMS ile aynı yer).

### 5.2 Kayıt eylemleri

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Sipariş | Sevke hazırla (ERP) | **Müşterinin onayladığı hâli gör** (metin, fiyat, görsel) · Koliler · Talepler |
| Stoku kalmamış ödenmiş sipariş | **Seçenekleri incele:** tedarikten ayır · iptal ve geri öde | Müşteriye kendiliğinden iptal bildirimi gitmez (K) |
| İade | Kabulü izle | Sayacı neyin başlattığını gör (Lojistik) · Geri ödeme talimatına git |
| Belirsiz ödeme | Durumu sorgula | İncelemeye al. "Yeniden çek" yoktur (K) |
| Yorum | Yayımla | Yanıtla · Gizle |

**Yetki sınırı (K):** Site yöneticisi sayfaları ve ayarları yönetir; Siparişler, İadeler ve Ödemeler ona çizilmez.
**Telefon:** `Başlangıç | Siparişler | İadeler | Ara`. **AI Asistan:** iade ve yanıt taslağı; para iadesi onaylayamaz (K).

---

<a id="lojistik"></a>

## 6. Lojistik

### 6.1 Ofis

**Soru:** Hangi koli nerede, hangisi takıldı, taşıyıcı doğru mu fatura kesti?

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Bugün** | Etiket bekleyen, yolda olan, istisnaya düşen, bugünkü seferler | Home kartı | Başlangıç | Ö |
| **Gönderiler** | Koliyi ve içindekini bulmak | ERP sevkiyatı › Koliler; Destek talebi; takip numarasıyla komut | Ana liste | K |
| **İstisna masası** | Hareketsiz, adresi hatalı, hasarlı, teslim edilemeyen | İşlerim (bana atananlar) | **Bütün** istisna kuyruğu; başında Bana atanan (İ) | K |
| **Seferler** | Araç, şoför, durak sırası | Şoförün telefonu | Kendi aracıyla dağıtan (T1) | K |
| **İade gönderileri** | Dönen koli nerede, depoya girdi mi | E-Ticaret iadesi; servis iş emri | Yönü ters, süresi önemli | K |
| **Taşıyıcı hesabı** (Fatura farkları · Kapıda tahsilat) | Fark hangi kolide | ERP cari | Ay sonu işi; ödeme ERP'de | K |
| **Taşıyıcı performansı** | Kim zamanında teslim ediyor | Raporlar | Seçim kuralının dayanağı | K |
| **Ayarlar** | Taşıyıcı seçim kuralı, etiket tutar sınırı, istisna süreleri | Komut | A7; taşıyıcı hesabı Bağlantılarım'da | K |

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Etiketsiz gönderi | **Taşıyıcı seç** → karşılaştır → etiket al (sınırı aşarsa bağımsız onay) | Elle takip no gir |
| Yoldaki koli | Takibi gör | Müşteriye bilgi ver · Etiketi iptal et · Sevkiyatı aç |
| İstisna | Çözümü kaydet | Sorumlu ata · Taşıyıcıya sor · Talebi aç |
| Kısmi ret | **ERP'de karara gönder** (yeniden sevk, iade, kalanı kapat) | Tutanak ve fotoğraf. Lojistik stoku değiştirmez (K) |
| Fatura farkı | İtiraz taslağına ekle | Kolileri aç · Gönder |

**Konum dili:** "Son okutma 08.40 · sonrası doğrulanmadı" yazar; "aktarma merkezinde" demez (K).
**Toplu:** Seçim › Etiket al, tek şirket ve tek taşıyıcı bağlantısıyla. **Sağ tık:** Aç · Takip numarasını kopyala · Sevkiyatı aç · Sorumlu ata.
**Ofisin telefonu:** `Bugün | Gönderiler | İstisnalar | Ara`.

### 6.2 Şoför

**Soru:** Sıradaki durak neresi, orada ne bırakacağım?

Alt çubuğu yoktur; tek ekran, tek akış. Ekran **duraklar listesi**dir, sıradaki durak büyüktür.

| Durakta sırayla | Not |
|---|---|
| Yol tarifi · Ara | — |
| Kolileri okut | Eksik koli hemen görünür |
| **Teslim edildi** · Kısmi teslim · Teslim edilemedi | Üç büyük düğme; kısmi ve edilemeyen neden ister, fotoğraf açar |
| İmza | Teslim alanın adıyla |
| Sonraki durak | Sıra elle değiştirilebilir (K) |

**Çevrimdışı çalışır** (P9; Mustafa onayladı, 21 Aralık): önceden yüklenmiş sefer ve duraklar, okutma, teslim, kısmi teslim, ret, fotoğraf, imza ve kurulum adımları. Her durakta durum yazar: Bekliyor · Aktarıldı · Tamamlandı. Şoför yalnız kendi seferini görür; fiyat ve bakiye çizilmez (Y).

---

<a id="pazarlama"></a>

## 7. Pazarlama ve Sadakat

**Soru:** Kime, hangi kanaldan yazayım; mesaj gerçekten satış getirdi mi?

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Başlangıç** | Onay bekleyen, bugün gidecek, sonucu gelen kampanya | Home kartı | Günlük giriş | Ö |
| **İletişim kampanyaları** (Ç5) | Duyuruyu hazırlamak, zamanlamak | Hazır akışlar; kitleden "Kampanya hazırla" | Ana iş | K |
| **Kitleler** | Bir yıldır dönmeyen M2 müşterisi | Kampanyanın ikinci adımı | Tarihli sorgu; yeniden kullanılır | K |
| **Hazır akışlar** | Hoş geldin, geri dönüş, puan süresi, bırakılan sepet | Kampanyalar | Bir kez kurulur; özel akış Rebirth Otomasyon'da | K |
| **Sadakat** (Üyeler · Puan defteri · Kademeler · Program kuralları) | Müşterinin puanı neden bekliyor | POS'ta üye; cari ve kişi kartı | Puanın tek kaydı | K |
| **Kuponlar** | Kod nerede kullanıldı | Satış satırı | Dağıtım burada, indirim ERP'de | K |
| **Sonuçlar** | Mesajın tahmini katkısı | Kampanyanın kendi sonucu | Kontrol grubuyla ölçüm | K |
| **Ayarlar** | Kontrol grubu oranı, sıklık sınırı, sessiz saat, iadede puan politikası | Komut | A7 | K |

**Sade:** Başlangıç · İletişim kampanyaları · Kitleler · Sadakat · Ayarlar.

### 7.1 Kampanya tek yoldan hazırlanır

`Kitle → Kanal → Fiyat kuralı (isteğe bağlı, ERP'den) → Mesaj → Son kontrol → Onay → Gönderim → Sonuç`

| Adımda sürekli görünen | Neden |
|---|---|
| **Ulaşılabilir kişi:** "1.200 kişiden 700" ve kalan 500'ün nedeni | Sayı kanal değişince değişir (K) |
| Kontrol grubu | Gönderilmeyen %5 sürpriz olmamalı (K) |
| Önizleme | Müşterinin telefonunda görüneceği hâl (K) |

**Son kontrolün düğmesi sayıyı söyler:** "665 kişi için onaya gönder". Onay şu değişikliklerde düşer: yeni alıcı (toplam azalmış olsa bile), mesaj, gönderen hesap, kanal, müşteriye sunulan koşul. İzin geri alındığı için **azalan** alıcı onayı düşürmez (K). Düğmenin yanında onayın neden düştüğü yazar. Ajan önerdiği gönderimi onaylayamaz (K).

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Kampanya | Duruma göre: Sürdür · Onaya gönder · Durdur · Sonucu gör | Kopyala · Alıcıları gör (yetkiyle) · Fiyat kuralını aç |
| Üye | Puan defterini aç | Düzeltme ekle (yeni hareket, gerekçeli) · Kişi kartı. "Hareketi sil" yoktur (K) |
| Program | Yayına al (iade politikası seçilmeden kapalı) | Kademeler |

**Telefon:** `Başlangıç | Kampanyalar | Üyeler | Ara`. Hazırlama masaüstündedir; telefonda onay, durdurma ve üye sorgusu vardır. **Grup görünümü** yalnız sonuçları gösterir; kişi listesine inilmez (K).

---

## 8. Ortak kısayollar ve kısa kodlar

Ürüne özgü tuş az tutuldu: `Alt N` ürünün ana "Yeni"si (Orbit'te yoktur, B2B'de Sepet hazırla, Lojistik'te Sefer, Pazarlama'da Kampanya) · listelerde `↑ ↓`, `Enter`, `Space` · `Ctrl Enter` son kontrol. POS kasası bunların dışındadır (bölüm 3.1).

Kısa kodlar: `ymx` Yayın Matrisi · `gsn` Gün sonu · `gnd` Gönderiler · `ist` İstisna masası · `kmp` İletişim kampanyaları. Tur 8'de sınanır.

## 9. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü.

| Kullanıcı | Senaryo | Sonuç |
|---|---|---|
| İlk kez kullanan işletme sahibi | Kendi mağazasını açıp ilk siparişi almak | E-Ticaret hedefleriyle tamamlanır; Orbit ve CMS hiç gerekmez. **Risk:** sözleşme metni ve ödeme hesabı ilk açılışta üst üste gelir; tek eksik listesi şart |
| Deneyimli operasyon çalışanı | Kasada 200 satış | Menüsüz ekran, odak hep barkodda. **Risk:** müdür onayı beklerken kuyruk durmasın diye sepeti bekletme tek dokunuş olmalı |
| Kurumsal yönetici | İki şirketin gönderilerini görüp yalnız birine etiket almak | Liste ortak, etiket tek şirkette |
| Yapay zekâya iş devreden | "72 saattir kıpırdamayan kolileri bul, müşterilere yaz ama gönderme" | İstisnalar + taslaklar; gönderim insanda |

## 10. En sık işlemler (R2)

Hepsi **varsayım**.

| Ürün | İşlemler |
|---|---|
| Orbit | Eksiği tamamlayıp yayımlamak · sipariş durumuna bakmak · tahsisi değiştirmek · farkı incelemek |
| POS kasası | Okut ve öde · beklet · iade · üye bul · indirim iste |
| POS müdürü | Onay vermek · vardiya kapatmak · gün sonu farkını incelemek |
| B2B | Siparişin nerede takıldığını görmek · görünürlüğü değiştirmek · itirazı yönlendirmek |
| E-Ticaret | Siparişi sevke hazırlamak · iadeyi izlemek · belirsiz ödemeyi sorgulamak |
| Lojistik | Etiket almak · koliyi bulmak · istisnayı çözmek · şoförde teslim |
| Pazarlama | Kitle kurmak · kampanya göndermek · puan sorusunu yanıtlamak |

## 11. Değerlendirme sonucu (ChatGPT, 21 Aralık)

| Konu | Sonuç |
|---|---|
| Orbit ve Lojistik tek yüzey | Kabul; gerekçe çalışma alışkanlığı |
| Kasada İşlemler | Beklet, Bekleyenler ve Üye bul ana ekranda; iade ve vardiya İşlemler'de |
| Onay geri sayımı | Yalnız kasiyerde; süre dolunca satış iptal olmaz |
| Bayi gözüyle gör | Salt okunur önizleme. **Onaylandı** (Mustafa) |
| Mağaza sayfaları | Satır kalır; ölçüt mağazanın CMS'e bağlı olması |
| Şoför çevrimdışı | Ortak kural oldu (P9). **Onaylandı** (Mustafa) |
| İletişim kampanyaları | Kabul |
| ERP bağımsızlığı | Ortak kural oldu (**K8**). Claude'un eki: Ortak kayıtlar grubu |
| Mutabakat · belirsiz ödeme · kampanya onayı | Düzeltildi (§1.1, §3.1, §7.1) |

## 12. Katalog sayfalarına sonra işlenecekler

- `orbit.md`: "Kontrol Merkezi" → "Başlangıç" (Ç1); "kanal" → "nokta" (Ç2).
- `pos.md`, `e-ticaret.md` ve görselleri: iç durum adı "Ödeme belirsiz" → "Sonuç belirsiz" (Ç3).
- `e-ticaret.md`: CMS edinilmişse sayfa, tema ve metinlerin tek yerinin CMS olduğu cümlesi (Ç4).
