# Ortak ekranlar gezinmesi · Taslak 3.1

Taslak 3.1 (23 Aralık): Hub yeniden gruplandı (§7), üst çubuğun istisnaları yazıldı (§1), açılış ekranının sayımı düzeltildi (§2.1), kaydın şirketi ve paket simgesi netleşti (§4, §9.2, §10.1).

Taslak 3 (23 Aralık): dış inceleme ve Mustafa'nın onayları işlendi (karar kartının içi, devret, bilgi iste, yokluğumda, bahsedilenler, duyuru, yardım, gizlilik ve verilerim, Home kartları). **M** işareti: Mustafa'nın 23 Aralık'ta onayladığı yeni davranış.

Taslak 2.1: Tur 8 çapraz denetimi (Hub'da üç merkez, tek yüzeyde yarım iş, kısayol tablosu).

Taslak 2: ChatGPT'nin 21 Aralık değerlendirmesi işlendi (bölüm 15). Claude ve ChatGPT mutabık; **S2** (açılış ekranı) Mustafa tarafından onaylandı.

23 Aralık 2026 · Tur 1. Çalışma belgesi; bu klasör dışında hiçbir depoya aktarılmaz. Ortak gezinme kuralları Sürüm 1.7'ye (`01-ortak-gezinme-kurallari.md`) dayanır; kural kodları (T0, G1, İ2, P5…) oradandır.

**Kapsam:** Home · Hub · İşlerim (toplu karar ekranıyla) · Bildirimler · Hesap · AI Asistan · Tezgâh (çalışma ortamı). Turların hiçbirinde yeri olmayan iki ortak erişim de buraya alındı: **Arama ve komut** (erişim 2) ile **Çalışma bağlamı** (erişim 7).

**Kaynaklar:** Companies `c954ae0` (`home.md`, `hub.md`, `islerim.md`, `bildirim.md`, `hesap.md`, `login.md`, `ai-asistan.md`, `tezgah.md`, `deneyim.md`, `karar-ve-onay.md`, `arama-ve-referans.md`, `sirket-yapisi-ve-calisma-baglami.md`, `sozluk.md`); Design Lab `dbb7025` (tasarım sistemi 1.2: DS 02, 04, 06 ve bileşenler; prototipin komut tablosu `src/core/commands.ts`: **PR**); menü v5.

**İşaretler:** **K** kaynakta yazılı · **Ö** bu çalışmanın önerisi · **B** kaynakta belirsiz. Kaynağı yazılmamış satır **Ö**'dür.

**Kalıp (P7):** Bu ekranlar ürün değildir; ERP, CRM ve CMS kalıbının on beş bölümü her birine zorlanmadı. Ortak davranış bölüm 0–2'de bir kez yazıldı, her ekran yalnız kendine özgü olanı taşır.

---

## 0. Kaynaklardaki çelişkiler ve sonuçları

Kaynakları okurken birbirini tutmayan yerler çıktı. **S2** onaylandı (Mustafa, 21 Aralık). S10 23 Aralık'ta karara bağlandı. Ötekilerde Claude ve ChatGPT mutabık. Metnin geri kalanı son sütuna göre yazıldı.

| # | Konu | Çelişki ya da boşluk | Bu belgede geçerli olan |
|---|---|---|---|
| **S1** | **Bekleyenler'in anlamı** | Kurallar İ ve ERP belgesi: Bekleyenler alanın, **yetkim dahilindeki bütün** operasyonel kuyruğudur. Companies tersini söylüyor: `sozluk.md` "Operasyon kuyrukları burada değil, Kayıtlar ve İzleme bölümlerindedir"; `tezgah.md`, `islerim.md`, `deneyim.md` ve README Bekleyenler'i "bu alanda **size atanan** görevler" diye anlatıyor | **Kurallar İ geçerli** (Mustafa 21 Aralık'ta mevcut kararların geçerli olduğunu bildirdi; bu çelişki kendisine ayrıca gösterildi). Kuyruğun başında **Bana atanan** süzgeci durur; Companies'teki ihtiyaç kaybolmaz. Gerekçe: tahsilat ekibi 500 kalemlik kuyruğu çalışır, kime atandığı sonraki sorudur. Companies metni 23 Aralık'ta uyarlandı |
| **S2** | **İlk açılış ekranı** (Mustafa) | `home.md` "Açılış ekranını siz seçin" diyor; kullanıcı hiç seçmediyse ne açılacağı yazılı değil | Tek uygulaması olan kullanıcı **o uygulamanın başlangıcında**, birden çok uygulaması olan **Home'da** açılır. Akış bölüm 2.1'de |
| S3 | `G` sonra `H` Tezgâh'ta | Tezgâh listelerinde arama kutusu hep odaktadır ve panelde harf yazmak süzgece geçer (DS 02, PR). `G` tuşu bu durumda aramaya yazılır; E4'teki kısayol ERP'nin çoğu ekranında **çalışmaz** | `G H` tek yüzeyli uygulamalarda ve kokpitte kalır. Tezgâh'ın güvenilir yolu komut aramasında kısa kod: `Ctrl K` · `ho` · `Enter` (Home), `Ctrl K` · `is` · `Enter` (İşlerim, K v5 §8) |
| S4 | `Alt M` | DS 1.2 ekosistem genelinde Meridian düğmesine (bugünkü AI Asistan) öneriyor; prototipte "Menüde süz"e atanmış | `Alt M` **AI Asistan'ındır.** Menüde süzmenin ayrı tuşa ihtiyacı yok; açık panelde harf yazmak zaten süzer |
| S5 | `Ctrl Alt N` (ERP belgesi §9) | Windows'ta `Ctrl Alt`, `AltGr` ile aynıdır; Türkçe klavyede `AltGr` karakter yazar. Prototipte "Yeni kayıt" `Alt N` | ERP belgesinde `Alt N`'ye dönüldü; sınanana kadar öneridir (bölüm 12) |
| S6 | Tezgâh'ta iki ürün | ERP de MRP de Tezgâh kipindedir. İkisi birlikte açıkken hangi ray görünür, kaynakta yok | **Tek Tezgâh.** Ray, ürün kimliğinde yazan ürününkidir; Hub'dan MRP seçilince ray değişir, açık pencereler ve iş rafı yerinde kalır (bölüm 9) |
| S7 | Bildirim sekmesi | `sozluk.md` ve kutu görseli "Onaylar"; `bildirim.md` metni "İşlemler" | **Onaylar** (sözlük esastır) |
| S8 | Başka şirketin bildirimi | DS Notification: "tek kapsamlı uygulamada kapsam değişimi açıkça sorulur". Companies: kayıt açılır, çalışma şirketi değişmez | **Companies.** İşlem türü ne olursa olsun **daima kaydın şirketine** bağlıdır; ayrıca teyit isteyen durumlar bölüm 4'te |
| S9 | Yetkisiz ya da kullanılamayan erişim | DS 02: "gizlenmez, pasif durur". Companies: kullanılabilir model yoksa AI Asistan **görünmez** | **Companies ve kurallar Y.** AI Asistan düğmesi hiç çizilmez |
| S10 | Telefon uygulaması | Companies telefonda Home, İşlerim, Bildirim ve şirket değişimi var diyor; bunların tek bir "Rebirth" uygulamasında mı, her ürünün içinde mi durduğu yazılı değil | **Karar (Mustafa, 23 Aralık):** tek Rebirth uygulaması (01 P21, 15 §4) |

---

## 1. Ortak üst çubuk (masaüstü ve tablet)

Ortak üst çubuğu taşıyan bütün ürünlerde aynı sırada, soldan sağa. Başka sıra, başka ad kullanılmaz.

**Taşımayanlar:**

| Yüz | Üst çubuğu |
|---|---|
| **AI Mail · AI Contacts · AI Identity** | Kendi çubuğu (01 P11). Yalnız **Uygulamalar, Bildirimler ve Rebirth Hesabı** eklenir (11 §2). Ortak AI Asistan, İşlerim ve çalışma bağlamı çipi **konmaz**. AI Calendar ve AI Files ise ortak çubuğu taşır |
| Kasa, istasyon, saha, sınav, Login, Status, Node Admin, dış portallar | Kendi düzeni (00 §4) |

AI Asistan'ın bulunmadığı yerlerin tam listesi 13 §5'tedir.

| Sıra | Öğe | İhtiyaç | Diğer yollar | Neden burada | Ayrıntı |
|---|---|---|---|---|---|
| 1 | **Ürün kimliği** | Bulunduğum ürünün başlangıcına dönmek | Ürünün ilk gezinme öğesi | Ürün alanının başı; Home'a götürmez (E, P5) | Home'da "Rebirth Home" yazar |
| 2 | **Çalışma bağlamı** çipi | Kimin adına çalıştığımı görmek, değiştirmek | Hesap menüsü; komut | Yanlış şirkette işlem en pahalı hatadır (K DS 02) | Bölüm 4 |
| 3 | **Arama ve komut** | Kaydı, ekranı ya da işi bulmak | `Ctrl K` | Orta; tek giriş (K DS 02) | Bölüm 3 |
| 4 | **AI Asistan** | Sormak, iş devretmek | `Alt M` (S4); komut alanındaki SOR satırı; kayıtta "Sor" | Aramanın yanı (K DS 02) | Bölüm 8 |
| 5 | **İşlerim** + sayı | Benden ne bekleniyor? | Home kartı; bildirim; ERP rayında `İŞ` | Bildirimden ayrı: iş, haber değildir (karar 5) | Bölüm 5 |
| 6 | **Bildirimler** + sayı | Ne oldu? | Home kartı; telefon bildirimi | İşlerim'in yanında durur ki fark öğrenilsin | Bölüm 6 |
| 7 | **Uygulamalar** (Hub) | Başka uygulamaya geçmek | Komutta uygulama adı | Ekosistem köşesi (K DS 02) | Bölüm 7 |
| 8 | **Hesap** (avatar) | Kişisel ayar, yardım, oturum | Komut: "Hesabım" | En uç köşe, her üründe aynı (K DS 02) | Bölüm 10 |

**İki sayı farklı şeyi sayar:**

| Sayı | Sayılan | Sayılmayan |
|---|---|---|
| İşlerim | **Onayımda** ve **Bana atanan** açık işler | Beklediklerim (sıra bende değil) |
| Bildirimler | Okunmamış bildirimler | Okunmuş ama işi açık olanlar |

Aynı iş birden çok görünümde olsa da **bir kez** sayılır. Beklediklerim'in sayısı yalnız kendi sekmesinde yazar. Sayı görüntüleme kapsamına uyar; erişemediğim kaydı hiçbir biçimde ima etmez (Y). 99'dan sonra "99+" yazar.

**Aynı anda tek katman:** Hub, Bildirimler, Hesap ve bağlam listesi birbirinin yerine açılır; `Esc` kapatır ve odağı açan düğmeye döndürür. AI Asistan katman değil paneldir, bunlarla birlikte açık kalabilir.

**Dar pencere (760 px altı):** Arama simgeye iner; çip kısa kodla kalır; hiçbir erişim yer değiştirmez (K DS 04).

---

## 2. Telefonda ortak erişimler

K (`deneyim.md`): Telefonda Home, İşlerim, Bildirimler ve çalışma şirketi değişimi **vardır**; Tezgâh **yoktur**.

| Yer | Ürün içindeyken | Home'dayken |
|---|---|---|
| Üst satır | Başlık · altında şirket çipi · sağda avatar | Aynı |
| Alt çubuk | **Ürünün kendi hedefleri** (P2a; ör. CRM `Bugün · Fırsatlar · + · Hesaplar · Ara`) | `Home · İşlerim · Bildirimler · Ara` |
| Avatar → hesap sayfası | İşlerim · Bildirimler · Uygulamalar · Çalışma şirketini değiştir · Hesap | Uygulamalar · Çalışma şirketini değiştir · Hesap |
| AI Asistan | Ara ekranındaki işaret; tam ekran açılır | Aynı |

- **Home'un alt çubuğunda `+` yoktur.** `+` ürünün işini başlatır; Home kendi başına iş başlatmaz, kayda götürür.
- **Avatar rozeti:** Ürün içindeyken İşlerim ya da Bildirimler'de yeni bir şey varsa avatarda nokta görünür. Sayı hesap sayfasında yazar.
- ERP'nin telefon yüzünde İşlerim alt çubuktadır (ERP belgesi §11); hesap sayfasındaki satır yine kalır, ikisi aynı ekranı açar.
- **Cihaz bildirimi** ilgili karta ya da kayda doğrudan açılır. Oturum bitmişse önce giriş yapılır, sonra aynı yere dönülür (K `login.md`).

### 2.1 Açılış ekranı (S2; Mustafa onayladı, 21 Aralık)

Oturum açılınca sırayla bakılır; ilk uyan geçerlidir.

| Sıra | Durum | Açılan |
|---|---|---|
| 1 | Doğrudan bir hedefe geldim (kayıt bağlantısı, bildirim, uygulama adresi) ve yetkim var | O hedef (K `login.md`) |
| 2 | Açılış tercihim var **ve hâlâ erişebiliyorum** | Tercihim (Hesap › Tercihler). Erişim kalkmışsa alttaki sıraya geçilir |
| 3 | Kullanmaya yetkili olduğum **iki ya da daha çok** uygulama var | Home |
| 4 | Kullanmaya yetkili olduğum **bir** uygulama var | O uygulamanın başlangıcı |
| 5 | Uygulamam yok, yönetim yetkim var (ör. BT yöneticisi) | Yönetim Merkezi |
| 6 | Uygulamam ve yönetim yetkim yok, satın alma yetkim var | Store |
| 7 | Hiçbiri yok | Bekleyen davetim varsa o; yoksa Home (AI Calendar ve AI Files orada) ve "Erişim iste" |

- **Sayılan:** oturum açan kişinin kullanmaya yetkili olduğu iş ve bireysel uygulamalar. **Sayılmayan:** her hesapla gelen **AI Calendar, AI Files** ile **Raporlar ve Analiz** (sayılsaydı hiç kimsenin "tek uygulaması" olmazdı); Home, Hub, Store, ortak hizmetler, yönetim ekranları; kurumun edindiği ama kişiye atanmamış uygulamalar.
- **Yeni uygulama açılış ekranını değiştirmez.** İlk açılışta bulunan sonuç kişinin tercihi olarak saklanır; ikinci uygulama gelince Home bir kez **önerilir**, kendiliğinden geçilmez (T3a ile aynı ilke).
- POS kasası, üretim istasyonu ve dış portallar kendi girişini korur.

---

## 3. Arama ve komut

`Ctrl K` ile açılan katman; telefonda tam ekran sayfa. Tezgâh'ta, tek yüzeyde ve Home'da aynıdır.

### 3.1 Sonuç grupları

| Sıra | Grup | İçerik | Neden bu sırada | Kaynak |
|---|---|---|---|---|
| 1 | **Komut** | "Yeni teklif", "Cariler", "Home" · kısa kod tam eşleşirse en üstte | Kullanıcı çoğu zaman bir iş başlatır | K DS, v5 §8 |
| 2 | **Kayıt** | Cari, belge, ürün, kişi; her satırda **şirket, kaynak uygulama, tür** | Aynı adın hangi şirkette olduğu görülmeli | K `arama-ve-referans.md` |
| 3 | **Sor** | Yazılanı AI Asistan'a sorar ya da işi **başlatır** (E2) | Aradığını bulamayanın sonraki yolu | K DS; E2 |
| 4 | **Edinilebilir** | Kurumda olmayan uygulama; yalnız görmeye yetkili kişiye (Y) | İş sonuçlarına karışmaz | K `arama-ve-referans.md` |

**Yeni iş ile açık kayda işlem ayrı görünür.** Bir kayıt açıkken onun eylemleri "Bu kayıtta · T-826 · Tasarım A.Ş." başlığıyla, "Yeni …" komutları çalışma şirketinin adıyla yazılır.

Boş grup yazılmaz. Bulunduğum ürünün komutları önce gelir; öteki uygulamaların komutları uygulama adıyla görünür (K DS).

### 3.2 Davranış

| Konu | Davranış |
|---|---|
| Boş alan | Son açtığım kayıtlar ve son kullandığım komutlar. **Açık pencereler** Tezgâh'ta en üsttedir. Favoriler ayrı grupta (01 P19). Tür süzgeci **Komutlar** iken boş alan, uygulama uygulama bütün açabildiğim ekranları listeler; edinilebilir olanlar ayrı yazar (M) |
| Süzgeç | Alanın altında tür (Tümü · Kayıtlar · Belgeler · Komutlar) ve şirket (K) |
| Kapsam | Yalnız görüntüleme kapsamım; dışarıda kalan kayıt için ipucu verilmez (K) |
| Satır eylemleri | `Enter` aç · Tek yüzeyde `Ctrl` ile tıklama yeni sekmede açar (`Ctrl Enter` birincil eylemindir, E5) · sağ tık: Aç · Yeni sekmede aç · Numarayı kopyala · Favoriye ekle · Bütün ilişkileri gör |
| Geçmiş | Kişiseldir; kapatılabilir, silinebilir (K). Yeri Hesap › Tercihler |

**İlişkiler Gezgini (K `arama-ve-referans.md`).** Her kaydın **İlgili** bölümünde **Bütün ilişkileri gör** vardır: sipariş, teslim belgesi, fatura ve talep zinciri tek ekranda izlenir. Göremediğim kaydın adı, sayısı **ve orada bir ilişki olduğu** yazmaz (Y).

**Ortak kısa kodlar:** `is` İşlerim (K v5) · `ho` Home · `bi` Bildirimler · `cs` Çalışma şirketini değiştir · `tkm` Rebirth AI Calendar · `ra` Raporlar ve Analiz · `kis` Kişi ve kuruluşlar. Ürünün kendi kodlarıyla çakışma her ürün turunda denetlenir; `ho`, `bi` ve `cs` prototipin bugünkü kod listesinde boştur.

---

## 4. Çalışma bağlamı

Çip iki bilgiyi ayrı taşır (E, kural 7; K `sirket-yapisi…`): **çalışma şirketi** (yeni işlem kimin adına) ve **görüntüleme kapsamı** (hangi şirketlerin kayıtlarını görüyorum). Şirket adının yanında kurumun **paket simgesi** durur; aynı kurumun bütün şirketlerinde aynıdır, tekil ve özel pakette çizilmez.

| Kullanıcının durumu | Çip |
|---|---|
| Şirketsiz kişisel hesap | Çip yok (K: bireysel kullanımda şirket yönetimi gösterilmez) |
| Tek şirket | Şirket adı yazar, açılmaz. Şube, dönem ya da site gibi ürün seçimi varsa yalnız onu açar (T1) |
| Birden çok şirket | Çalışma şirketi; kapsam farklıysa yanında "3 şirket görünüyor" |

**Açılan liste:**

| Bölüm | İçerik | Kural |
|---|---|---|
| Çalışma şirketi | Üye olduğum şirketler; seçili olan işaretli; 7'den fazlaysa arama | Onay bekleyen ya da askıdaki şirket seçilemez, nedeni yazar (K `login.md`, DS) |
| Ürünün seçimi | ERP'de şube ve dönem · CMS'te site ve ortam · POS'ta kasa ve vardiya | Ürün belgesi belirler |
| Görüntüleme kapsamı | Hangi şirketlerin kayıtlarını göreceğim | Ayrı bölüm, ayrı başlık. Yeni yetki vermez (K) |
| Varsayılan yap | Açılışta hangi şirket | Yalnız başlangıç seçimidir (K) |

**İşlem hangi şirkette yapılır?**

| İşlem | Şirket | Ayrıca teyit |
|---|---|---|
| Menüden ya da komuttan yeni iş | Çalışma şirketi | Yok |
| Açık kayda uygulanan **her** işlem: mali, stok, personel, dış iletişim, alan değişikliği | **Kaydın şirketi**; eylemin yanında yazar | Yok |
| Başka şirketin kaydından yeni belge ya da mali sonuç | Kaydın şirketi | **Var** (K `sirket-yapisi…`) |

Teyit, bağlılığın yerine geçmez: teyit istenmeyen işlem de yanlış şirkette yapılamaz.

**Değişince ne olur (K):** Açık pencere ve taslaklar kendi şirketinde kalır. Uygulama değiştirmek, bildirim ya da kayıt açmak çalışma şirketini **değiştirmez**. Bir kısa bildirim yeni şirketi yazar; "Geri al" sunar (Ö).

**İki ayrı kurumsal müşteride üye olan kişi (K `login.md`):** Müşteri Login'de seçilir ve ortak ekranlar birleşmez. Yolu: Hesap › **Müşteri değiştir** → Login (Ö). Çipte öteki müşteri görünmez; bekleyen işinin sayısı da yazmaz (K).

---

## 5. İşlerim

**Soru:** Bugün hangi işler benim kararımı bekliyor, hangileri için ben başkasını bekliyorum? (K)

**Kip:** Tek yüzey: solda liste, sağda seçili işin karar kartı ya da özeti (K DS "liste + ayrıntı"). Telefonda Cep. Tezgâh'ta pencere olarak da açılır. Kendi adresi vardır; Hub'da kutucuğu yoktur (şablon haritası).

### 5.1 Gezinme

Sol gezinme yoktur; üç sekme yeter (K).

| Sekme | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Onayımda** | Kararımı bekleyen bağımsız onaylar | Home kartı; kaynak kayıttaki aynı kart | İlk sekme: başkasını bekleten iş |
| **Bana atanan** | Yapacağım ve inceleyeceğim işler; eksik bilgi, sonucu belirsiz işlem | Ürün içindeki süzülmüş görünüm (ERP `İŞ`, Destek "Bana atanan talepler") | Kendi işim. Kaynak yeniden açılırsa iş yeniden açılır ve **önceki sorumluya** döner (K) |
| **Beklediklerim** | Başkasından ya da ajandan beklediğim | Kaydın kendisi | Takip; sayıya girmez |

Her sekmede sıra **Bugün**, **Gecikenler** (K), sonra **Daha sonra** (Ö). Boş grup yazılmaz.

| Araç çubuğu | İçerik |
|---|---|
| Uygulama süzgeci | Tümü · ERP · WORK · … Ürünün içinden açıldıysa o ürün seçili gelir; çip görünür ve **kaldırılabilir** (İ) |
| Şirket süzgeci | Yalnız birden çok şirket görüyorsam (T1) |
| Arama | İş adı, kayıt numarası, kişi (M) |
| Tür süzgeci | Onay · İnceleme · Devir · Görev · Eğitim … |
| Vekâlet | Yalnız vekâletim varsa: "Ali Demir adına". Satırda da yazar (K: kimin adına hareket ettiğim görünür) |
| Tamamlananlar | Sonuçlanan işler; **Kaynakta tamamlandı** ayrı durumdur (K) |

### 5.2 Satır ve birincil eylem

Satırda: iş · kaynak kayıt · uygulama · şirket · son tarih · (varsa) kimin adına. Birincil eylem türe göre değişir; adı ne olacağını söyler.

| Tür (K `islerim.md`) | Birincil eylem | Nerede biter |
|---|---|---|
| Onay | Karar kartında "%8 iskontoyu onayla" · Reddet | **Burada** (karar kartı tektir) |
| İnceleme (belirsiz ödeme, e-belge, eksik bilgi) | İncele | Kaynak kayıtta; sonuç doğrulanınca kapanır |
| Devir | Devralanı ata | Yönetim Merkezi |
| WORK görevi | Görevi açan da benimse **Tamamla**, değilse **Teslim et** (10 §3.3) · Görevi aç | **Burada** ya da WORK'te |
| Zorunlu eğitim | Eğitimi aç | LMS |
| Destek talebi · Servis ziyareti · Lojistik istisnası | Talebi aç · Servis iş emrini aç · Gönderiyi aç | Kendi uygulaması |
| Veri talebi | Adımı aç | Kişi ve Kuruluş |
| Beklediğim | Durumu izle | Yetkim ölçüsünde |

Karardan sonra aynı listede **sıradaki iş** seçilir; kullanıcı listeye dönmez. Kaynak kayda gidildiyse dönüşte liste aynı süzgeç ve sıradadır (U4). Başkası karar verdiyse satır sonucu gösterir, eylem sunmaz (K).

**Karar kartının içi** (K `karar-ve-onay.md`; bütün ürünlerde aynı kart): **ne** isteniyor · **neden** · **kanıt** · **etki** · **geri alma koşulu**; altında işlem künyesi (kim istedi, kimin adına, hangi kural) ve **adım geçmişi**. Onaycının kendine yazdığı gerekçe talep sahibine kendiliğinden açılmaz (K).

| Eylem | Kural (M) |
|---|---|
| **Bilgi iste** | Onayla ve Reddet'in yanında üçüncü düğme. İş talep sahibinin Bana atanan'ına düşer; yanıtlayınca **aynı onaycıya** döner. Dayanak değiştiyse önceki onay geçmez, yeni sürümle gelir |
| **Devret** | Neden zorunlu; yalnız o işe ve şirkete yetkisi olana. Talep sahibine devredilemez, onayın bağımsızlığını bozamaz. İlk sahibi Beklediklerim'de izler |
| **Üzerime al · Bırak** | Yalnız birden çok kişiye düşen işte; aynı işi iki kişi alamaz |
| **Ertele** | Yalnız Bana atanan'da, tarihli. **Onayda yoktur**, çünkü başkasını bekletir. Son tarih değişmez; gecikirse yine görünür |
| **Geri çek** | Beklediklerim'deki kendi talebimde; kaynak ürünün eylemini açar |

**Yokluğumda (M).** Hesap menüsündedir: tarih, şirket, iş türü ve vekil seçilir; kurum politikası isterse yönetici onaylar. Kayıt Yönetim Merkezi › Vekâletler'dedir (07 §3.3), ikinci liste tutulmaz.

### 5.3 Toplu karar ekranı

| Konu | Davranış | Kaynak |
|---|---|---|
| Nasıl açılır | İşlerim'de aynı şirketten, aynı türden birden çok satır seçilince **Birlikte incele** · Home kartı · ürün kuyruğundaki toplu eylem | K |
| Farklı şirket ya da tür seçilirse | Düğme kapanır, nedeni yazar: "Tek şirket ve tek tür seçin" | K kural, Ö metin |
| İçerik | Satırlar, dayanak, sonuç; seçimden çıkarma; toplamların yeniden hesabı | K |
| Eylem | Düğme kapsamı söyler: "2 talebi onayla · 42.600 TL" | K |
| Değişen satır | Ayrılır; "Kanıtı yenile" | K |
| Dönüş | Açıldığı liste | Şablon haritası |

### 5.4 Sağ tık, kısayol, telefon

- **Sağ tık:** Aç · Kaynak kaydı aç · Karar kartını aç · Numarayı kopyala · AI Asistan'a sor. **Onayla ve Reddet sağ tıkta yoktur:** karar, dayanağı görülmeden verilmez.
- **Kısayol:** `↑ ↓` satır · `Enter` aç · `1` `2` `3` sekmeler · `Space` seç · `Ctrl Enter` karar kartının son kontrolünü açar, atlamaz (E5).
- **Telefon:** Sekmeler üstte; satıra dokununca kart tam ekran; Onayla ve Reddet altta, başparmak bölgesinde. Kaydırarak onaylama **yoktur**.

**Bilinçli olarak konmayanlar:** Yeni görev (WORK'ün işi; İşlerim görev üretmez, K) · AI Mail kişisel takipleri ve Söz Defteri (K) · açık taslaklar (iş rafı).

---

## 6. Bildirimler

**Soru:** Ne oldu? Bildirim haber verir ve kayda götürür; **karar verdirmez** (K).

**Biçim:** Üst çubuktan açılan katman; telefonda sayfa. Ayarları ayrı sayfadır.

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Tümü** · **Bahsedilenler** (M) · **Güvenlik** · **Onaylar** · **Sistem** sekmeleri | Türe göre bakmak | — | Güvenlik uyarısı kalabalıkta kaybolmasın | K (görsel, sözlük; S7) |
| Satır | Olay, uygulama, şirket, zaman; önizleme varsayılan gizli | — | İçerik ekrana sızmaz | K DS |
| Tümünü okundu say | Kutuyu temizlemek | — | İşleri kapatmaz | Ö |
| Bildirim tercihleri | Hangi olay, ne zaman, hangi kanaldan; sessiz saatler | Hesap › Bildirimler (asıl yer, A1) | Rahatsız eden bildirimden ayara tek adım | K / Ö |

**Satıra dokununca:** ilgili kayıt ya da karar kartı açılır; çalışma şirketi değişmez (S8).

| Durum | Satırda |
|---|---|
| Okundu, iş bitmedi | "Okundu · iş açık" ve İşlerim'e bağlantı (K DS) |
| Erişimim kalktı | **Satır kalkar, sayı düşer.** Kaydın adı, şirketi, türü ve varlığı ima edilmez (Y). DS'nin "satır silinmez" kuralının yerine geçer |
| Aynı kayıtta aynı olay | Yeni satır yok, sayaç artar (K DS) |
| Kritik güvenlik uyarısı | Sessiz saatte de gelir; kapatılamaz (K) |

**Sağ tık ya da satır menüsü:** Aç · Okundu / okunmadı yap · Bu tür için ayarı aç. **Kısayol:** varsayılan yok (K DS); komutta `bi`.

**Bahsedilenler** yalnız adımla (`@`) doğrudan muhatap alındığım yorumları toplar: WORK, Destek Masası, Meridian ve yorum taşıyan bütün ürünler. Genel yorum ve takip bildirimi Tümü'nde kalır.

### 6.1 Şirket duyurusu (M)

Ayrı uygulama değildir, bildirimin bir türüdür. Yetkili kişi Bildirimler'den **Duyuru yaz** der: metin · hedef (şirket ya da şube) · **bitiş tarihi**. Bildirim gider, Home'da kart olarak durur, süresi dolunca Home'dan kalkar; denetim geçmişi silinmez. "Okudum" onayı, yorum, anket ve takvime düşürme **yoktur**. Kanıt isteyen bilgilendirme (iş güvenliği) LMS'in işidir.

---

## 7. Hub

**Soru:** Başka hangi uygulamada işim var? Geçiş menüsüdür; pano değildir (K). Çalıştığım belgeyi kapatmaz, çalışma şirketimi değiştirmez (K).

| Sıra | Bölüm | İçerik | İhtiyaç | Neden bu sırada |
|---|---|---|---|---|
| 1 | **Home** | Tek satır | Günümün tamamına dönmek | Kurallar E, 5 |
| 2 | **Çalışma alanına dön** | Yalnız Tezgâh'ta açık pencere varsa: "4 pencere" | Yarım işe dönmek | Tezgâh uygulama değildir (P6) |
| 3 | **Uygulamalarım**, iki başlık altında | Edinilmiş **ve** yetkili olduğum uygulamalar: simge, ad, tek gerçek durum ("9 talep açık") | Geçmek | Hub'ın asıl işi |
| 3a | · **İş uygulamaları** | ERP, CRM, Destek Masası ve edinilen öteki iş uygulamaları (WORK, HR ve Meridian dahil). Sonunda, rapor görmeye yetkili kişide, **Raporlar ve Analiz** (15 §2) | İşimi açmak | Günün ağırlığı burada; büyük kart |
| 3b | · **AI uygulamaları** | AI Mail · AI Calendar · AI Files · AI Contacts · AI Identity. AI Calendar ve AI Files herkestedir | Posta, takvim, dosya | Her işin yanında kullanılır; daha derli toplu kart |
| 4 | **Kurum** | Yönetim Merkezi · Entegrasyon Merkezi · Çıktı Merkezi · İletişim Merkezi; düğüm yöneticisine **Sistem Yönetim Paneli** (dış bağlantı işaretiyle) | Yönetmek, bakmak | Seyrek. Her satır yalnız yetkili olana çizilir; işletme büyüklüğüne bakılmaz (12 §2.2) |
| 5 | **Store** | İnce, tek satır: **Store'u aç**. Yanında kurumda olmayan uygulamaların adları (**Edinilebilir**) | Edinmek, istemek | Yönetim işi değildir. Satır Store'u görebilen herkese (07 §4.1), edinilebilir adlar yalnız ticari kapsamı görmeye yetkili kişiye çizilir (Y); reklam dili yok (K DS) |

| Konu | Kural |
|---|---|
| Uygulama sırası | Herkeste aynı başlangıç sırası; kullanıcı sürükleyip değiştirebilir. Kullanıma göre kendiliğinden yer değiştirmez: el alışkanlığı bozulur |
| Durum satırı | Tek gerçek bilgi; bilinmiyorsa boş (K DS). İşlerim'in sayısını tekrarlamaz. Durumu olmayan kartın adı ve simgesi ötekilerle aynı hizada durur |
| Ad | Tam yazar, kesilmez (01 P15); sığmazsa ikinci satıra iner |
| Açık uygulama ve klavye odağı | İki ayrı işarettir. Açık olan kartta **Açık** da yazar |
| Çalışma alanına dön | Simgesi pencereleri anlatır; harf kullanılmaz |
| Boş grup | Başlığıyla birlikte çizilmez |
| Seçince | Uygulama aynı sekmede açılır; Tezgâh'taki işler rafta kalır. `Ctrl` ile tıklama ya da sağ tık › **Yeni sekmede aç** |
| Sağ tık | Aç · Yeni sekmede aç · Sıradan çıkar / geri al |
| Klavye | Ok tuşları, `Enter`, `Esc`. Varsayılan kısayol yok (K DS); uygulama adını `Ctrl K`'ye yazmak daha hızlıdır |
| Kapalı ağ | Yalnız düğümde kurulu uygulamalar; Store satırı çizilmez (K DS) |
| Telefon | Hesap sayfasından açılan tam ekran liste; "Çalışma alanına dön" yoktur |

**Hub'da olmayanlar:** İşlerim, Bildirimler, Hesap (kendi erişimleri var) · Bağlantılarım (Hesap ve Yönetim Merkezi'nden) · şirket seçimi (K) · Tezgâh kutucuğu (P6) · **toplam bekleyen iş**.

**Sade profil:** Tek iş uygulaması olan işletme sahibinin Hub'ında Home, o uygulama, AI Calendar, AI Files ve Store satırı görünür; yetkili olduğu merkezler de Kurum'da durur. Hub'ı hiç açmadan da çalışır (K DS).

---

## 8. AI Asistan

**Soru:** Bunu nasıl anlarım, bunu kime bırakırım? Menü değil, açık kaydın yanında duran yardımcıdır. Hub'da yoktur; Meridian ayrı üründür (karar 1).

### 8.1 Üç biçim, tek çalışma

| Biçim | Ne zaman | Nasıl açılır | Nereye geçer | Kaynak |
|---|---|---|---|---|
| **İpucu** | Kayıtta söylenmeye değer tek şey varsa; ekranda en çok bir tane | Kendiliğinden | "Neden görüyorum?" · **Aç** → panel · Bu tür önerileri kapat | K |
| **Panel** | Açık kayıtla ilgili soru ve kısa iş | Üst çubuk · `Alt M` · SOR satırı · kayıtta "Sor" | **Geniş aç** | K |
| **Geniş çalışma alanı** | Birden çok kayıt, tablo, grafik | Paneldeki "Geniş aç" | **Meridian'da devam et** (Meridian edinilmişse; K3) | K |

Biçim değişince soru, kaynaklar ve taslaklar kaybolmaz (K DS). Tezgâh'ta geniş alan bir penceredir ve rafta durur; tek yüzeyde sayfadır; telefonda bütün biçimler tam ekrandır.

### 8.2 Panelin içi

| Yer | Öğe | İhtiyaç | Neden burada |
|---|---|---|---|
| Baş | Bağlam: açık kayıt ve şirket · **Kaynak ekle** · Seçilen kayıtlar | Neye bakarak yanıtladığını bilmek | Kaynak kullanıcının seçimiyle genişler (K) |
| Baş | Sekme: **Kayıt** · **AI Asistan** | Kaydın ayrıntısını kaybetmeden sormak | Aynı sağ alan paylaşılır (P8) |
| Üst | **Süren işler** (varsa): ilerleme · duraklat · durdur | Paneli kapatıp işe devam etmek | K DS TaskMonitor |
| Gövde | Yanıt, kaynak çipleri; öneri varsa **karar kartı** | Dayanağa tek dokunuşla inmek | Kaynaksız iddia yok (K DS) |
| Alt | Yazım alanı; altında kimin adına ve hangi sınırla: "Yalnız incele · gönderme" | Sınırı görmek ve değiştirmek | Kısıt iş bitene dek görünür (K DS) |

**Sohbet arşivi yoktur, süreklilik vardır.** AI Asistan ikinci bir Meridian değildir; ama konuşma ve süren iş kaybolmaz.

| İhtiyaç | Karşılığı |
|---|---|
| Paneli kapatıp açmak | Aynı kayıtta, yetkim sürüyorsa konuşma kaldığı yerden devam eder |
| Başka kayda geçmek | Her kaydın konuşması ayrıdır; öncekine dönünce yerindedir |
| Saklamak, araştırmak | Meridian (edinilmişse) |
| Yapılmış işlemin kanıtı | Kaydın geçmişi, İşlem Zinciri |
| Süren ajan işi | Süren işler; kararım gerekiyorsa İşlerim |
| Kurumsal müşteri değiştirmek | Önceki müşterinin hiçbir bağlamı taşınmaz |

Konuşmanın ne kadar süre korunacağı kaynakta yok (**B**).

### 8.3 Ajana verilen iş nerede görünür?

| Durum | Yeri | Kaynak |
|---|---|---|
| Çalışıyor | Panel › Süren işler; Tezgâh'ta iş rafı | K DS |
| Kararımı bekliyor | **İşlerim** › Onayımda ya da Bana atanan | K |
| Ajandan bekliyorum | **İşlerim** › Beklediklerim | K |
| Benim adıma açtığı talep bağımsız onay bekliyor | **İşlerim** › Beklediklerim; kendi onay listeme düşmez | K |
| Bitti | Bir kez bildirim; sonuç kayıtta | K DS |

### 8.4 Profile göre rolü ve görünmediği yerler

| Sade | Standart | Yoğun |
|---|---|---|
| Rehber: boş panelde üç gerçek iş önerisi (ürünün iş hedeflerinden) | Açık kayda göre öneri | Görev devri; süren işler üstte |

Kullanılabilir ve izinli model yoksa düğme, ipucu ve SOR satırı hiç çizilmez (K, S9). POS kasasında varsayılan kapalıdır (K DS). Kapalıyken bütün ürünler eksiksiz çalışır (K).

---

## 9. Tezgâh (çalışma ortamı)

Tezgâh Hub'da kutucuk değildir, menüsü de yoktur (P6): **rayı açan ürün getirir** (ERP belgesi §4). Bu bölüm yalnız ortamın kendisini yazar.

| Bölge | İçerik | Sahibi |
|---|---|---|
| Üst çubuk | Bölüm 1 | Ortak |
| Ray ve alan panelleri | Ürünün gezinmesi | ERP ya da MRP |
| Zemin | Ürünün kokpiti (`ANA`); pencere yokken görünür (K DS 04) | Ürün |
| Pencereler | Kayıtlar, listeler, **başka uygulamaların kayıtları** (U5) | Pencerenin kendi uygulaması |
| Sağ panel | Kayıt · AI Asistan (P8) | Etkin pencere |
| İş rafı | Açık pencereler, taslaklar, arka plan işleri | Tezgâh |

### 9.1 İki ürün aynı Tezgâh'ta (S6)

| Olay | Davranış |
|---|---|
| ERP açıkken Hub'dan MRP seçilir | Ürün kimliği ve ray MRP'nin olur; ERP pencereleri rafta ve yerinde kalır |
| MRP rayındayken bir ERP penceresine geçilir | Ray **değişmez**; pencere başlığı "ERP · Mobilya A.Ş." yazar |
| CRM fırsatı pencere olarak açılır | Ray değişmez. CRM'in kendi gezinmesi gerekiyorsa pencerede **CRM'de aç** (tek yüzeye geçer) |
| Ürün logosuna dokunulur | Rayı görünen ürünün kokpiti; pencereler rafa iner, kapanmaz (K PR) |

**Hangi işlem hangi bağlamı kullanır?**

| İşlem | Bağlam |
|---|---|
| Gezinme rayı | Seçili ürün |
| Raydan başlatılan yeni iş | Seçili ürün ve çalışma şirketi |
| Açık kayda uygulanan işlem | Kaydın sahibi uygulama ve şirketi |
| AI Asistan'a kayıtla ilgili istek | Etkin pencere ve kaydın şirketi |

### 9.2 Pencere

| Yer | Öğe | Kaynak |
|---|---|---|
| Başlık | Uygulama · kayıt · kaydın şirketi · kaydedilmedi işareti (kehribar nokta **ve** sözcük). Kaydın şirketi çalışma şirketinden farklıysa kısa kod yerine **açık adı** yazar | K |
| Başlık sağı | Küçült · Büyüt · Kapat | K |
| Başlık menüsü (sağ tık) | Sola / sağa hizala · Yan yana döşe · Izgara · Yeni sekmede aç · Kapat · Ötekileri kapat | K PR / Ö |
| Kaydedilmemiş belgeyi kapatmak | Sorar: Taslak olarak sakla · Değişikliği bırak · Vazgeç | K ilke, Ö metin |

**Aynı kayıt ikinci kez açılmaz, öne gelir; "Yeni …" her zaman yeni penceredir** (K). Sade profilde yeni kayıt mevcut pencerenin yerine açılır, önceki rafa iner (ERP belgesi §1).

### 9.3 İş rafı

| Öğe | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| Açık pencereler | Yarım işe dönmek | `Alt 1…9`; boş komut alanı | Gezinmeden bağımsız (K DS) |
| Taslaklar | Kapattığım yarım belge | Belgeler › Taslaklar | Yarım iş kaybolmaz |
| Arka plan işleri ve süren ajan işleri | İlerleme, durdurma | Bittiğinde bildirim | Süren iş haber değildir |
| Sağ uç: Yan yana · Izgara · Tümünü küçült · Düzenler (yoğun) | Yerleşim | Kısayol | Rafta iş başlatılmaz (K DS) |

Raf boşsa görünmez. "Yalnız bu cihazda" duran taslak böyle yazar; başka cihazda vaat edilmez (K).

### 9.4 Kısayollar

| Kısayol | İşlev | Kaynak |
|---|---|---|
| `Alt 1…9` | Raftaki n'inci pencere | K |
| `F6` · `Shift F6` | Sonraki · önceki pencere | K PR |
| `Alt Shift ←` / `→` | Sola · sağa hizala | K PR |
| `Alt Shift ↑` / `↓` | Büyüt · küçült | K PR |
| `Alt Shift Y` · `Alt Shift G` | Yan yana · ızgara | K PR |
| `Alt Shift W` | Pencereyi kapat (`Ctrl W` tarayıcınındır) | K PR |

Hepsi prototipte öneridir; kullanıcı testiyle kesinleşir.

**Telefonda Tezgâh yoktur** (K). Tablette tek yüzeye iner; pencereler rafa sıralanır (K DS 04). Masaüstünde açık bırakılan ve sunucuya kaydedilmiş taslak telefonda **yarım iş** olarak ürünün başlangıcında görünür (K / Ö).

### 9.5 Tek yüzeyde yarım iş

İş rafı yalnız Tezgâh'tadır. Tek yüzeyli üründe yarım kalan taslak iki yerde bulunur: ürünün başlangıcında en üstteki **Yarım kalanlar** satırı ve boş komut alanı (`Ctrl K`). Yalnız o kişinin **hâlâ erişebildiği** taslaklar görünür. Sunucuda duran taslak ile "yalnız bu cihazda" duran ayrı yazar (9.3). Yarım iş yoksa satır çizilmez. Telefonda aynı satır kullanılır. Kaydetmeden ayrılırken 9.2'deki soru sorulur.

---

## 10. Hesap

### 10.1 Hesap menüsü (avatar)

Yalnız kişisel olan burada durur (A1). Sıra her üründe aynıdır.

| Sıra | Satır | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|---|
| 1 | Kimlik: ad, adres, hesap türü (kişisel / kurumun yönettiği) · kurumun adı ve **paket simgesi** (M; standart ERP serisinde) | Hangi hesapla girdiğimi bilmek | — | K DS |
| 2 | **Çalışma şirketini değiştir** | Başka şirkete geçmek | Üst çubuk çipi; `cs` | K. Birden çok şirket varsa |
| 3 | **Müşteri değiştir** | Öteki kurumsal müşterime geçmek | — | Yalnız iki müşteride üyeyse; Login'e götürür (bölüm 4) |
| 4 | **Rebirth Hesabı** | Güvenlik, cihaz, izin, üyelik | Komut | K; sayfayı açar |
| 5 | Görünüm: tema · yoğunluk · dil · **yazı boyutu · hareketi azalt · yüksek kontrast** (M; işletim sisteminin ayarı kendiliğinden uygulanır) | Ekranı kendime göre ayarlamak | Komut | K DS. Tema hesapta ve uygulamada; yoğunluk uygulama ve cihaz türüne göre |
| 6 | Bildirimler · **Yokluğumda** | Ne zaman, nereden haber alacağım; ben yokken kim bakacak | Bildirim katmanı | A1 · M (5.2) |
| 7 | Kısayollar | Tuşları görmek, değiştirmek | `?`; Tezgâh'ta `F1` (K PR) | K DS |
| 8 | **Yardım ve destek:** Bu ekran için yardım · Yenilikler · Destek iste · Geri bildirim (M) | Şimdi nasıl yaparım? | AI Asistan | K DS. Yönetici kurumun açık destek taleplerini de burada izler. Destek isteği ekran görüntüsü, iş kaydı ya da günlük **kendiliğinden göndermez** |
| 9 | Oturumu kapat | Paylaşılan bilgisayardan çıkmak | Hesap › Cihazlar | K. Yarım iş varsa önce söyler |

Uygulama ayarı burada **yoktur** (A2). Kullanım profili (sade, standart, yoğun) ürüne özgüdür ve ürününde kalır (ERP: Tümü › Çalışma düzenim).

### 10.2 Rebirth Hesabı sayfası

Tek yüzey, solda gezinme. Kendi adresi vardır.

| Öğe | İhtiyaç | Diğer yollar | Kaynak |
|---|---|---|---|
| **Genel bakış** | Hesabım güvende mi; bekleyen davet var mı | — | Ö |
| **Profil** | Ad, fotoğraf, iletişim | — | K; alanlar Ö |
| **Güvenlik** | Giriş yöntemleri, kurtarma, ek doğrulama · **Son etkinlik** (M): girişler ve yöntem değişiklikleri; satırda **Bunu ben yapmadım** yalnız ilgili oturumu kapatır ve doğrulamayı yeniler | Güvenlik bildirimi | K |
| **Cihazlar ve oturumlar** | Ofiste açık kalan oturumu kapatmak. Kurumun **neyi gördüğü** burada yazar: yönetilen hesapta bütün oturumlar, kişisel hesapta yalnız kendi kapsamı | Güvenlik bildirimi doğrudan ilgili oturuma açılır | K |
| **Şirketlerim** | Üyelikler, davetler; yöneticisi olduğum şirketin Yönetim Merkezi bağlantısı. **Üyelikten ayrıl** (M; yalnız kişisel hesapta): açık işler devir akışına düşer, son yönetici ayrılamaz, şirket verisi kişiye geçmez | Davet e-postası | K |
| **Kişisel izinler** | Uygulamalara ve ajanlara kendi adıma verdiğim izinler; geri almak | AI Asistan'da kimin adına satırı | K `hub.md` |
| **Kişisel bağlantılarım** | Kendi bulut depolama, posta hesabım | — | K; Bağlantılarım'ın kişisel bölümünü açar |
| **Bağlı hesaplar** | İki hesabımı bağlamak, bağı kaldırmak | — | K |
| **Gizlilik ve verilerim** | Kişisel verimin dökümünü, düzeltilmesini ya da silinmesini istemek · **Hesabımı askıya al · Kapat** (M) | Ayrılırken; bildirim | K `kisi-ve-kurulus.md`; yalnız bağlı üyeliklerimi kapsar. Kurumun yönettiği hesapta kapatma kapalıdır ve nedeni yazar; **veri talebi hakkı yine açıktır** |
| **Tercihler** (en altta) | Açılış ekranı (S2) · tema, dil, saat dilimi · kısayollar · bildirimler (**KontrolSoft tanıtım iletileri** ayrı ve kapalı gelir, M) · arama geçmişi | Hesap menüsü | A1 |

| Durum | Fark (K) |
|---|---|
| Kurumun yönettiği hesap | Kurumun belirlediği alanlar kilitli görünür, kimin yönettiği yazar |
| Şirket, adresimin alan adını doğruladı (M) | Kişiye sorulur: **Kurum yönetimini kabul et · Adresimi değiştir**. Seçene kadar hesap kişiseldir; hiçbir hesap habersiz yönetilen olmaz, kişisel veri şirkete geçmez |
| Kapalı ağ | Yerel hesap; bulut hesabı, bağlı hesap ve dış bağlantı bölümleri çizilmez |
| AI Identity | Ayrı uygulamadır; Güvenlik'te yalnız bağlantı. Hesaba girmek kasayı açmaz |

**Telefon:** Avatar tam sayfa açılır: üstte ortak erişimler (bölüm 2), altta menü satırları. Hassas adımlar (parola, oturum kapatma) yeniden doğrulama ister.

---

## 11. Home

**Soru:** Bugün bütün uygulamalarımda ne var? Kişisel başlangıçtır; zorunlu ara ekran değildir (K).

**Kip:** Tek yüzey, rahat yoğunluk. **Sol gezinmesi yoktur:** tek sayfadır; menü eklemek Home'u ikinci bir Hub yapar.

### 11.1 Yerleşim

| Sıra | Bölüm | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|---|
| 1 | Selam · görüntüleme kapsamı · **Düzenle** | Kimin özetine bakıyorum | Üst çubuk çipi | Kartların kapsamı baştan belli olsun | K |
| 2 | **Kesinti etkisi** (yalnız varsa) | Bekleyen faturalarım hangileri | Bildirim | Zorunlu sistem uyarısıdır; kart değildir, kaldırılamaz ve taşınamaz | K / Ö |
| 3 | **İş hedefleri** (yalnız tamamlanmamışsa) | İlk ne yapacağım | Ürünün başlangıcı | Ürünlerin hedefleri; ilerleme tek kayıt (T2a) | Kural |
| 4 | **Bekleyen işlerim** | Benden ne bekleniyor | Üst çubuk İşlerim | Onayımda ve Bana atanan; ilk beş, sonra "Tümü". Hazır gelir, **kaldırılabilir**; İşlerim üst çubukta zaten vardır | K |
| 4a | **Kaldığım yerler** (M) | Yarım işim ve son açtığım kayıtlar | Boş komut alanı; iş rafı | Önce yarım işler. Hazır gelir, kaldırılabilir; sade profilde dört kart sınırına sayılır | M |
| 4b | **Bugün** (M) | Toplantı ve randevularım | Rebirth AI Calendar | Ortak takvimi okur (15 §1) | M |
| 4c | **Duyuru** (yalnız varsa) | Şirketim ne duyurdu | Bildirimler | Süresi dolunca kalkar (6.1) | M |
| 4d | **Favoriler** (favori varsa, isteğe bağlı) | Sık baktığım kayıt | Arama | 01 P19 | M |
| 5 | **Uygulama kartları** | Satış, kritik talep, bugünkü görev, tahsilat hatırlatmaları, son dosyalar | Uygulamanın kendisi | Kullanıcının seçimi | K |
| 6 | **Uygulamalarım** | Sık açtığım uygulama | Hub | Hazır gelmez, isteyen ekler: Hub zaten bunu yapar | K |

**Home karar verdirmez** (K): "Onayla" düğmesi yoktur; satır karar kartını açar. Benim talebim "Bekleyen işlerim"de değil, **Onay beklediklerim** kartındadır (K görsel).

### 11.2 Profile göre

| | Sade | Standart | Yoğun |
|---|---|---|---|
| Hazır gelen | İş hedefleri · Bekleyen işlerim · Kaldığım yerler · para özeti (ERP varsa). Hedefler bitince yerine Bugün gelir | Role göre kartlar | Çok şirketli özet · sistem etkisi |
| Kart sayısı | En çok dört | Kullanıcının seçimi | Kullanıcının seçimi |

### 11.3 Kart

| Yer | Davranış |
|---|---|
| Karta dokunmak | Uygulama **aynı süzgeçle** açılır: üç talep görüyorsam o üç talep (K) |
| Çok şirketli kart | Toplam ve şirket payı; şirket satırı o şirketin kayıtlarını açar, çalışma şirketi değişmez (K). Toplam kısmiyse **hangi şirketleri ve dönemi kapsadığı** yazar (K); göremediğim kaydın sayısı ya da tutarı bundan çıkarılamaz |
| Kart menüsü (`⋯` ve sağ tık) | Aç · Kapsamı ve süzgeci değiştir · Boyut · Kaldır |
| Erişim kalktıysa | Kart adını ve içeriğini göstermez: "Bu kart artık kullanılamıyor · Kaldır" (Y) |
| Düzenle | Kart kataloğu; sürükle ya da klavyeyle taşı; "Hazır düzene dön" |
| Listeden kart (M) | Kayıtlı görünümde **Home'a ekle**: sayı ya da ilk beş satır. Kart erişim vermez; yetki değişince içeriği de değişir |
| Telefon | Kartlar tek sütunda, aynı sırada |

Kart kataloğu yalnız erişebildiğim uygulamaların kartlarını gösterir; kart eklemek erişim vermez (K).

### 11.4 Yollar

**Giriş:** Hub'ın ilk satırı · komutta `ho` · `G H` (S3) · açılış ekranı. **Çıkış:** kart, satır, Hub. Tezgâh'tan Home'a geçince pencereler kapanmaz; dönüş Hub › **Çalışma alanına dön** (E4).

---

## 12. Ortak kısayollar (toplu)

| Kısayol | İşlev | Durum |
|---|---|---|
| `Ctrl K` · yazı alanı dışında `/` | Arama ve komut | K. `/` CMS editöründe "bölüm ekle"dir; yalnız editörün içinde |
| `Alt M` | AI Asistan | K DS öneri; S4 |
| `G H` | Home | E4; S3 sınırıyla |
| `G W` | İşlerim | Ortak (E5) |
| `Alt N` | Ürünün ana "Yeni"si; her ürün belgesinde yazar | Ortak; öneri |
| `Alt P` | Kayıtta ve listede **Çıktı al** | Ortak; 12 §14 |
| `G A` | Ürünün başlangıcı | Ortak (E5) |
| `Esc` | En üstteki katmanı kapatır, veri kaybettirmez | K |
| `Ctrl Enter` | Birincil eylem; zorunlu kararı atlamaz | E5 |
| `?` · Tezgâh'ta `F1` | Kısayol listesi | E5 · K PR |

`H`, `W` ve `A` bütün ürünlerde ayrılmış harftir; ürünler `G` sonrasında başka harf seçer (CRM'in `T` ve `F`'si uyumlu). Bildirimler ve Hub için varsayılan tuş yoktur (K DS).

**Hiçbiri doğrulanmış değildir.** `Alt N` ve `Alt M` dahil bütün tuşlar Tur 8'de kâğıt üzerinde denetlendi (13 §3); gerçek klavye, tarayıcı ve işletim sisteminde prototiple birlikte sınanacak.

---

## 13. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü; kullanıcı testi değildir.

| Kullanıcı | Senaryo | Yol | Sonuç |
|---|---|---|---|
| İlk kez kullanan işletme sahibi | Giriş yapıp ilk teklifini hazırlamak | Login → tek uygulaması ERP → ERP başlangıcı (S2) → iş hedefi | Tamamlanır; Home, Hub ve şirket seçimiyle karşılaşmaz. |
| Deneyimli operasyon çalışanı | Gün içinde 30 iş kapatıp Tezgâh'a dönmek | `Ctrl K` `is` → `↑ ↓` `Enter` → karar → sıradaki iş → Hub'a dokunmadan `Alt 1` | Hızlı. **Bulgu:** `G H` burada çalışmıyor (S3) |
| Kurumsal yönetici | Üç şirketin onaylarını görüp birini toplu karara bağlamak | İşlerim › şirket süzgeci → seçim → Birlikte incele | Ulaşılır; farklı şirketler aynı kararda birleşmez. Yetki yönetimi Hub › Yönetim Merkezi |
| Yapay zekâya iş devreden | "Gecikenleri bul, yanıtları hazırla ama gönderme" | `Alt M` → istek → paneli kapat → İşlerim › Bana atanan → incele | Menü bilmeden tamamlanır; "gönderme" sınırı iş boyunca görünür |

## 14. En sık işlemler (R2)

Hepsi **varsayım**; kullanım verisiyle doğrulanacak.

| # | İşlem | En erişilebilir yeri |
|---|---|---|
| 1 | Kayıt ya da ekran bulmak | `Ctrl K` · telefonda Ara |
| 2 | Yarım işe dönmek | İş rafı · `Alt 1…9` · telefonda ürünün başlangıcı |
| 3 | Onay vermek | İşlerim › Onayımda · kaynak kayıttaki aynı kart |
| 4 | Atanan işi açmak | İşlerim › Bana atanan · Home kartı |
| 5 | Uygulama değiştirmek | Hub · `Ctrl K` ve uygulama adı |
| 6 | Bildirimden kayda gitmek | Bildirimler · cihaz bildirimi |
| 7 | Açık kayıt hakkında soru sormak | `Alt M` · kayıtta "Sor" |
| 8 | Çalışma şirketini değiştirmek | Üst çubuk çipi · hesap menüsü |

## 15. Değerlendirme sonucu (ChatGPT, 21 Aralık)

| Konu | Sonuç |
|---|---|
| S1 · Bekleyenler | Kabul. Yetkim dahilindeki kuyruk + **Bana atanan** süzgeci; süzgeç erişim vermez |
| S2 · Açılış ekranı | Öneri destekleniyor; sayım kişiye göre. Claude'un eki: uygulaması olmayan yönetici Yönetim Merkezi'nde açılır; ilk sonuç tercih olarak saklanır. **Onaylandı** (Mustafa, 21 Aralık) |
| S3 · `G H` | Kabul. Harf yazmanın süzme olduğu yerde çalışmaz; kısa kod yeterli |
| S6 · Tek Tezgâh | Kabul; dört bağlam ayrıldı (bölüm 9.1) |
| İşlerim sayısı | Beklediklerim hariç; aynı iş bir kez |
| Sağ tık ve kaydırmayla onay | Yok; karar kartını açabilir |
| Bekleyen işlerim kartı | **Düzeltildi:** kaldırılabilir |
| AI Asistan geçmişi | Arşiv yok, süreklilik var (bölüm 8.2) |
| Erişimi kalkan bildirim | **Düzeltildi:** satır kalkar. Aynı ilke Home kartına da uygulandı |
| Şirket bağlamı | **Düzeltildi:** her işlem kaydın şirketinde (bölüm 4) |
| Kısayollar | Kâğıt denetimi bitti (13 §3); gerçek cihaz sınaması prototipte |
| Telefon uygulaması (S10) | Tek uygulama (Mustafa, 23 Aralık) |

## 16. Bu belgenin başka belgelere etkisi

Kurallar (Sürüm 1.1) ve ERP belgesine işlendi. Katalog sayfalarına 23 Aralık'ta işlendi. Design Lab sonraki turu bekliyor.

| Belge | Değişiklik | Dayanak |
|---|---|---|
| Kurallar P5a, U3, Y, İ | Açılış ekranı; kaydın şirketi; erişim kaybında iz bırakmama; kuyrukta yetki | S2, S8, bölüm 6, S1 |
| Kurallar E4 | `G H`'nin Tezgâh sınırı ve `ho` kodu | S3 |
| Kurallar E5 | `Ctrl Alt` birleşimlerinin kullanılmaması; `H` `W` `A` ayrılmış harf | S5, bölüm 12 |
| Kurallar P6 | İki ürünlü Tezgâh | S6 |
| ERP §9 | `Ctrl Alt N` → `Alt N` | S5 |
| Companies (işlendi, 23 Aralık) | Bekleyenler tanımı: `sozluk.md`, `tezgah.md`, `islerim.md`, `deneyim.md`, README, `readme_for_agents.md`, `kisa-tanitim.md` · `bildirim.md` "İşlemler" → "Onaylar" · `ai-contacts.md` kişisel sözün İşlerim'den açılması yalnız WORK görevine bağlıysa (`islerim.md` ile uyum) | S1, S7 |
| Design Lab (sonraki tur; şimdi yazılmaz) | Notification kapsam sorusu ve erişimi kalkan satır · "gizlenmez, pasif durur" ilkesi · `Alt M` | S4, S8, S9 |
