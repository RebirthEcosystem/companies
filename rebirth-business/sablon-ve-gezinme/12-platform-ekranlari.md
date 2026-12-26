# Platform ekranları gezinmesi · Taslak 3

Taslak 3 (23 Aralık): dış inceleme ve Mustafa'nın onayları işlendi. **M** 23 Aralık'ta onaylanan yeni davranıştır.

26 Aralık 2026 · Tur 7; ChatGPT değerlendirmesi ve Mustafa'nın iki kararı işlendi, sonuçlar bölüm 18'de. Çalışma belgesi; bu klasör dışında hiçbir depoya aktarılmaz. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.7'ye, [ortak ekranlara](06-ortak-ekranlar.md) ve [yönetim ailesine](07-yonetim.md) dayanır; onlarda yazılan burada yinelenmez.

**Kapsam:** [Otomasyon](#otomasyon) · [Entegrasyon Merkezi](#entegrasyon) · [Veri Entegrasyon Stüdyosu](#studyo) · [Çıktı Merkezi](#cikti) · [İletişim Merkezi](#iletisim) · [Satış ve Yayın Noktaları](#noktalar) · [Sistem Sağlığı](#saglik) · [Node Admin](#node) · [Merkez Paneli ve Lisans Merkezi](#merkez) · [Login](#login) · [Rebirth Status](#status). Bir ekranı yapan yalnız bölüm 1–2'yi ve o ekranın bölümünü okur.

**Kaynaklar:** Companies'in bu ekranlara ait sayfaları, `gizli-anahtarlar.md`, `olay-ve-isleme-altyapisi.md`, `denetim.md`, `karar-ve-onay.md`, `lisans-sistemi.md`; Design Lab 1.2; Design Lab'in çalışan çıktı tasarımı (**PR**); Lisans Merkezi'nin canlı arayüzü, `rebirth-license` `c4bf648` (**CL**, kod ve ekran görüntüleri okundu). **K** kaynakta yazılı · **Ö** öneri · **B** belirsiz. Kaynağı yazılmamış satır **Ö**'dür.

---

## 1. Hangi soru, hangi ekran?

Bu ekranların çoğunu iş kullanıcısı hiç açmaz. O, işi kendi uygulamasında yapar; bu ekranlar **kuranın, bakanın ve düzeltenin** yeridir.

| Soru | Nerede | Kim | İş kullanıcısı bunu nerede görür? |
|---|---|---|---|
| Şirketime özel bir akış kurmak | **Otomasyon** | Süreç sahibi | Karar İşlerim'de, sonuç kaydın içinde |
| Bu hesap kimin, kim kullanabilir? | **Bağlantılarım** (07 §5) | Yetkili yönetici, kişi | — |
| Veri geldi mi, neden gelmedi, hangi sistem esas? | **Entegrasyon Merkezi** | BT yöneticisi | Kayıttaki "Bağlantı kesik" uyarısı |
| Bu dosyayı kayıtlara dönüştürmek | **Veri Entegrasyon Stüdyosu** | Geçiş ya da veri sorumlusu | Listedeki **İçe aktar** |
| Belge nasıl görünsün? | **Çıktı Merkezi** | Tasarımcı | Kayıttaki **Çıktı al** |
| İleti ulaştı mı, hangi hesaptan gitsin? | **İletişim Merkezi** | İletişim sorumlusu | Kayıttaki gönderim durumu |
| Nerede satıyor ya da yayın yapıyoruz? | **Satış ve Yayın Noktaları** | Kanal, mağaza ya da site sorumlusu | Kendi uygulamasındaki seçim alanı |
| Kesinti işimi nasıl etkiledi? | **Kesinti raporu** (Sistem Sağlığı) | İş kullanıcısı | Home kartı |
| Düğüm çalışıyor mu, yedek var mı? | **Node Admin** | Düğüm yöneticisi | — |
| Müşterilerimiz, sürümler, haklar | **Merkez Paneli · Lisans Merkezi** | KontrolSoft, Rebirth iş ortağı | — |
| Rebirth'te genel bir sorun var mı? | **Rebirth Status** | Herkes | Oturum gerekmez |

### 1.1 Bir bağlantı, üç yer

En çok karışacak üçlü budur. **Tek bağlantı kimliği, tek sahiplik kaydı, farklı amaca hizmet eden görünümler:** aynı bağlantı iki ekranda görünebilir, ikinci bir bağlantı kaydı ya da ikinci bir yönetim yolu oluşmaz.

| | Bağlantılarım | Entegrasyon Merkezi | Gizli Anahtarlar |
|---|---|---|---|
| Soru | Kimin, kim kullanabilir? | Çalışıyor mu, ne taşıdı? | — |
| Yapılan | Bağla, izin ver, yetkiyi yenile, kaldır | Aktarımı izle, hatayı çöz, esas sistemi seç | Ekranı yok; değeri kimse okuyamaz (K) |
| Bağlantının adı tıklanınca | — | Bağlantılarım'daki **aynı kart** | — |

Entegrasyon Merkezi teknik sorumluya bütün sorunlu bağlantıları **yan yana** gösterir. Bağlantıyı yönetme yetkisi olmayan teknik sorumlu kartın yalnız izinli teknik bilgilerini görür; *Yetkiyi yenile* ve *İzinleri düzenle* ona açılmaz. İş kaydının oluşması ve kesinleşmesi her zaman ilgili uygulamanındır.

### 1.2 Bir kesinti beş kişiye nasıl görünür?

E-belge sağlayıcısı 14.32'de sustu, 14.55'te döndü (K örnek).

| Kişi | Gördüğü | Yapabildiği |
|---|---|---|
| Muhasebe | Home: "37 fatura bekliyor" → Kesinti raporu | Belirsiz iki faturayı incelemek |
| BT yöneticisi | Entegrasyon Merkezi: bağlantı 18 dakikadır yanıt vermiyor | Durumu sorgulamak |
| Düğüm yöneticisi | Node Admin: kuyruk birikiyor, uzunluğu yazar; bunların **fatura olduğu yazmaz** (K) | İzinli bakım adımı |
| Akış sahibi | Otomasyon: 4 çalıştırma bekliyor | Akışı duraklatmak |
| KontrolSoft | Yalnız düğüm izlemeye açıksa "Kısmi aksama" (K) | Müşterinin verdiği izin kadar |

**Teknik kesinti bitince iş bitmiş sayılmaz** (K): rapor, belirsiz iki fatura sonuçlanana kadar açık kalır.

---

## 2. Ortak davranış

### 2.1 Kaynaklardaki çelişkiler

| # | Çelişki | Bu belgede |
|---|---|---|
| Ç16 | Bağlantı yönetimi hem Entegrasyon Merkezi'nin hem Bağlantılarım'ın işi gibi okunuyor | Bölüm 1.1. Kurma ve izin yalnız **Bağlantılarım**'da |
| Ç17 | Katalog **Çıktı Merkezi**, prototip "Şablon ve çıktı tasarımı"; katalog **Çıktı geçmişi**, prototip "Çıktı kayıtları"; ERP belgesi "Yazdır" (03 §6), katalog **Çıktı Al** | Katalogdaki adlar. ERP'deki "Yazdır" düğmesi **Çıktı al** olur; 03 düzeltildi |
| Ç18 | İletişim'in "gönderim", Lojistik'in "gönderi" ve "teslimat" sözcükleri menüde birbirine çok yakın | İletişim'de menü adı **İletiler**. "Teslimat geçmişi" yalnız iletinin içindeki bölümdür |
| Ç19 | Sürüm kanalları katalogda Merkez Paneli'nde, canlı sistemde Lisans Merkezi'nde. Canlı ekranda KontrolSoft kanalı değiştirebiliyor; katalogda müşteri seçiyor | **Karar (Mustafa, 22 Aralık):** kanalı yetkili müşteri yöneticisi seçer (§11.3). Sürüm işi Merkez Paneli'nindir |
| Ç20 | Canlı Lisans Merkezi "İşlerim", "Bayi", "ikinci onay" diyor; sözlük **Lisans işleri**, **Rebirth iş ortağı**, **bağımsız onay** | Sözlük. Yalnız metin değişir, menü sırası korunur |
| Ç21 | Sistem Sağlığı'nın kendi ekranı var mı, yazılı değil | Ayrı uygulama değildir; iki yüzü vardır (bölüm 9) |
| Ç22 | Stüdyo "Tümü menüsünden" açılıyor; Tümü yalnız Tezgâh'ta var | Tezgâh'ı olmayan kullanıcı listedeki **İçe aktar**'dan ve komuttan açar |

### 2.2 Yerleşim ve erişim

| Ekran | Kip | Hub'da | Ana giriş |
|---|---|---|---|
| Otomasyon | Tek yüzey; tasarımcı geniş | **Uygulamalarım**'da (ayrı ürün hakkı, K) | Uygulamadaki **Akış kur** |
| Entegrasyon Merkezi · Çıktı Merkezi · İletişim Merkezi | Tek yüzey, solda gezinme; Tezgâh'ta pencere | **Kurum**'da, üç koşulla (aşağıda) | İlgili kayıttaki uyarı ya da eylem |
| Veri Entegrasyon Stüdyosu | Tam ekran, adımlı | Hayır | Listedeki **İçe aktar** |
| Satış ve Yayın Noktaları | Ortak kayıt ekranı (K6) | Hayır | Kullanan uygulama |
| Kesinti raporu | Tek sayfa | Hayır | Home kartı, bildirim |
| Node Admin | Bağımsız; ortak çubuk yok | Yalnız düğüm yöneticisine, dış bağlantı olarak | Kendi adresi |
| Merkez Paneli · Lisans Merkezi | Bağımsız; müşteri Hub'ında yok (K DS) | Hayır | Kendi adresi |
| Login · Status | Ortak çubuk yok | Hayır | Her uygulama · kendi adresi |

**Hub'da görünürlük işletmenin büyüklüğüne bağlı değildir (T0).** Bir merkez üç koşul birlikte sağlanınca çizilir: yetenek kullanılabilir · kullanıcı o iş için yetkili · ekran bağlantı profiline uygun. Beş kişilik işletmenin yetkili sahibi üçünü de görür; bin kişilik şirketin satış temsilcisi hiçbirini görmeyebilir. Merkeze hiç girmeden de iş yürür: bağlantı Bağlantılarım'dan, belge görünümü **Çıktı al › Bu şablonu düzenle**'den yönetilir.

### 2.3 Üç merkezin ortak kuralları

- **Yönetmek okumak değildir** (K). Bu ekranlar numara, durum, zaman ve hata gösterir. Fatura tutarı, ileti metni ya da müşteri adı ancak o kaydın yetkisiyle görünür.
- **Yeniden dene her satırda yoktur.** Düğme işlemin tekrar politikasından gelir (K). Ödeme ve e-belgede sonuç belirsizse yerine **Durumu sorgula** ve **İncelemeye al** çizilir.
- **Beş durum her yerde aynı sözcüktür:** Sırada · Kabul edildi · Tamamlandı (iletide **Teslim edildi**) · Başarısız · **Belirsiz** (K). Belirsiz, başarısız gibi kırmızı yazılmaz.
- **Geçmişin üst adı İşlem Zinciri'dir** (K). Çalıştırma, çıktı ve teslimat geçmişi onun ürün içindeki görünümleridir; hepsinde **İşlem Zinciri'nde gör** vardır. Bu ekranlara ayrı "Denetim" satırı konmaz.
- **Ticari iş akışının onayı burada verilmez.** Karar İşlerim'de ve kaynak kayıttaki ortak karar kartındadır; üç merkez ve Otomasyon yalnız "Onay bekliyor" yazar. Onaycının adı ancak onu görmeye yetkili kişiye çizilir.
- **Kendi güvenlik alanında kalan onaylar:** Node Admin'in geri yükleme ve destek erişimi onayları Node Admin'de, Lisans Merkezi'nin hak değişikliği onayları Lisans Merkezi'ndedir; İşlerim'e taşınmaz.

---

<a id="otomasyon"></a>

## 3. Rebirth Otomasyon

**Soru:** Bu iş ne zaman, hangi koşulda, kimin adına yapılsın? (K)

### 3.1 Profiller

| | Sade | Standart | Yoğun |
|---|---|---|---|
| Kim | Tek kural isteyen işletme sahibi | Süreç sahibi | Çok şirketli kurum, BT |
| Kurma yolu | Hazır akıştan başlar; **Ne zaman · Koşul · Ne yapılsın** formu | Form ya da görsel tasarımcı | Görsel tasarımcı, ajan ve onay adımları |
| İlk kullanım | *Hatırlatma kur · Stok azalınca haber ver · Formdan talep aç* (T2a) | — | — |

Form ile tasarımcı **aynı akışın iki görünümüdür**; formla kurulan tasarımcıda açılır. Dallanan akış forma sığmazsa form salt okunur olur ve nedenini yazar.

### 3.2 Sol gezinme

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Genel bakış** | Duran akış, sorumlusuz akış, bugün çalışanlar, başarı oranı ve tüketim (M) | Ürün logosu; bildirim | Başlangıç (P5): önce bozulan görünür | Ö |
| **Akışlar** | Kurmak, düzenlemek, duraklatmak | Uygulamadaki "Akış kur"; komut | Asıl kayıt. Etkin, taslak, duraklatılmış ve arşiv görünümdür (G4); **etiketle** gruplanır (M) | K |
| **Çalıştırmalar** | "Dün neden çalışmadı?" | Kaydın geçmişi; akışın kendisi | Bütün akışların tek geçmişi. Görünüm: **Duranlar**; toplu sürdürme yalnız güvenle denenebilen satırlarda | K |
| **Hazır akışlar** | Boş sayfadan başlamamak | Akışlar › Yeni; Store | Şablonlar; seçilince taslak açılır | Ö |
| **Ayarlar** | Çalışma saatleri, uyarı alıcıları | Komut | A7 | Ö |

**Bilinçli olarak yok:** Onaylar (İşlerim) · Hizmet kimlikleri (Yönetim Merkezi › Yapay zekâ ve Ajanlar) · Bağlantılar (Bağlantılarım) · teknik kuyruk (Node Admin).

### 3.3 Akış tasarımcısı

| Yer | İçerik |
|---|---|
| Üst şerit | Akışın adı · **şirket** · **kimin adına** · taslak ya da yayındaki sürüm · **Sına** · **Yayına al** |
| Sol | Adım kataloğu: Başlatan · Uygulama işlemleri · Koşul · **Her kayıt için** (K) · **Bekle** · **Olmazsa** (M) · Ajan · İnsan onayı · Bildirim. Arama üstte; kullanamadığım uygulamanın adımı çizilmez |
| Orta | Akış; soldan sağa, birleşen yollar (K) |
| Sağ | Seçili adımın ayarı; ikinci sekme AI Asistan (P8) |
| Alt | Sınama sonucu; hangi adım, neden |

- **Kimin adına** seçilmeden yayımlanmaz: **Benim adıma** ya da **Şirket adına · Tahsilat hizmeti** (K). Kişisel bağlantı kullanılırsa kişi ayrılınca hangi adımın duracağı aynı yerde yazar (K).
- **Standart kural varsa söyler:** "İskonto sınırı ERP Ayarları'nda tanımlı. Burada yalnız ek adım kurabilirsin."
- **Sına** gerçek kayıt oluşturmaz, ileti göndermez.
- **Yayındaki akış düzenlenince taslak sürüm açılır.** Başlamış çalıştırma başladığı sürümle biter.
- **Onay adımının** süresi ve vekili ayarındadır; süre dolması **onay sayılmaz** (K).
- **Bekle** bitince koşullar yeniden kontrol edilir. **Olmazsa** yalnız kesin başarısızlıkta çalışır; yanıt gelmemesi başarısızlık değildir, **Belirsiz** ayrı yazar ve ödeme ile e-belgede yeniden denenmez.
- Adımın **tekrar politikası** ayarında okunur; onu işlemin sahibi uygulama belirler, akışı kuran gevşetemez (K).
- Dış gönderim adımında üç soru kutusu durur: ne, kime, ne zaman. Ajan alıcı seçiyor ya da metin yazıyorsa insan onayı adımı **hazır gelir**; yetkili yönetici kaldırabilir ya da koşula bağlayabilir, kaldırmadan önce sonucu görür (M, 26 Aralık; İ4).

### 3.4 Kayıt eylemleri

| Kayıt | Birincil | İkincil | Daha fazla |
|---|---|---|---|
| Akış | Düzenle | **Duraklat** ya da Sürdür · Çalıştırmaları gör · **Şimdi çalıştır** (M; önizleme gösterir) | Kopyala · Başka şirkette kullan · Sorumluyu değiştir · **Sürümler** (01 P20) · Arşivle |
| Çalıştırma | Duran adımı aç | Politika izin veriyorsa **Bu adımdan sürdür** | Durdur · Kaynak kaydı aç · İşlem Zinciri'nde gör |

- **Duraklat** yeni başlamayı durdurur; süren çalıştırmalar için ayrıca sorar: *Bitsinler · Onlar da dursun*.
- **Başka şirkette kullan** tasarımı kopyalar, yetkiyi kopyalamaz. Sonuç hedef şirkette **taslaktır**; şunlar boş gelir ve yeniden seçilir: hizmet kimliği · bağlantılar · ajan izinleri · sorumlu ve onaycılar · şirkete özgü kayıtlar · gönderici hesapları. Eksikler tek listede durur, bitmeden yayımlanmaz.
- **Sürümün sabit olması yetkinin sabit olması değildir.** Başlamış çalıştırma eski sürümle biter; izin ve iş koşulu her kritik adımda yeniden kontrol edilir.
- Kayıttaki Daha fazla › **Akış çalıştır** (M) aynı akışı o kayıtla başlatır; onay ve kimlik kuralları değişmez, ikinci kez başlatılmaz.
- Çalıştırma satırı durduğu nedeni yazar: "Onay bekliyor", "Yetki kalkmış", "Koşul değişti: ödeme geldi" (K).
- **Sağ tık:** Aç · Çalıştırmaları gör · Kopyala. Duraklat ve Arşivle sağ tıkta yoktur.
- **Telefon:** `Genel bakış | Akışlar | Çalıştırmalar | Ara`. Durumu görmek ve duraklatmak vardır; tasarım masaüstündedir. `+` yoktur.

---

<a id="entegrasyon"></a>

## 4. Entegrasyon Merkezi

**Soru:** Bağlı sistemle veri alışverişi çalışıyor mu; çalışmıyorsa nerede durdu?

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Genel bakış** | Hangi bağlantı aksıyor, kaç iş bekliyor | Bildirim; kayıttaki "Bağlantı kesik" | Başlangıç; sorunlu üstte. Satır açılınca bağlantının **işletim sayfası** (M): Durum · Aktarımlar · Eşlemeler · sıradaki eşitleme | K içerik |
| **Aktarımlar** | Gelen ve giden her alışverişin sonucu | Kaydın geçmişi; Bağlantılarım'daki kart | Hatayı kayıt bazında çözmek. Görünüm: **Kapatılanlar** (M) | K |
| **Kaynak sistemler** | Harici ERP varsa hangi belge türünün esası nerede | Kayıttaki "Esas kaynak: … ERP" satırı | Yalnız harici sistem bağlıysa çizilir (T1) | K |
| **Eşlemeler** | Karşı sistemin kodu bizde neye karşılık | Hatalı aktarımdaki "Eşlemeyi düzelt" | Sık onarım | Ö |
| **Ayarlar** | Uyarı, eşitleme aralığı | Komut | A7 | Ö |

- **Bağlantı ekle** düğmesi Bağlantılarım'ı açar ve geri döner; burada ikinci kurma yolu yoktur (Ç16).
- **Kaynak sistemler** bir tablodur: satırda belge türü, sütunda Rebirth ya da harici ERP. Değişiklik **etkiyi gösterir**, ileri tarihli başlar ve bağımsız onaya gidebilir; geçmiş kayıtları değiştirmez.
- Şirketi doğrulanamayan ileti burada çözülmez; Destek Masası'nda ön kabulde bekler (K).

| Kayıt | Birincil | İkincil |
|---|---|---|
| Aktarım | Nedeni gör | Yeniden dene (yalnız güvenliyse) · Durumu sorgula · Eşlemeyi düzelt · Kaynak kaydı aç |
| Aktarım (ek, M) | — | **Kapat** (nedenli; "Çözüldü" ile "Çözülmeden kapatıldı" ayrı) · **İçeriği gör** (ayrı yetki; sırlar örtülü, okuma Denetim'e yazılır, düğüm operatörüne açılmaz) |
| Bağlantı (M) | **Şimdi eşitle** | **Duraklat · Sürdür** (izin kalır, akış bekler) · **Baştan eşitle** (önce etkisi; kesinleşmiş kaydı yinelemez) · Denetim'de gör |

**Toplu yeniden dene (M)** yalnız güvenle denenebilen satırları alır; ödeme, e-belge ve sonucu belirsizler seçime girmez.
**Kısıtlı ağda** yalnız lisans, güncelleme, yayın ve müşterinin açtığı e-belge trafiği vardır; kapanan bağlantı nedeniyle yazar (K). **Gelen webhook** bir bağlantıdır, Bağlantılarım'da kurulur; akışı tetiklemesi Otomasyon'dadır (M).
**Sonraya bırakılanlar:** eğilim ve hacim · uyarı kuralları · ortam ayrımı.
**Sağ tık:** Aç · Bağlantıyı aç · Numarayı kopyala. **Telefon:** yalnız Genel bakış ve aktarım ayrıntısı. **Kapalı ağda** çizilmez; yerel dosya işi Stüdyo'dadır (K).

---

<a id="studyo"></a>

## 5. Veri Entegrasyon Stüdyosu

**Soru:** Bu dosyadaki bilgi hangi kayda, hangi alana gidecek? (K)

Sol gezinmesi yoktur; **iş adım adım ilerler**. Açıldığı yere göre başlar:

| Açılış | Başlangıç |
|---|---|
| Listeden **İçe aktar** (Ürünler, Cari, CMS sayfaları…) | Hedef hazır; doğrudan 1. adım |
| AI Mail ya da kayıttaki ek → **İçe aktar** | Dosya hazır; hedef sorulur |
| Komut `ice` · Tümü › Ortak araçlar | Giriş sayfası: Yarım kalanlar · Şablonlar · Geçmiş · **Geçiş Asistanı** |

| Adım | Ekranda | Geçiş koşulu |
|---|---|---|
| 1 · Dosya | Yükle ya da seç; tanınan şablon önerilir. **Örnek dosya indir** (M) · **Dosya ayarları** (K): sayfa, başlık satırı, kodlama, ayırıcı, tarih ve sayı biçimi, birim; kendiliğinden tanınır, düzeltilir. Şablonun beklediği sütun değişmişse fark gösterilir (K) | — |
| 2 · Eşle | Solda kaynak sütun ve örnek değer, ortada öneri ve güven, sağda hedef alan. **Başta üç seçim** (M): ekle, güncelle ya da ikisi · hangi alana göre eşleşsin (şirket ve kayıt türünde tekil olmalı) · boş hücre ne yapsın (varsayılan: **mevcut bilgiyi silmez**). Sütun altında **değer eşleme** ("TL → TRY") ve sabit değer (M) | Zorunlu alanlar eşli |
| 3 · Prova | **Hiçbir kayıt yazılmaz.** Satır başına ne olacağı: Yeni · **Değişecek** · Aynı · Eksik · Olası mükerrer · **Seçim gerekli** (birden çok aday; yeni kart açmak ayrı yetkidir, K). Duruma göre süzülür; eksik bilgi **burada tamamlanır**, kaynak dosya değişmez (K). Boş hücre bilgi silecekse kırmızı yazar. Değişecek satırda alan alan **eski ve yeni değer**. Her satır seçilir ya da dışarıda bırakılır | Karar bekleyen satır kalmadı ya da dışarıda bırakıldı |
| 4 · Kesinleştir | Son kontrol: şirket, seçili satır sayısı, kaçı yeni kaçı değişecek; "Kesinleşince buradan topluca geri alınamaz". Düğme: "182 ürünü Mobilya A.Ş.'ye aktar" · **Vazgeç** | Aşağıdaki yeniden doğrulama |
| Sonuç | Oluşan, değişen, atlanan, aktarılamayan; **Kalanları sürdür** (yarım kaldıysa) · **Aktarılamayanları indir** (nedeniyle; düzeltilince aynı aktarıma döner, yazılmış satır yinelenmez; M) · Şablon olarak kaydet · açıldığı listeye dön | — |

- **Kesinleştirmeden hemen önce yeniden doğrulanır:** kaynak dosyanın sürümü · onaylanan eşleme · seçilen satırlar · hedef şirket · oluşturma ya da güncelleme yetkisi · mükerrerlik ve bağlı kayıtlar · varsa zorunlu bağımsız onay. Biri değiştiyse aktarım başlamaz, **Provayı yenile** çıkar.
- **Eşlemeyi onaylamak kayıt oluşturmayı onaylamak değildir;** 2. adımın düğmesi yalnız "Provaya geç" der.
- Adım şeridi geri gitmeye izin verir; girilen karar kaybolmaz. Pencere kapanırsa iş **Yarım kalanlar**'da bekler.
- **Yalnız prova yetkisi olan** 4. adımda **Raporu paylaş** görür (K). Güven puanı yüksek diye alan kendiliğinden onaylanmaz (K).
- **Geçiş Asistanı** aynı adımları birden çok dosya için sıralar: önce ürün ve cari, sonra fatura, sonra tahsilat; kesme tarihi ve açılış bakiyesi ayrı adımdır (K).
- **Durdur (M):** yazılmış satırlar kalır, kalan sonra sürdürülür; geri alma değildir ve bunu söyler.
- **Şablonlar (M):** düzenle · kopyala · ekiple paylaş (dosyayı ya da örnek kaydı paylaşmaz) · sil. Geçmişte **Aynı eşlemeyle yeni aktarım**.
- Aktarım arka planda sürer; ilerleme iş rafında ve bildirimde görünür.
- **Toplu geri alma yoktur (karar: Mustafa, 22 Aralık).** Amaç hatalı aktarımı geri almak değil, **gerçekleşmeden önlemektir**; ağırlık provadadır. Kesinleşene kadar her adımda **Vazgeç** vardır; vazgeçilince **ticari kayıt oluşmaz ve değişmez**. Güvenlik olayı ve gerekli teknik işlem geçmişi silinmek zorunda değildir.
- **Yarım kalan aktarım güvenle sürer:** hangi satırın kesinleştiği, hangisinin uygulanmadığı bilinir; aynı aktarım yeniden başlatılsa da yazılmış satır ikinci kez oluşmaz. Sonucu belirsiz satır önce sorgulanır. Sürdürürken **kalan satırlar için güncel yetki ve iş koşulları yeniden doğrulanır**; ilk kesinleştirme süresiz geçerli değildir.
- **Aktarım geçmişi** her aktarımda kaynak dosyayı, kullanılan eşlemeyi, kimin kesinleştirdiğini ve **etkilenen kayıtları** birlikte tutar. Kaydın kendi geçmişinde de "Şu aktarımla oluştu" yazar ve oraya götürür.
- **Düzeltme, iptal ve silme ilgili uygulamada** ve onun iş kurallarıyla yapılır. Geçmişteki **Etkilenen kayıtları aç**, o uygulamanın listesini bu kayıtlarla süzülmüş açar; burada silme düğmesi yoktur. Kesinleşmemiş teknik işlemin işlem bütünlüğü içinde geri çevrilmesi bundan ayrıdır ve kullanıcıya eylem olarak sunulmaz.

**Telefon:** dosya seçme ve sonucu görme; eşleme masaüstündedir. **Sağ tık yoktur.**

---

<a id="cikti"></a>

## 6. Çıktı Merkezi

**Soru:** Belge nasıl görünsün, nereye basılsın?

### 6.1 Operatör: Çıktı al

Her üründe, kaydın eylem çubuğunda aynı düğme ve aynı pencere. **Çıktı Merkezi'ni açmaz** (K).

| Yer | İçerik |
|---|---|
| Sol | Belge türü ve şablon (varsayılan seçili) · **belge dili**; **Bu kayıt için diğer belgeler** (PR) |
| Orta | Önizleme |
| Sağ | Sorulan bilgiler ("Kurulum tamamlandı"), yazıcı, kâğıt, kopya; her seçimin **nereden geldiği** (K; dil dahil). Yazıcı ile kâğıt ya da etiket ölçüsü uymuyorsa baskıdan önce uyarır (K) |
| Alt | **Yazdır** · PDF indir · Gönder (İletişim Merkezi) · yetkiliyse **Bu şablonu düzenle** |

`Alt P` pencereyi açar; `Enter` yazdırır. Listeden çok kayıt seçilince hazır ve eksik olanlar baskıdan önce ayrılır (K); uzun baskının ilerlemesi iş rafındadır, yarım kalan güvenle sürer.

**Özgün belge ile yeni nüsha ayrıdır:**

| Eylem | Ne olur |
|---|---|
| **Özgün belgeyi aç** | Saklanan dosya ortak dosya hizmetinden **aynen** gelir. Kesinleşmiş belgede varsayılan budur |
| Özgün dosya yoksa | **"Özgün belge bulunamadı"** yazar; kendiliğinden üretim yapılmaz |
| **Yeniden üretilmiş nüsha oluştur** | Ayrı eylemdir; yetki ister ve o günkü şablon, veri ve gerekli kaynaklar duruyorsa açılır (şablonun durması verinin ve imzanın durduğunu göstermez). Nüsha hiçbir yerde özgün, imzalı ya da ilk gün teslim edilen belge diye sunulmaz |
| **Güncel şablonla üret** | Yeni nüshadır ve üstünde yazar. Özgünün üzerine yazılmaz, ilk tarihi ve imzayı taklit etmez, e-belgeyi yeniden düzenlemez ya da göndermez |

### 6.2 Tasarımcı: sol gezinme

| Grup | Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|---|
| Tasarım | **Şablonlar** | Belgenin görünümünü değiştirmek | Çıktı al › Bu şablonu düzenle | Başlangıç; onay bekleyen sayısı yazar. Şablonun **dil sürümleri** vardır (K). Görünüm: **Ortak parçalar** (M): başlık, alt bilgi, koşul metni; değişince etkisi gösterilir, kesinleşmiş belge değişmez | K, PR |
| Tasarım | **Belge türleri** | Yeni bir form tanımlamak | Şablonlar › Yeni | Hangi veri, hangi soru, nerede görünür | K, PR |
| Tasarım | **Atamalar** | Hangi müşteriye, şubeye, **dile** hangi şablon | Müşteri kartı | "Neden bu şablon geldi?" | K, PR |
| Tasarım | **Marka profilleri** | Logo, renk, adres | Yönetim › Organizasyon | Bir kez değişir, hepsine yansır | K, PR |
| Çıktı | **Yazıcı ve profiller** | Şube, yazıcı, kâğıt, kopya | Çıktı al'daki "nereden geldi" | Donanım değişince. Yazıcının **durumu** yazar (M) | K, PR |
| Çıktı | **Çıktı geçmişi** | Eski belgeyi aynen bulmak, hatalı baskıyı görmek | Kaydın kendisi | Hatalı sayısı yazar. Görünüm: **Bekleyen** (M): iptal et · başka yazıcıya gönder (sonuç belirsizse iki kopya çıkabileceği yazar) | K, PR |
| — | **Ayarlar** | Bağımsız onay koşulu, saklama | Komut | Prototipteki "Politika"nın yeri (A7) | PR |

**Sade (M):** Şablonlar · Yazıcı ve profiller · Çıktı geçmişi · Ayarlar. Ötekiler standart profilde gelir.
**Sonraya bırakılanlar:** kayıtsız genel etiket (yalnız raf ve koli; elle ürün, fiyat, stok ya da barkod yazılamaz) · yazıcının teknik ayarları.

Prototipteki "Denetim" satırı kalkar; İşlem Zinciri'ne bağlantıdır (2.3).

### 6.3 Tasarım ekranı

Solda bileşenler ve belge ağacı, ortada sayfa, sağda seçili öğe (K, PR). Üstte **Düzen · Sına · Yayımla**; e-Belge'de ayrıca kilitli alanlar işaretlidir ve silinemez (K).

| Kayıt | Birincil | İkincil | Daha fazla |
|---|---|---|---|
| Şablon | Düzenle (yayındaysa yeni taslak) | Sına (**örnek kayıt seç**: uzun ad, boş liste; kaydı görme yetkisi gerekir, K) → **Onaya gönder** ya da Yayımla | Kopyala · Atamalarını gör · Sürümler · Arşivle |
| Çıktı | Özgün belgeyi aç | Yeniden yazdır (kopya olarak işaretlenir) | Kaynak kaydı aç · İşlem Zinciri'nde gör |

- Ortak şablon değişince **kaç belge türünü ve müşteriyi etkilediği** yayımdan önce görünür (K5).
- **Şablon yetkisi veri yetkisi değildir.** Alan listesinde yalnız kişinin görebildiği alanlar çizilir; maaş ya da maliyet gibi korunan alan belgeye bu yolla eklenemez.
- **Yeni şablon** dört yolla başlar: Boş · Hazırdan · Çoğalt · İçe aktar (PR; XSLT içe aktarma K).
- **Sağ tık:** listede Aç · Çoğalt · Atamalarını gör; tuvalde öğe eylemleri (kopyala, hizala, öne getir).
- **Telefon:** Çıktı al vardır (PDF, gönder, ağ yazıcısı). Tasarım yoktur.

---

<a id="iletisim"></a>

## 7. İletişim Merkezi

**Soru:** İleti ulaştı mı; ulaşmadıysa nerede müdahale gerekiyor? (K)

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Genel bakış** | Başarısız ve belirsizler, kalan paket, kesik sağlayıcı; **hiçbir kanaldan ulaşılamayan kritik uyarı** ayrı durur (K) | Bildirim | Başlangıç | K içerik |
| **İletiler** (Ç18) | "Fatura ulaştı mı?": belge numarasıyla bulmak | Kayıttaki gönderim durumu; komut | Bütün uygulamaların tek listesi. Kanal (e-posta, SMS, mobil, kayıtlı e-posta) süzgeçtir. Durumlar 2.3'teki beştir; "Kabul edildi" teslim değildir (K). Görünüm: **Ulaşılamayan adresler** (M) | K |
| **Şablonlar** | Metni ve **ticari / bilgilendirme** niteliğini belirlemek | Otomasyon ve kampanya adımındaki seçim | İleti metni; belge görünümü Çıktı Merkezi'nde. Şablonun **dili** yazar (K), dil sürümleri burada tutulur (M) | K |
| **Gönderen kimlikleri** | Hangi şirket hangi adresten gönderir | Kayıttaki "Gönderen" | Yanlış şirketten gönderimi önler. Durumu yazar (M): **Doğrulandı · Bekliyor · Bozuldu** ve yapılacak adım; doğrulanmamış kimlikle gönderim başlamaz | K |
| **Paket ve kota** | Kaç SMS kaldı; hangi uygulama ne kadar kullandı; kendi sağlayıcımın durumu (K) | Genel bakış; Store | Satın alma Store'da | K |
| **Raporlar** | Teslim raporu: kanal, şablon, gönderen, neden | Hub | 15 §2 | M |
| **Ayarlar** | Yedek sağlayıcı, tekrar sınırı | Komut | A7. Yedek **kanal** Bildirim Merkezi'nin kararıdır (K) | K |

- **"Yeni ileti" düğmesi yoktur.** İleti kayıttan, akıştan ya da kampanyadan doğar; serbest yazışma AI Mail'dedir.
- **İzin ve ret burada düzenlenmez;** Kişi ve Kuruluş'tan okunur, gerekçesi yazar (K).
- İleti metni ve eki yalnız kaynak kaydı görebilene açılır; ötekine numara, kanal ve durum.

| Kayıt | Birincil | İkincil |
|---|---|---|
| İleti, başarısız | Nedeni gör → **Düzelt ve gönder** | Başka sağlayıcıyla gönder (izinliyse) · Kaynak kaydı aç |
| İleti, belirsiz | **Durumu sorgula** | Politika izin veriyorsa bir kez daha gönder: "Alıcı iki kopya görebilir" (K) |
| İleti, teslim edildi | Teslimat geçmişini gör | "Teslim edildi, okundu demek değildir" (K) |
| Şablon | Düzenle → Önizle → Yayımla | Kullanan akış ve uygulamalar · Kopyala |
| Şablon ya da gönderen kimliği (M) | — | **Kendime gönder** (örnek veri; deneme olduğu yazar, paketten düşer) · **Duraklat** (nedenli; bekleyen sırada kalır) |
| Ulaşılamayan adres (M) | Adresi düzelt | Bağlı kişiyi aç · Yeniden aç (yetkiyle). İzin ve retten ayrıdır; şikâyet eden kendiliğinden açılmaz |

**Durdurulan gönderenden kritik uyarı da gitmez;** Bildirim Merkezi izinli yedek kanalı seçer (K). **Toplu yeniden gönder (M)** yalnız kesin başarısızları alır.

Yeniden gönderimde önce **güncel yetki ve gönderim politikası** kontrol edilir: yetki yoksa gönderim engellenir ve nedeni yazar, onaya gitmez. Yetki varsa ve alıcı, metin, ek, gönderici hesap ya da dayanak değiştiyse eski onay düşer, yeniden onay istenir (K; kapsam ChatGPT). **Sağ tık:** Aç · Kaynak kaydı aç · Numarayı kopyala. **Telefon:** `Genel bakış | İletiler | Ara`.

---

<a id="noktalar"></a>

## 8. Satış ve Yayın Noktaları

**Soru:** Bu şirket nerede satıyor, nerede yayımlıyor?

Kendi uygulaması yoktur (K6). Aynı liste ve kart şuralardan açılır: POS ilk kurulum ve kasa ekleme · ERP Yayına Hazırlık · Orbit Yayın Matrisi · CMS site ayarı · E-Ticaret · C2C (pazarın kendisi) · B2B portal · LMS akademi · komut `nok`. Açan uygulama yalnız **başlangıç süzgecini** seçer (POS'ta "Mağaza"); çalışma şirketinin yetkili olduğum bütün noktaları aynı listededir.

| Yer | İçerik |
|---|---|
| Liste | **Kod** (N-01, kendiliğinden önerilir; K) · ad · tür (mağaza, site, portal, pazaryeri mağazası, akademi, pazaryeri) · şirket · açık · kapalı (nedeni) · **hazırlanıyor** (M; kartta eksikler, her biri kendi ekranını açar) |
| **Yeni nokta** | Tür → şirket → ad → türün istediği tek ek bilgi. Kapasite doluysa nedeni yazar: önce kurumdaki boş hak, o da yoksa Store (07 §0.1). Aynı mağazaya ikinci kasa eklerken **yeni nokta önerilmez** (K) |
| Kart · Genel | Şirket (sonradan değişmez), adres ya da alan adı, sorumlu · mağazada **depo** (K; satışın yeri ile çıktığı depo ayrıdır) · **şube** (M; birden çok şube varsa seçilir, tek şubede bağ yine görünür) · fiziksel noktada **saat dilimi** (M; belge tarihi şirketin kuralında kalır) · mağazada **çalışma saatleri, konum, "mağazadan teslim verir"** (M) |
| Kart · Bağlantı | Pazaryerinde sağlayıcı bağlantısı; Bağlantılarım'daki aynı kart · **dağıtım yöntemi**: bağlantı ya da XML beslemesi (M) |
| Kart · Kullananlar | Kasalar, site, portal, atanan ürün sayısı; her biri kendi ekranına götürür; satış özeti Raporlar ve Analiz'e bağlanır |
| Kart · Profil | Bağlı, kısıtlı ve kapalı ağda ne açık (K tablo) |

**Kapat** önce etkiyi gösterir: açık vardiya, bekleyen sipariş, yayındaki ürün; her satır kendi ekranını açar. **Yeniden aç (M):** kapasite, bağlantı ve yayın yeniden kontrol edilir, eski ürünler kendiliğinden yayımlanmaz. Nokta silinmez; geçmiş satışlar ona bağlıdır. **Noktayı tanımlamak ürünü yayımlamaz** (K) ve bu, yeni nokta ekranında yazar. **Telefon:** listeyi ve kartı görmek.

---

<a id="saglik"></a>

## 9. Sistem Sağlığı

Kendi menüsü ve Hub kutucuğu yoktur; bilgisi **iki ayrı yüzde** görünür (Ç21). Birini görmek ötekini açmaz (K).

| | İş yüzü: **Kesinti raporu** | Teknik yüz: **Node Admin › Durum** |
|---|---|---|
| Kim | O kayıtları görmeye yetkili çalışan | Düğüm yöneticisi |
| Giriş | Home kartı · bildirim · etkilenen kayıttaki şerit | Node Admin |
| İçerik | Ne etkilendi: doğrulanan · sırada · **belirsiz** (K) | Hizmet, kuyruk, disk, sertifika, yedek yaşı (K) |
| Eylem | Belirsiz kaydı aç; hepsi sonuçlanınca rapor kapanır | İzinli bakım adımı |

- Rapor tek sayfadır: üstte ne oldu ve ne zaman, altta kendi kayıtlarım. Başkasının göremediğim kayıtları için **"başka kayıtlar da var" denmez** (Y).
- İki yetkisi de olan kişi raporda **Teknik durumu aç** bağlantısını görür; Node Admin ayrı oturum ister.
- Genel bir kesintiyse raporda ve hata ekranlarında **Rebirth Status** bağlantısı durur.
- **Tek olay, dört kapsam:** Kesinti raporu iş kayıtlarını, Node Admin yerel teknik durumu, Merkez Paneli izinli düğüm sağlığını, Rebirth Status merkezi hizmetleri gösterir.
- Rapor, **kişinin görmeye yetkili olduğu** kayıtların tamamı sonuçlanınca onun için kapanır.
- Bildirim altyapısı da durduysa düğümün **bağımsız uyarı kanalı** çalışır (K); ayarı Node Admin'dedir.
- Rapor kapandıktan sonra Home'dan çekilir; bildirimden yeniden açılır.

---

<a id="node"></a>

## 10. Sistem Yönetim Paneli (Node Admin)

**Soru:** İş uygulamaları açılmasa da bu düğüm sağlam mı? (K)

Ayrı adres, ayrı oturum, çok adımlı doğrulama (K). **Ortak üst çubuk, Hub, `Ctrl K` ekosistem araması ve AI Asistan yoktur.** Node Admin; ortak Hub, Login, AI Asistan, iş uygulamaları ve bildirim altyapısı çalışmadığında da yerel sistem yönetimini ve kurtarmayı sürdürür. Ortak **görsel dili** kullanır; görsel tutarlılık çalışma zamanı bağımlılığı demek değildir. Üst çubukta düğümün adı, bağlantı profili, saat ve oturum bulunur. Kendi içinde `Ctrl K` yalnız bu panelin sayfalarını bulur.

| Grup | Öğe | İhtiyaç | Neden burada | Kaynak |
|---|---|---|---|---|
| — | **Durum** | Ne çalışmıyor; ilk ne yapmalıyım. Hizmet listesi ve izin sınırında yeniden başlatma, otomatik müdahalenin geçmişi (K) · **bu düğümü kim işletiyor** (K) · disk, bellek, işlemci geçmişi ve "yaklaşık dolma tarihi" (**Tahmin**, M) · **Süren işlemler** (M) | Başlangıç | K |
| İşletim | **Kuyruk ve işler** | Biriken, takılan iş; hata kuyruğu | Kaydın içeriği görünmez | K |
| İşletim | **Yedekler** | Alındı mı, **geri yüklenebiliyor mu** | İki ayrı tarih: son yedek · son başarılı prova. Yedek listesi, saklama süresi, ikinci hedef (M); son doğrulanmış yedek kural gereği silinmez | K |
| İşletim | **Güncelleme** | Yeni sürüm, bakım saati, **kanal seçimi** (varsayılan kararlı), KontrolSoft'un kanal önerisi, geçmiş, **Planlı bakımı başlat** (K; kullanıcıya önceden haber ve bitiş saati), sürümün destek bitişi (M) | Kanalı ve zamanı müşteri belirler | K, karar |
| İşletim | **Kurulu uygulamalar** | Kurmak, kaldırmak | Etkinleştirmek Yönetim Merkezi'nde (07 §3.5) | K |
| İşletim | **Uyarılar** (Açık · Geçmiş · Eşikler) | Neyi, hangi sınırda haber verir | Hazır eşikle gelir; sertifika ve yedek uyarısı kapatılamaz | M |
| İşletim | **Lisans** | Belge geçerli mi, son doğrulama | Hakkın kendisi Lisans Merkezi'nde | K |
| Erişim | **Sistem rolleri** | Sahip, operatör, denetçi | Şirket rollerinden ayrıdır | K |
| Erişim | **İşletim izinleri** | İş ortağı ya da KontrolSoft neyi, ne zaman yapabilir | İzni müşteri verir ve çeker | K |
| Erişim | **Destek erişimi** | Süreli canlı destek, destek paketi | İkisi ayrı onaydır | K |
| Erişim | **Kurtarma** | Yönetici kilitlendi | Yalnız acil işlemler | K |
| Kayıt | **Paylaşılan bilgiler** | KontrolSoft'a ne gitti | Son gönderilen özetin **kendisi** açılır | K |
| Kayıt | **Sistem denetimi** · **Ajan günlüğü** · **Teknik günlükler** (M; kişisel bilgi ve sırlar maskeli) | Kim ne yaptı; düğüm ne uyguladı | İkisi ayrı soruyu yanıtlar | K |
| — | **Ayarlar** | Bağlantı profili (seçerken kapalı kalacak özellikler listelenir), saat, yedek hedefi, uyarı kanalı, **dış izleme ve sağlık paylaşımı** (K; ikisi ayrıdır, kapalı gelir), **sertifika** (yükle, yenile; "doğrulamadan devam et" yolu yoktur, M), vekil sunucu (M) | A5 | K |

- **Teknik ölçüm görünür, ticari bilgiye dönüşen ayrıntı görünmez:**

  | Görünür | Görünmez |
  |---|---|
  | Kuyruk uzunluğu · disk ve dosya sistemi kapasitesi · başarısız teknik iş sayısı · olağandışı dosya değişikliği sayısı | Bekleyen satış faturası sayısı · müşteri sayısı · tutar · dosya adı ve sahibi · değişen dosyanın içeriği |

  Olağandışı dosya değişikliği sayısı yalnız yerel panelde kalır; dış sağlık özetine girmez. İş türü yazılmaz: "Bekleyen fatura · 37" değil "Kuyruk ilerlemiyor · 37 iş · 18 dk".
- **Geri yükle** en ağır eylemdir: önce prova, sonra güvenlik yedeği; birden çok sahip varsa **iki sahibin** onayı, tek sahipse yeniden doğrulama ve yazılı onay (K). Yedek indirme kapalı başlar.
- **Güncelleme adımları (M):** ön kontrol → yedek → kurulum → sonuç. **Eski sürüme dön** yalnız o sürümün doğrulanmış kurtarma planı varsa çizilir. Kapalı ağda imzalı paket dosyayla yüklenir (K).
- **Sağlık raporunu indir** yerelde kalır; dışarı göndermek destek paketinin işidir.
- **Destek paketini paylaş** ile **Canlı desteğe izin ver** yan yana durmaz; biri ötekini açmaz (K). Canlı destek sürerken üstte kalan süre ve **Şimdi sonlandır** hep görünür.
- **Rol neyi görür:** operatör rol ve izin sayfalarını, denetçi hiçbir eylem düğmesini görmez (K).
- **İlk kurulum** sihirbazdır: etkinleştir → sistem sahibi → profil → yedek ve bakım saati → iki isteğe bağlı paylaşım (**ikisi de kapalı** gelir, K) → **kurtarma anahtarı** (kaydettiğini doğrulamadan bitmez).
- **Yedekten kur (M):** sihirbazın ilk adımında ikinci yol. Kurtarma **provası** ile **canlı kurtarma** ayrı seçilir. Canlıda sıra görünür: yedek doğrulanır → yeni düğüm yetkilendirilir → eskisi durdurulur → hak ve kimlik geçer → müşteri onaylar. İki düğüm aynı anda işlem yapamaz. Eskisinin durduğu doğrulanamıyorsa (kapalı ağ) ne olacağı **mimari karar bekliyor**; prototipte yalnız bu yer gösterilir.
- **Telefon:** Durum · Destek erişimini sonlandır · İşletim iznini çek. Geri yükleme ve rol yönetimi yoktur.

---

<a id="merkez"></a>

## 11. Merkez Paneli ve Lisans Merkezi

KontrolSoft'un ve Rebirth iş ortaklarının ekranlarıdır; müşteri yetkilisinin görünümü 07 §6'dadır. İki kapı, tek kimlik: davetle girilir, iki adımlı doğrulama zorunludur, birden çok görevi olan **hangi kurum ve rolle** çalıştığını seçer (K). Lisans Merkezi'ne girmek Merkez Paneli'ni açmaz (K).

### 11.1 İki ekranın ayrımı

| | Lisans Merkezi | Merkez Paneli |
|---|---|---|
| Soru | Kimin neye hakkı var, dayanağı ne? | Müşteriye nasıl hizmet veriyoruz? |
| Kayıtları | Müşteri, lisans, sözleşme, tahsis, paket, talep | Kurum kartı, düğüm, sürüm, destek talebi, iş ortağı ilişkisi |
| Durum | **Canlı** | Katalogda tarifli; ekranı yok |

### 11.2 Lisans Merkezi · canlı ekran korunur

Çalışan bir ürün olduğu için **şablonu değiştirilmez, yalnız ekleme ve ad düzeltmesi istenir** (P11'deki yöntem). Canlı menü role göre daralıyor (CL):

| Menü | Lisans sorumlusu | Satış | Destek | Sürüm | Güvenlik | İş ortağı |
|---|---|---|---|---|---|---|
| Genel Bakış · **Lisans işleri** (canlıda "İşlerim", Ç20) · Müşteriler | Evet | Evet | Evet | — | — | Kendi müşterileri |
| **İş ortakları** (canlıda "Bayiler") · Ürünler · Ölçüm türleri · Paketler | Evet | Evet | Evet | — | — | — |
| Değişiklikler | Evet | Evet | — | — | — | — |
| **İş ortağı talepleri** (canlıda "Bayi talepleri") | Evet | — | — | Evet | — | Evet |
| **İş ortağı personeli** (canlıda "Bayi personeli") | Evet | — | — | — | — | Yalnız yöneticisi |
| Denetim | Evet | — | Evet | — | Evet | — |
| Politika | Evet | — | — | — | — | — |
| Sürüm kanalları (Ç19) | — | — | — | Evet | — | — |
| Güvenlik | — | — | — | — | Evet | — |

**Arayüzde karşılığı var, davranış kabulü ayrı:** düğümler arası aktarımda miktar, durum, bekleme nedeni ve son teyit görünüyor. Bu, 07 §6.1'in çalıştığını **kanıtlamaz**. Ayrıca sınanacaklar: kaynakta hakkın gerçekten azalması · azalmanın doğrulanması · yoldaki hakkın kilitlenmesi · hedefin ancak bundan sonra artması · yetkili müşterinin tahsisi kendisinin yapabilmesi.

Şablonu korumak güvenlik ya da mimari çelişkiyi korumak değildir (P11).

Müşteri kartının on sekmesi (Genel · Ticari · Yetkililer · Sözleşmeler · Lisanslar · Tahsis ve düğümler · Kullanım · Bayi · Belgeler · Geçmiş) kalır; yalnız Bayi sekmesinin adı **İş ortağı** olur (Ç20).

| # | Eklenecek | Neden | Öncelik |
|---|---|---|---|
| L1 | "İkinci onay" → **Bağımsız onay** | Sözlük; hazırlayan kendi değişikliğini onaylayamaz (K) | Faydalı |
| L2 | Menüde grup başlıkları: Günlük · Müşteri · Katalog · Yönetim | On iki satır tek sırada; bugün tek başlık var. Sıra değişmez | Faydalı |
| L3 | `Ctrl K` müşteri adı ve koduyla da bulsun; sonuç, **sonuç sayısı ve otomatik tamamlama** kişinin rolü ve müşteri kapsamıyla sınırlı | Bugün yalnız ekran adlarını arıyor (CL) | Faydalı |
| L4 | Sürüm kanallarında **Kanalı değiştir** → **Kanal öner** (§11.3). Eski düğme, yeni yol hazır olunca **kontrollü geçişle** kalkar | Kanalı müşteri seçer | Gerekli |
| L5 | Müşteri kartında **Kurum kartını aç** | Merkez Paneli kurulunca | Sonra |

### 11.3 Merkez Paneli · sol gezinme

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Genel bakış** | Bugün hangi müşteri ilgilenmemi bekliyor | Logo | Başlangıç; role göre | Ö |
| **Kurumlar** | Sözleşme, düğüm, sürüm, destek bir arada | Destek talebi; Lisans Merkezi | Asıl kayıt. Görünümler: **Bitişi yaklaşanlar** (dışa aktarılır) · **Deneme istekleri** (M): uygun bul · reddet | K |
| **Düğümler** | Beş ayrı durum bilgisi | Kurum kartı | Kurumlar arası teknik bakış. İzleme kapalıysa **İzlenmiyor** yazar; lisans hareketinden sağlık çıkarılmaz (K) | K |
| **Sürümler** | Kademeli dağıtım: iç kullanım → erken → kararlı | Düğüm kartı | Duraklatma buradadır. Her sürümün **destek bitiş tarihi** (M): güncel sürüm ve önceki belirli bir pencere desteklenir, etkin güvenlik açığında istisna; süresi ticari karardır | K |
| **Destek talepleri** | Bana atanan, kurumun geçmişi | Kurum kartı | Talep açmak erişim vermez (K). **Canlı tanılama iste**: kapsam ve süre yazılır, onayı müşteri Node Admin'de verir (K) | K |
| **İş ortakları** | Satış, destek, işletim: üç ayrı ilişki | Kurum kartı | İzinler ayrı verilir (K). İş ortağı değişince eski yetki **hemen kalkar ya da süreli sürer**; ilişki kaydında seçilir (K) | K |
| **Denetim** | KontrolSoft tarafında kim ne yaptı | Kayıtların geçmişi | Müşterinin iş denetimi değildir | Ö |

- **Dört ayrı karar (Mustafa, 22 Aralık).** Varsayılan kanal **Kararlı**'dır.

  | Karar | Kimin | Nerede |
  |---|---|---|
  | Hangi sürüm hangi kanala sunulur | KontrolSoft | Merkez Paneli › Sürümler |
  | Düğüm erken kanalı mı, kararlı kanalı mı kullanır | **Yetkili müşteri yöneticisi** | Node Admin › Güncelleme |
  | Güncelleme ne zaman kurulur | Müşteri ya da yetkilendirdiği işletim sorumlusu | Node Admin › Güncelleme |
  | Sorunlu sürümün dağıtımı durdurulur | KontrolSoft | Merkez Paneli › Sürümler |

  KontrolSoft kanal **önerir**, müşteri adına değiştiremez. Ekranda iki uyarı durur: "Kanal değiştirmek güncelleme yüklemez" ve "Kararlı kanala dönmek eski sürüme döndürmez". İş ortağı yalnız müşterinin açıkça verdiği kapsamda işlem yapar. Kapalı ağda imzalı paketin elle yüklenmesi ayrı eylemdir, kanal seçimi değildir.
- **Dağıtım kartı** ölçülmeyeni başarı saymaz: "20 düğüm: 12 başarılı · 1 sorunlu · **7 bilinmiyor**" (K). Birincil eylem soruna göre **Dağıtımı duraklat**'tır.
- **İşlem talep et** düğümde çalıştırmaz; talep gönderir, düğüm kendi izniyle karar verir (K). Ekranda "Gönderildi · düğüm bekliyor", sonra "Uygulandı" ya da "İzin yok".
- **Bağlantı profili sınırı:**

  | Profil | İşlem talep et |
  |---|---|
  | Bağlı | Düğümün yerel kapsamı ve izni ölçüsünde |
  | Kısıtlı | Talep gönderilemez; düğme yerine nedeni yazar |
  | Kapalı ağ | Uzaktan işletim yok; bölüm çizilmez |

  KontrolSoft'un kendi barındırma altyapısını işletmesi, müşteri düğümünün içine müdahale değildir; iki iş aynı eylemle yapılmaz.
- Müşterinin faturası, çalışanı ve belgesi görünmez (K).
- **Arama (M):** kurum, düğüm, talep; rol ve kapsamla sınırlı.
- **İş ortağı** yalnız kendi müşterilerini ve kendi ilişkisinin satırlarını görür; Sürümler ve Denetim ona çizilmez.
- **AI Asistan** özetler ve taslak hazırlar; hak, onay ve işletim izni veremez.
- **Telefon:** kurum kartı ve destek talebi okunur; dağıtım yalnız duraklatılabilir.

---

<a id="login"></a>

## 12. Rebirth Login

**Soru:** Kim olduğunu doğrulayayım; nereye gidiyordun?

Menüsü ve ortak çubuğu yoktur. **Tek kart**, adım adım (K DS). Yalnız gereken adım çizilir:

| Sıra | Adım | Ne zaman görünür |
|---|---|---|
| 1 | Hesap | Oturum yoksa. **Hesap oluştur** da buradadır (K `hesap.md`: şirketsiz kişi AI uygulamalarıyla başlar); kapalı ağda çizilmez. Cihazda bilinen hesap varsa adı ve **Başka hesap kullan** |
| 2 | Doğrulama | Geçiş anahtarı, parola ya da kurumun istediği yöntem; gerekiyorsa ikinci adım |
| 3 | Müşteri | **Birden çok geçerli kurumsal müşteri üyeliği varsa** ve hedef ya da mevcut bağlam müşteriyi belirlemiyorsa. Yetkili kayıt bağlantısı müşteriyi belirliyorsa sorulmaz. Ötekinde bekleyen iş sayısı **yazmaz** (K) |
| 4 | Çalışma bilgisi | Yalnız belirsiz olan: şube, dönem, terminal, site. Tek seçenek varsa sorulmaz (K) |
| — | Hedef | Açmak istediği kayıt; hedef yoksa 06 §2.1'deki sıra |

- **Hedef, kimlik ve erişim doğrulanmadan söylenmez** (Y). Önce yalnız "Devam etmek için giriş yapın" yazar. Doğrulama ve kayıt erişimi tamamsa sonraki adımlarda "T-826 teklifi açılacak" yazabilir. Yetki yoksa kaydın adı, numarası ve varlığı açıklanmaz: "Bu bağlantıyı açamıyorsunuz. Gönderen kişiye danışın".
- **Hata hangi bilginin yanlış olduğunu söylemez;** hesabın var olup olmadığı anlaşılmaz.
- Alt satırda her adımda: **Giriş yapamıyorum** · Dil · **Hizmet durumu** (Status). Kapalı ağda Hizmet durumu çizilmez.
- **Kurumsal girişin ayrı düğmesi yoktur** (K); e-postanın alan adından tanınır, hesabın var olup olmadığı belli edilmez.
- **Seçim adımlarında** kişinin varsayılanı, yoksa son kullandığı seçili gelir (erişimi sürüyorsa); `Enter` ile geçilir (K).
- **Görünüm ayarları** (sahne, ışık, ses, açılış hikâyesi) cihaza aittir (K); "menü ve ortak çubuk yok" kuralının dışındadır.
- **Hesabını kurtarmak AI Identity kasasını açmaz** (K); kurtarma bitince ekranda yazar.
- **Yeniden doğrulama** aynı kartın küçük hâlidir ve çalışılan ekranın üstünde açılır; vazgeçilirse yarım iş kaybolmaz.
- **Paylaşılan bilgisayar ve kasa:** "Bu cihaz paylaşılıyor" seçiliyse hesap hatırlanmaz; oturum kapanınca önceki kişinin pencereleri, **önbelleği, belge önizlemeleri, aramaları ve taslakları** sonraki kişiye görünmez (K; kapsam ChatGPT). Sunucuya kaydedilmiş taslak kişinin kendi oturumunda durur.
- **Davet bağlantısı** aynı karttan geçer: hesap aç ya da gir → davetin geçerliliği ve **bu kişiye ait olduğu** doğrulanır → davet eden kurum ve rol görünür → kabul → doğrudan işe. Doğrulanmadan kurum ve rol yazmaz.
- **Kapalı ağda** yerel hesap; dış yöntemler çizilmez (K). POS, istasyon ve dış portallar kendi girişini korur.

---

<a id="status"></a>

## 13. Rebirth Status

**Soru:** Sorun bende mi, Rebirth'te mi?

Herkese açık sayfa; Login'den bağımsız çalışır (K). Ortak çubuk yoktur. Üstte tek cümlelik genel durum ve son güncelleme saati.

| Bölüm | İhtiyaç | Kaynak |
|---|---|---|
| **Şu an** | Hizmet hizmet durum; süren olayda son açıklama ve **sonraki bilgilendirme saati** | K |
| **Planlı bakım** | Ne zaman, ne kadar, ne etkilenir; takvime ekle | K |
| **Geçmiş** | Olaylar ve erişilebilirlik; ölçülemeyen süre ayrı. Hizmet satırı **kendi son 30 gününü** açar: ölçüm yöntemi ve aralığı | K |
| **Abone ol** | Yalnız seçtiğim hizmetler **ve duyuru türü** (kesinti ve iyileşme · planlı bakım). Oturum istemez (M): her iletide **Aboneliğimi yönet**, yalnız o aboneliği açar | K |
| **Benim hizmetlerim** | Oturumla: kendi düğümüm. Genel durum yeşilken benim düğümüm kesik olabilir; **iki durum yan yana**, birleşmez | K |

**Olay sayfası (K):** kalıcı bağlantısı olan tek sayfa; ilk bildirim, müdahale, doğrulama ve kapanış zaman çizgisinde. Şu an ve Geçmiş aynı sayfayı açar. Büyük olayda sonradan **Ne oldu, ne değiştirdik** bölümü eklenir (M); müşteri verisi ve hassas teknik bilgi içermez.
**Saat ve dil (M):** olay saati yetkili kayıttan gelir, cihazın diliminde ve dilimin adıyla yazar, UTC seçilebilir; Türkçe ve İngilizce. Altta Login'e bağlı olmayan **destek yolu** (M).

Erişilebilirlik oranı yalnız **merkezi hizmetlerindir**; müşteri düğümlerinin sağlığı bu orana karışmaz. **İzlenmiyor** ile **Kesinti var** ayrı durumlardır. Müşteri adı, düğüm kimliği ve belge sayısı genel bölümde yer almaz (K). Login çalışmıyorsa **Benim hizmetlerim** "Şu an açılamıyor; genel durum yukarıda" yazar. Telefonda tek sütundur.

---

## 14. Kısayollar

| Kısayol | İşlev |
|---|---|
| `Alt P` | Kayıtta ve listede **Çıktı al** (bütün ürünler) |
| `Alt N` | Otomasyon'da **Yeni akış**; Çıktı Merkezi'nde **Yeni şablon** |
| `Ctrl Enter` | Sınama ya da son kontrolü açar; yayımlamaz, göndermez (E5) |

Kısa kodlar: `otm` Akışlar · `ent` Entegrasyon Merkezi · `ice` İçe aktar · `ckt` Çıktı Merkezi (prototipteki `ŞÇ` Türkçe harf taşıdığı için değişir, E5) · `ilt` İletiler · `nok` Satış ve Yayın Noktaları. Node Admin, Merkez Paneli, Login ve Status'ün kısa kodu yoktur. Denetim: 13 §3.

## 15. AI Asistan

| İstek | Davranış |
|---|---|
| "Vadesi geçen müşteriye her pazartesi hatırlatma gitsin" | Akış taslağı; standart kural yetiyorsa Otomasyon'u **önermez** |
| "Bu akış dün neden çalışmadı?" | Duran adım ve neden; çözecek ekranı açar |
| "Bu Excel'i ürünlere aktar" | Eşlemeyi ve provayı hazırlar; aktarmaz |
| "Teslim formuna seri no ekle" | Şablon taslağı; yayımlamaz |
| "F-2048 müşteriye ulaştı mı?" | Durumu ve kanıtını yazar; "okundu" demez |
| "Bu faturayı tekrar gönder" | Sonuç belirsizse önce durumu sorgular |

## 16. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü.

| Kullanıcı | Senaryo | Sonuç |
|---|---|---|
| İlk kez kullanan işletme sahibi | Eski programdan ürünlerini taşımak | Ürünler listesinde İçe aktar; dört adım. **Risk:** geçmiş hareketleri de taşımak isterse Geçiş Asistanı'na geçmesi gerekir; 1. adım bunu sormalı |
| Deneyimli operasyon çalışanı | Günde 60 irsaliye basmak | `Alt P` · `Enter`; tasarım ekranını hiç görmez |
| Kurumsal yönetici | "Kargo bağlantısı kesik" uyarısı | Uyarı yetkiyse Bağlantılarım'a, teknikse Entegrasyon Merkezi'ne gider. **Risk:** nedeni uyarı belirlemeli; kullanıcı seçmemeli |
| Yapay zekâya iş devreden | Ajanlı destek akışı kurmak | Tasarımcıda onay adımı hazır gelir, yetkili yönetici kaldırabilir (İ4); taslak yanıt başlangıçta temsilcide |

## 17. En sık işlemler (R2)

Hepsi **varsayım**.

| # | İşlem | En erişilebilir yeri |
|---|---|---|
| 1 | Belge basmak ya da PDF almak | Kayıt › Çıktı al (`Alt P`) |
| 2 | Giriş yapıp kayda dönmek | Login |
| 3 | "Ulaştı mı?" sorusu | Kaydın gönderim durumu · `ilt` |
| 4 | Dosya içe aktarmak | Liste › İçe aktar |
| 5 | Kesik bağlantıyı onarmak | Uyarıdaki bağlantı |
| 6 | Şablonda küçük değişiklik | Çıktı al › Bu şablonu düzenle |
| 7 | Duran akışı bulmak | Bildirim · Otomasyon › Genel bakış |
| 8 | Yedeğin sağlam olduğunu görmek | Node Admin › Durum |

## 18. Değerlendirme sonucu (ChatGPT, 22 Aralık)

| Konu | Sonuç |
|---|---|
| Bağlantılarım ve Entegrasyon Merkezi | Ayrı ekranlar, tek bağlantı kaydı (§1.1) |
| Üç merkezin Hub'da görünmesi | **Düzeltildi:** işletme büyüklüğü değil yetenek, yetki ve profil (§2.2) |
| Toplu aktarımı geri alma | Yok; prova güçlendirilir (§5). **Karar** (Mustafa kararı değerlendiricilere bıraktı ve sonucu onayladı) |
| Sistem Sağlığı | Ayrı uygulama değil; tek olay, dört kapsam (§9) |
| Sürüm kanalı | Yetkili müşteri yöneticisi seçer (§11.3). **Onaylandı** (Mustafa) |
| Lisans Merkezi | P11 yaklaşımı; arayüz uyumu ile davranış kabulü ayrı (§11.2) |
| Node Admin | Bağımsız işletim paneli; ortak çubuk ve AI Asistan yok (§10) |
| Sekiz düzeltme | Login'de hedef (§12) · akışın başka şirkete kopyalanması (§3.4) · teknik ölçüm sınırı (§10) · kesinleştirmeden önce doğrulama (§5) · özgün belge ve nüsha (§6.1) · bağlantı profili (§11.3) · onayların yeri (§2.3) · Status ve yeniden gönderim (§7, §13) |

## 19. Katalog sayfalarına sonra işlenecekler

**İşlendi (23 Aralık).** Bu listedeki maddeler katalog sayfalarına aktarıldı.

- `veri-entegrasyon-studyosu.md`: "Tümü menüsü" yanına liste ekranındaki **İçe aktar** (Ç22).
- `merkez-paneli.md`: Lisans Merkezi'nde "İşlerim" → "Lisans işleri" (07 §13 ile aynı); "Bayi" → "Rebirth iş ortağı".
- `iletisim.md`: listenin adı **İletiler** kabul edilirse (Ç18).
- `sistem-sagligi.md`: Kesinti raporunun adı ve girişi (Ç21).
- `veri-entegrasyon-studyosu.md`: provada eski ve yeni değer karşılaştırması, satır seçimi, kesinleşmeden vazgeçme, güvenli sürdürme ve aktarım geçmişi; toplu geri alma vaat edilmez (karar, 22 Aralık).
- `node-admin.md`, `merkez-paneli.md`: kanalı müşteri seçer, varsayılan kararlı, KontrolSoft önerir ve dağıtımı durdurabilir.
- `entegrasyon.md`: Kaynak sistemler tablosu; bugün yalnız `lisans-sistemi.md` ve `sektorler.md` anıyor.
- `iletisim.md`: KEP sağlayıcısını bağlamak Entegrasyon Merkezi'ne değil **Bağlantılarım**'a yönlenir; eski onayı düşüren değişikliklere gönderici hesap ve dayanak eklenir; yetki yoksa gönderim engellenir.
- `status.md`: merkezi hizmet erişilebilirliği ile düğüm sağlığı, İzlenmiyor ile Kesinti var ayrılır.
- `iletisim.md`: şablonun dili, ulaşılamayan adresler, gönderenin doğrulanma durumu · `satis-ve-yayin-noktalari.md`: hazırlanıyor durumu, depo ve şube bağı · `node-admin.md`: uyarılar, sertifika, yedekten kurulum (23 Aralık).
