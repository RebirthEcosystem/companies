# Yönetim ailesi gezinmesi · Taslak 3

Taslak 3 (23 Aralık): Güvenlik'in içi yazıldı; Store'da faturalar ve deneme isteği, bağlantıda hesap değiştirme, lisans dökümü ve bildirimleri işlendi. **M** 23 Aralık'ta onaylanan yeni davranıştır.

Taslak 2.1: Tur 8 çapraz denetimi (hazır rolün kapsamı, Store'un telefon adı, göndermeler).

Taslak 2: ChatGPT'nin 21 Aralık değerlendirmesi işlendi (bölüm 12). Fiyatı görme yetkisi (§4.1) ve düğümler arası tahsis (§6.1) Mustafa tarafından onaylandı (21 Aralık).

23 Aralık 2026 · Tur 2. Çalışma belgesi; bu klasör dışında hiçbir depoya aktarılmaz. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.7'ye ve [ortak ekranlara](06-ortak-ekranlar.md) dayanır; onlarda yazılan burada yinelenmez.

**Kapsam:** Yönetim Merkezi · Store · Bağlantılarım · Lisans Merkezi (yalnız müşteri yetkilisi görünümü; KontrolSoft ve iş ortağı görünümü 12 §11'de).

**Kaynaklar:** Companies `yonetim.md`, `store.md`, `baglantilarim.md`, `lisans-sistemi.md`, `lisans-denetimi.md`, `merkez-paneli.md`, `uygulama-yasam-dongusu.md`, `sozluk.md`; Design Lab 1.2 DS 03 ve prototipin yönetim matrisi (**PR**). **K** kaynakta yazılı · **Ö** öneri · **B** belirsiz. Kaynağı yazılmamış satır **Ö**'dür.

---

## 0. Altı soru, altı sahip

Bu ailenin bütün gezinmesi tek ayrıma dayanır: her sorunun **tek** ekranı vardır.

| Soru | Nerede yanıtlanır | Kim | Orada yapılamayan |
|---|---|---|---|
| **Ticari edinim:** Ne alabiliriz, kaça? | **Store** | Satın alma yetkilisi; öteki çalışan talep eder | Kişiye hak vermek |
| **Lisans hakkı:** Neye hakkımız var, dayanağı ne, hangi düğüme ayrıldı? | **Lisans Merkezi** | Müşteri yetkilisi | Satın almak, kişiye atamak |
| **Kişiye atama:** Bu hakkı kim kullanacak? | **Yönetim Merkezi** › Lisanslar ve Abonelikler, kişi kartı | Şirket yöneticisi | Hakkı artırmak |
| **Kurumsal yönetim:** Kim, nerede, hangi işlemi yapabilir? | **Yönetim Merkezi** | Şirket yöneticisi; görev verilen yöneticiler | İş kayıtlarını okumak |
| **Bağlantı sahipliği:** Hangi hesap bağlı, kimin, kim kullanıyor? | **Bağlantılarım** | Kişisel bağlantıda kişi; şirket bağlantısında yetkili yönetici | Kayıtlı anahtarı görmek |
| **Teknik yönetim:** Düğüm çalışıyor mu, güncel mi, yedekli mi? | **Sistem Yönetim Paneli (Node Admin)** | Düğüm yöneticisi | Şirket belgelerini açmak |

**Sözcük kuralı:** Hak düğüme **tahsis edilir**, kişiye **atanır** (K `lisans-sistemi.md`, `lisans-denetimi.md`). Menüde ve düğmede ikisi karıştırılmaz.

### 0.1 "Neden yapamıyorum?" nereye götürür?

Engel nerede görünürse görünsün, bağlantı doğrudan çözecek ekrana ve ilgili kişiye gider (K `lisans-denetimi.md`).

| Eksik olan | Yetkiliyse açılan | Yetkili değilse |
|---|---|---|
| Kurumun ürün ya da yetenek hakkı | Store'da ilgili ürün | "Satın alma yetkilisinden iste" |
| Kurumda hak var, **bu düğüme tahsis edilmemiş** (yalnız birden çok düğümü olan kurumda, T1) | Lisans Merkezi › Düğümler | "Müşteri yetkilisinden iste" |
| Düğümde boş kullanıcı hakkı kalmamış | Yönetim Merkezi › atamalar; kurumda da boş yoksa Store | "Satın alma yetkilisinden iste" |
| Kişiye uygulama atanmamış | Yönetim Merkezi'nde kişinin kartı | "Şirket yöneticisinden iste" |
| İşlem izni | Erişim Gezgini, o kişi ve o işlem seçili | "Şirket yöneticisinden iste" |
| Görev ayrılığı (kendi talebim) | — | Kimin onaylayacağı yazar; istenecek bir şey yoktur |
| Bağlantı kesik ya da yetkisi bitmiş | Bağlantılarım'da o bağlantı | Bağlantının sorumlusu yazar |

Sıra yukarıdan aşağıdır: **kurumda boş hak varken Store önerilmez**, gereksiz alım olmaz. Birden çok eksik varsa hepsi birlikte listelenir (K). **Görev ayrılığı eksik yetki gibi gösterilmez.**

## 1. Kaynaklardaki çelişkiler

| # | Çelişki | Bu belgede |
|---|---|---|
| Y1 | `store.md` "Yönetici **Kişiler ve Erişim** bölümünde…"; `yonetim.md` bölümün adını **Kullanıcılar ve Yetkiler** diye veriyor | **Kullanıcılar ve Yetkiler** |
| Y2 | Store'daki **Uygulamalarım** kurumun edindikleri, Hub'daki **Uygulamalarım** (06 §7) kişinin kullanabildikleri. Aynı ad, iki anlam | Store'da **Edindiklerimiz**: Store uygulamanın yanında eklenti, bağlantı, şablon ve hizmet de sunar. Üç ad, üç ihtiyaç: Hub › Uygulamalarım (benim kullandıklarım) · Store › Edindiklerimiz (kurumun aldıkları) · Yönetim › Uygulamalar (kim kullanıyor, etkin mi) |
| Y3 | Haklar üç yerde görünüyor: Store › Lisanslarım, Yönetim › Lisanslar ve Abonelikler, Lisans Merkezi | Üçü de kalır (K: "Lisans Merkezi hakkın kaynağıdır…"), ama her biri **tek soruyu** yanıtlar ve ötekine bağlantı verir (bölüm 0) |
| Y4 | `merkez-paneli.md` Lisans Merkezi'nde **İşlerim** diyor; `sozluk.md` **Lisans işleri** | **Lisans işleri** |
| Y5 | `yonetim.md` metninde on, görselinde sekiz bölüm var (Lisanslar ve Yapılandırma görselde yok; "Ajanlar" kısaltılmış) | Metin esas: on bölüm, tam adlarıyla |
| Y6 | Yeni satın alma talebini alan kişi `store.md` ve `uygulama-yasam-dongusu.md`'de "Çatı'daki ticari yetkili", `lisans-denetimi.md`'de "satın alma yetkilisi" | **Satın alma yetkilisi** (müşterinin kendi çalışanı). "Çatı" sözcüğü müşteri ekranında geçmez |
| Y7 | Lisans Merkezi davetle ve zorunlu iki adımlı doğrulamayla açılıyor; ortak oturumla aynı oturum mu, yazılı değil | **Ortak kimlik, ayrı yetki** (öneri). Kişi Rebirth Hesabı ile girer, ikinci hesap açmaz. Üyelik davetle oluşur, iki adımlı doğrulama zorunlu kalır, hassas işlemde yeniden sorulur. Yönetim Merkezi'nde yönetici olmak Lisans Merkezi'nde yetki vermez. Ayrı adres kalabilir |

---

## 2. Ortak davranış

| Konu | Yönetim Merkezi | Store | Bağlantılarım | Lisans Merkezi |
|---|---|---|---|---|
| Kip | Tek yüzey, solda gezinme; Tezgâh'ta pencere | Tek yüzey, solda gezinme | Tek yüzey, liste + ayrıntı | Tek yüzey, solda gezinme |
| Hub'da | Evet, "Kurum" bölümünde; yalnız yönetim yetkisi olana | Evet, kendi satırında (06 §7) | Hayır | Hayır |
| Nereden açılır | Hub · Erişim Gezgini bağlantıları · Hesap › Şirketlerim · komut | Hub · "Satın alma yetkilisinden iste" · aramadaki Edinilebilir | Hesap (kişisel) · Yönetim Merkezi › Bağlantılar (şirket) · komut | Store ve Yönetim Merkezi'ndeki "Hakkın kaynağını gör" · kendi adresi |
| Çalışma bağlamı | **Çalışma şirketi.** Şirket ağacında birden çok şirkete ait öğe "Ortak" yazar | Kurum (müşteri) | Kişi ya da şirket; başlıkta yazar | Kurum |
| Kapalı ağda | Tam | **Çizilmez** (K DS) | Dış bağlantı bölümleri çizilmez | Çizilmez; hak düğümün imzalı belgesinden okunur (K) |
| AI Asistan | Açıklar, prova hazırlar | Karşılaştırır | Etkiyi açıklar | Yalnız açıklar |

**AI Asistan'ın ortak sınırı (K):** Yetki veremez, satın alamaz, hak hareketi oluşturamaz, kayıtlı anahtarı okuyamaz. Taslak ve prova hazırlar; uygulayan insandır.

**Bu dört ekranda "Ayarlar" satırı yoktur.** Yönetim Merkezi'nin kendisi ayar ekranıdır; A7'nin istisnasıdır. Kişisel tercih Hesap'tadır (A1).

---

## 3. Yönetim Merkezi

**Soru:** Hangi şirkette, kim, nerede, hangi işlemi yapabilir? (K)

### 3.1 Profiller

| | Sade | Standart | Yoğun |
|---|---|---|---|
| Kim | İlk çalışanını davet eden işletme sahibi | Şube ya da şirket yöneticisi | BT yöneticisi, çok şirketli kurum, denetçi |
| Gezinme | Genel bakış · Kullanıcılar ve Yetkiler · Uygulamalar · Bağlantılar · Güvenlik | + Organizasyon · Lisanslar ve Abonelikler · Yapay zekâ ve Ajanlar | + Yapılandırma · Denetim |
| Genel bakış | Hedefler: **İlk çalışma arkadaşımı davet et · İki adımlı doğrulamayı aç** (T2a) | Bekleyenler | Şirket bazında bekleyenler |
| Yetki verme | Hazır rol seçilir ("Satış", "Depo", "Muhasebe") ve **provada görünür**. Kapsam kendiliğinden "bütün şirket" olmaz: tek şube varsa o yazılır, birden çok şube varsa sorulur. Profil deneyimi belirler, güvenlik kapsamını değil | Rol + şube | Rol, grup, kapsam, süre, görev ayrılığı |

Gizlenen bölüm aramada çıkar (T1); profil yetki değildir. Görev verilmiş yönetici yalnız yetkili olduğu bölümleri görür (Y).

### 3.2 Sol gezinme

On bölüm üç grupta durur; grup adları tıklanmaz.

| Grup | Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|---|
| — | **Genel bakış** | Bugün ilgilenmem gerekenler: davet, biten vekâlet, boş hak, incelenecek erişim, bekleyen erişim istekleri, doğrulaması eksik kişi sayısı · **Bağlantı profili özeti** (profil ve bu profilde sunulmayan özellikler; menüde çizilmeyenin tek açıklaması, 01 K8a) | Merkez logosu; İşlerim (bana atanan incelemeler) | Başlangıç (P5) | K |
| Kişi ve yetki | **Organizasyon** | Şirket, işletme, şube, birim, depo, tesis, mali dönem, **çalışma saatleri ve tatil günleri** (tek kayıt, Ö; ortak takvim ve Destek Masası buradan okur). Görünüm: **Şema** (M) | HR'da nakil; Yapılandırma | Yetkinin kapsamı buradan gelir | K |
| Kişi ve yetki | **Kullanıcılar ve Yetkiler** | Davet, rol, kapsam, ayrılış | Kişi kartı; uyarıdaki bağlantı; komut | Merkezin asıl işi | K |
| Kişi ve yetki | **Yapay zekâ ve Ajanlar** | Hangi ajan neyi okur, neyi önerir, nerede durur; hizmet kimlikleri; **Dış istemciler** (K `rebirth-ai.md`): Rebirth'e erişen dış asistan ve uygulamalar, API anahtarları; izin, son erişim, geri al. Varsayılan salt okunurdur. **Modeller ve kullanım**: açık modeller, bütçe, harcanan kredi | AI Asistan'daki "kimin adına" satırı | Ajan da yetkilidir; insanın yanında durur | K |
| Uygulama ve hak | **Uygulamalar** | Şirkette hangisi etkin, kim kullanıyor; devre dışı bırakmak | Store › Edindiklerimiz | Kullanımı yönetmek; edinmek Store'da | K |
| Uygulama ve hak | **Lisanslar ve Abonelikler** | Paketin adı ve simgesi (M; şirket adının yanında ve hesap menüsünde de çizilir, dış yüzlerde ve çıktılarda çizilmez) · kaç boş hak var, kime atandı, ne zaman yenilenir | Kişi kartı; Store | Atama buradadır | K |
| Uygulama ve hak | **Bağlantılar** | Şirketin bağlı hesapları | Komut; uygulamadaki kesik bağlantı uyarısı | Bağlantılarım'ı **şirket kapsamında** açar; ikinci liste değildir | K |
| Kural ve kayıt | **Güvenlik** (§3.3.1) | Doğrulama koşulu, riskler, alan adları, yönetici erişimini kurtarma | Genel bakıştaki uyarı | Şirketin kuralı; kişinin güvenliği Hesap'ta | K |
| Kural ve kayıt | **Yapılandırma** | Ortak tanımlar, varsayılanlar, politikalar; **Formlar · Ek alanlar · Etiketler** (17); saklama kuralları; **Dış bağlantı izinleri** (ikisi de kapalı gelir, K): bulut uygulamalarını aramaya katmak · denetim özetini dışarıda tutmak | Uygulama ayarlarındaki bağlantı | Birden çok uygulamanın paylaştığı tanım | K |
| Kural ve kayıt | **Denetim** | Kim, ne zaman, neyi değiştirdi. Görünüm: **Girişler** (M): başarısız giriş, yeni cihaz, kilitlenme; kişisel hesapta yalnız bu şirketin kapsamı | Kişi ve rol kartındaki Geçmiş | Kanıt; salt okunur | K |

### 3.3 Kullanıcılar ve Yetkiler'in sekmeleri

| Sekme | İhtiyaç | Not |
|---|---|---|
| **Kullanıcılar** (görünümler: etkin · davet bekleyen · askıda · ayrılan · **doğrulaması eksik** · **uzun süredir girmeyen** (M)) | Kişiyi bulmak | Görünüm satır değildir (G4). Hesap kendiliğinden kapanmaz, kişi puanlanmaz |
| **Roller ve gruplar** | İzin paketini düzenlemek | Kaydetmeden önce prova (K) |
| **Vekâletler** | İzinli yöneticinin yerine geçeni belirlemek | Kapsam ve bitiş tarihi zorunlu (K). Kişinin **Yokluğumda** ile seçtiği vekil de buradadır (06 §5.2) |
| **Dış taraflar** | Bayi çalışanı, dış teknisyen, mali müşavir | B2B, WORK, Servis, LMS, C2C ve HR'ın **tek** dış erişim ekranı (K) |
| **Erişim Gezgini** | "Bu kişi neyi yapabilir?" ve "Bunu kim yapabilir?" | İki yön, üstte iki düğme (K). Uyarıdan gelen kişi ve işlem seçili açılır |
| **Devirler** | Ayrılanın sorumlusuz kalan işleri. HR'da çıkış tarihi kesinleşince **Ayrılışı başlat** görevi tarihi dolu olarak buraya düşer | Bana atananlar İşlerim'e düşer (K) |

**Veri talebi yetkilisi** bu sekmeleri görmez; işi Kişi ve kuruluşlar'daki **Veri talepleri** görünümündedir, İşlerim'den de açılır (K).

#### 3.3.1 Güvenlik'in bölümleri

| Bölüm | İçerik | Kaynak |
|---|---|---|
| **Doğrulama koşulları** | Kimden hangi doğrulama istenir. Güvenli oturum süresi ve erişimi hemen durdurma her kurulumda vardır | K |
| **Riskler** | İncelenecek erişimler | K |
| **Alan adları** | Şirketin alan adını doğrulamak, yönetilen hesapları görmek. O adresle açılmış kişisel hesap kendiliğinden yönetilen olmaz; kişiye sorulur (06 §10.2) | K `cekirdek.md` |
| **Kurumsal giriş** (yalnız kullanan kurumda) | Kurumun kendi kimlik sağlayıcısı (Microsoft, Google…). Sağlayıcı erişilemezse **yerel kurtarma girişi** açık kalır | M |
| **İzin verilen sağlayıcılar** | Şirket bağlantılarında kullanılabilecek sağlayıcılar; varsayılan serbest, kişisel alana uygulanmaz | M |
| **Yönetici kurtarma** | Yönetici kilitlenirse | K |

### 3.4 Sağ panel ve açılırlar

| Yer | İçerik |
|---|---|
| Sağ panel | Seçili kişi: roller, kapsam, uygulamalar, oturumlar, son değişiklik. İkinci sekme AI Asistan (P8) |
| Listede **Yeni ▾** | Kişi davet et · **Hesapsız çalışan** (K; istasyonda çalışan usta) · Dış taraf ekle · Rol · Grup · Vekâlet |
| Organizasyon › **Ekle ▾** | Şirket (kapasite aşılırsa ticari onay, K) · İşletme · Şube · Birim · Depo · Tesis |

### 3.5 Kayıt eylemleri

| Kayıt | Birincil | Dönüşümler | Daha fazla |
|---|---|---|---|
| Kişi | **Yetkileri düzenle** → Prova → Uygula | Uygulama ata · Vekâlet ver | Erişim Gezgini'nde aç · **Kart ve PIN** (hesapsız çalışanda birincil) · **Ayrılışı başlat** · **Erişimi hemen durdur** · Geçmiş |
| Davet | Yeniden gönder | Rolü değiştir | İptal et |
| Rol, grup | Düzenle → Prova → Uygula | Kopyala | Kullananları gör · Arşivle |
| Birim | Taşı → Prova → Uygula | Yönetici ata (tarihli) | Geçmiş |
| Ajan, hizmet kimliği | Sınırları düzenle | Sorumlu ata | **Durdur** · İşlem Zinciri'nde gör |
| Uygulama | Kişi ata | — | Devre dışı bırak → etki haritası · Store'da aç |

- **Prova her yetki değişikliğinin zorunlu adımıdır:** kazanılan ve kaybedilen izinler kaydetmeden önce görünür (K).
- **Ayrılışı başlat ile Erişimi hemen durdur iki ayrı eylemdir** (K). Birincisi planlı devirdir; ikincisi acildir, tek adımda etki listesini gösterir ve teyit ister. İkisi de işten çıkış oluşturmaz.
- Devre dışı bırak, Kaldır, Aboneliği iptal et ve Verileri sil dört ayrı karardır (K); aynı menüde yan yana durmaz. Kaldırma Node Admin'e, abonelik Store'a götürür.
- Yönetici kendi yetkisini genişletemez (PR); eylem kapalıdır ve kimin yapabileceği yazar.

**Sağ tık:** Kişi satırında Aç · Erişim Gezgini'nde aç · Uygulama ata (atamaz; kapsam ve etki **provasını** açar) · Rolü kopyala (taslak rol açar). Ayrılış, durdurma ve silme sağ tıkta yoktur.

### 3.6 Telefon

`Genel bakış | Kullanıcılar | + | Ara`

`+`: Kişi davet et · Vekâlet ver. Kişi kartında **Erişimi hemen durdur** vardır: güvenlik olayı masa başını beklemez. Ekran sırayla kişiyi ve şirketi, durdurulacak kapsamı (oturumlar, roller, belirteçler) gösterir, yöneticiden yeniden kimlik doğrulaması ister ve sonucu Denetim'e yazar. Bağlantısız cihazda kesintinin ne zaman gerçekleşeceği ayrıca yazar (K). Rol tasarımı, birim taşıma, politika ve denetim masaüstündedir.

**Sonraya bırakılanlar:** ağ ve konum koşulu · dizin eşitleme · dönemsel erişim incelemesi · kurala göre atama · cihaz envanteri.

---

## 4. Store

**Soru:** Ne alabiliriz, ne işe yarar, nasıl ücretlendirilir? (K)

### 4.1 Kim ne görür?

| | Satın alma yetkilisi | Ticari bilgileri görme yetkisi olan (ör. finans yöneticisi) | Şirket yöneticisi | Öteki çalışan |
|---|---|---|---|---|
| Hub'da Store | Görünür | Görünür | Görünür | Şirket politikası izin veriyorsa |
| Ürün sayfası | Fiyat ve koşullarla | **Fiyat ve koşullarla** | Fiyatsız | Fiyatsız |
| Birincil eylem | **Satın al** | **Satın alma iste** | **Satın alma iste** · hak varsa **Kişiye ata** | **Erişim iste** |

**Fiyatı görmek ile satın almak ayrı yetkilerdir** (Mustafa onayladı, 21 Aralık). Kurum görme yetkisini istediği role verebilir; varsayılan kapalıdır. Yetkisi olmayan fiyatı aramada, raporda, bildirimde, talebin karar kartında ve AI Asistan yanıtında da görmez. Talep iki yoldan birine gider: boş hak varsa şirket yöneticisine, yoksa satın alma yetkilisine (K).

### 4.2 Sol gezinme

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Keşfet** | Uygulama, eklenti, bağlantı, paket ya da hizmet bulmak | Aramadaki Edinilebilir; lisans engeli | Başlangıç; türler sayfada süzgeçtir, menü satırı değildir (G4) | K |
| **Edindiklerimiz** (Y2) | Edindiklerimizi görmek, kurulumu tamamlamak | Yönetim › Uygulamalar | "Zaten var mı?" sorusu satın almadan önce gelir | K |
| **Lisanslarım** | Satın almadan önce boş hak var mı. Bölümler: **Haklar · Kapasite · Bakiyeler** (yapay zekâ kredisi, SMS; düşükse "Ek paket al"; K) | Yönetim › Lisanslar ve Abonelikler | Gereksiz alımı önler. Salt okunur; atama Yönetim'de, dayanak Lisans Merkezi'nde | K |
| **Aboneliklerim** | Yenileme tarihi, yenilemek, iptal. **Ödeme gecikmesi** aşamasıyla yazar: ne zaman ne kapanacak (K; yalnız ticari yetkiliye). Varsa **Rebirth iş ortağının** adı ve iletişimi (M) | Yenileme bildirimi | Ticari dönem Store'un işidir | K |
| **Faturalar ve ödeme** | Rebirth faturaları · ödeme yöntemi · fatura bilgileri | Yenileme bildirimi | Dört ayrı yetki: fiyatı görmek, satın almak, faturayı görmek, ödeme bilgisini değiştirmek | M |
| **Talepler** | İstediğim ne oldu; bekleyen talepler | İşlerim (Beklediklerim, Onayımda) | Talebin geçmişi; karar kartı İşlerim'dekiyle aynıdır | K akış, Ö satır |

### 4.3 Yol ve eylemler

`Ürün sayfası → Paketi karşılaştır → Sipariş özeti → (gerekiyorsa bağımsız onay) → Edinildi`

| Yer | Eylem |
|---|---|
| Ürün sayfası | Satın al ya da İste · Paketleri karşılaştır · Neyle çalışır · **Deneme iste** (M; yalnız deneme verilen üründe) · Zaten sahipsek **Aç** |
| Sipariş özeti | Kurum, ürün, kapasite, dönem ve toplam birlikte; düğme ne olacağını söyler: "5 kullanıcı hakkı satın al". `Ctrl Enter` yalnız son kontrolü açar (E5) |
| Edinildi | **Sıradaki adım tek düğmedir**, türe göre: uygulama → *Kişilere ata* (Yönetim) · bağlantı → *Hesabı bağla* (Bağlantılarım) · şablon → *Çıktı seçeneklerinde gör* · kapasite → *Atamaya dön* |
| Abonelik | Yenile · Kapasite değiştir → sınırı aşacak kaynakların önizlemesi (K) · Aboneliği iptal et (kayıtların okunur ve dışa aktarılır kaldığı yazar, K) |

**Deneme (M) kendiliğinden açılmaz:** talep KontrolSoft'a gider, incelenir, uygun bulunursa açılır (12 §11.3). Durumu Talepler'dedir; açılınca Edindiklerimiz'de "Denemede" ve bitiş tarihi yazar. Bitince habersiz ücret alınmaz.

**Kurulu ama atanmamış uygulama Hub'da görünmez.** Satın alan kişi bunu "olmadı" sanmasın diye Edinildi ekranı atama adımını açıkça söyler.

**Telefon:** `Keşfet | Edindiklerimiz | Talepler | Ara`. Satın alma ve onay yapılabilir; paket karşılaştırma tek sütuna iner. `+` yoktur. **Sağ tık menüsü yoktur:** sık yinelenen kayıt işi değildir. **Sonraya bırakılanlar:** teklif isteme ve indirim kodu · yayıncı paneli · değerlendirme.

---

## 5. Bağlantılarım

**Soru:** Hangi hesap bağlı, kim kullanıyor, kaldırırsam ne durur? (K)

**Tek ekran, iki kapı** (K): Hesap'tan açılınca kişisel, Yönetim Merkezi'nden açılınca şirket kapsamı seçili gelir. Sol gezinmesi yoktur.

| Öğe | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Şirket bağlantıları** · **Kişisel bağlantılarım** sekmeleri | Hesabın sahibini karıştırmamak | Hesap; Yönetim Merkezi | Sahiplik ilk ayrımdır (K). Şirket sekmesi yalnız yetkiliye çizilir |
| Arama · süzgeç: Sorunlu · **Yetkisi yakında bitecek** · Uygulama · Sahip · Kullanılmayan (M) | Yetkisi biten hesabı bulmak | Bildirim | Sorunlu olan üstte; yetkisi bitmeden sorumluya haber gider |
| **Bağlantı ekle** | Yeni hesap bağlamak | Store'da bağlayıcı kurulunca "Hesabı bağla" | Bağlayıcı kurulu değilse Store'daki sayfasını açar |
| Şirket sekmesinde **Kişisel bağlantı kullanan işler** (M) | Ayrılınca duracak akışı önceden görmek | Ayrılış ekranı | Yalnız hangi akışın kime bağlı olduğu yazar; kişisel hesabın adresi ve içeriği yazmaz. Yönetici akışı durdurabilir, bağlantıyı kesemez |

**Bağlantı kartı** (sağda, ayrıntı): sahibi ve bağlayan kişi · kullanan uygulama, ajan ve akışlar, her birinin izni · sağlık · tüketim · son işlemler (K) · **dış hesabın verdiği yetkiler** (M; gerçek erişim, bununla Rebirth izninin kesişimidir). Sır gösterilmez.

| Eylem | Davranış |
|---|---|
| **Yetkiyi yenile** (sorunluyken birincil) | Hesabı yeniden doğrular; bekleyen gönderimleri yinelemez (K) |
| İzinleri düzenle | Uygulama, ajan ya da akış bazında daralt, kaldır |
| Sına | Sonucu yazar; kayıtlı değeri göstermez (K) |
| **Sorumluyu değiştir** (M) | Bağlı hesaba dokunmaz |
| **Başka hesaba geç** (M) | Yeni hesap bağlanır → verdiği kapsam ve etkilenen akışlar görünür → yetkili kişi bağları **yeniden onaylar** → sonra eski bağlantı durur. **Eski izinler yeni hesaba kendiliğinden geçmez** |
| **Durdur · Sürdür** | Bütün kullanımı durdurur, kaydı ve izinleri korur (K) |
| **Kaldır** | Önce etki listesi: hangi işlem duracak. Listedeki uygulama **Başka bağlantıya geçir** ile önce taşınabilir (K). Yalnız bir uygulamanın iznini kaldırmak seçenek olarak önce sunulur (K) |

**Sağ tık:** Aç · Sına · Yetkiyi yenile. Kaldır yoktur. **Telefon:** Hesap'tan açılır; durum görmek ve yetki yenilemek vardır.

**Kuran kişi ile sahip ayrıdır.** Şirket bağlantısı, onu kuran çalışan ayrılınca kaldırılmaz. Dış sağlayıcıdaki izin o kişinin hesabına dayanıyorsa kartta "Ece Kaya'nın hesabına bağlı" yazar ve ayrılışta **yeniden yetkilendirme** istenir. Ayrılış ekranı kişisel ve şirket bağlantılarını ayrı listeler.

**Sınırlar:** Sağlayıcının teknik durumu ve hata ayrıntısı Entegrasyon Merkezi'ndedir (12 §4). Parola kasası AI Identity'dir; bağlantıya kendiliğinden aktarılmaz (K).

---

## 6. Lisans Merkezi · müşteri yetkilisi

**Soru:** Hakkımızın dayanağı ne, hangi dönemde geçerli, hangi düğüme ayrıldı? (K)

Günlük ekran değildir; sözleşme, denetim ve düğüm değişikliğinde açılır. Kendi kurumundan başkasını, KontrolSoft'un ve iş ortağının ekranlarını göremez (K). Kaynak müşteri yetkilisi için yalnız "izler" diyor; düğümler arası tahsis (6.1) onaylı yeni davranıştır. Bu yetki verilmemiş kişide ekran salt okunurdur.

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Genel bakış** | Geçerli haklar, yaklaşan tarihler | Store › Aboneliklerim | Rol seçimine göre açılır | K |
| **Haklar** | Ürün, yetenek, kapasite, tüketim ve her birinin dayanağı (hak defteri); **hak · tahsis · kullanılan · kalan · son ölçüm** (canlıda var). Ölçülmeyen sıfır yazılmaz. **Döküm al** (M; tarihli) | "Hakkın kaynağını gör" | Değiştirilemez kayıt | K |
| **Düğümler** | (Kapalı ağ düğümünün işlemleri de burada, yetkilinin internete bağlı başka cihazından yürür; düğümün kendisinde bu ekran açılmaz.) Hangi hak hangi düğümde; belge güncel mi · **Yeni düğüm kaydet** (kayıt kodu) · **Çevrimdışı belge**: kapalı ağ düğümünün istek dosyası işlenir, imzalı belge iner (ikisi canlıda var) · kapalı ağda **Güncelleme paketini indir** (M) | Node Admin (teknik yüz) | Tahsis burada, işletim Node Admin'de | K |
| **Sözleşmeler** | Taraflar, dönem, destek seviyesi | — | Destek seviyesi yalnız sözleşmededir | K |
| **Lisans işleri** (Y4) | İş ortağının açtığı talep ne durumda | Store › Talepler | İşlerim'le karışmaz | K |

Belgeye, koda ya da pakete ulaşmak kurmak, kanal değiştirmek ya da hak imzalamak demek değildir; dosya internete bağlı başka cihazdan taşınabilir.

**Bildirimler (M):** hak bitişi, kapasite sınırı, yarım kalan aktarım ve bekleyen talep için e-posta; kişi türleri seçer, hak bitişi kapatılamaz. Rebirth'ün çalışmasına bağlı değildir.

Birincil eylem **Ek hak iste**'dir ve Store'a ya da iş ortağına götürür (K). Birden çok görevi olan kişi hangi kurum ve rolle çalıştığını girişte seçer (K); üst çubukta rolü yazar. Telefonda okunur; alt çubuğu yoktur, bölümler tek sayfada açılır.

### 6.1 Düğümler arasında tahsis (Mustafa onayladı, 21 Aralık)

Yalnız birden çok düğümü olan kurumda ve bu yetki kişiye **ayrıca** verilmişse görünür. Örnek: 40 hakkın 30'u A'da, 10'u B'de; 20 ve 20 yapılır. Toplam 40 kalır.

| Adım | Ekranda |
|---|---|
| 1 · **Tahsisi değiştir** (Düğümler'de) | Düğümler yan yana: tahsis, kullanılan, taşınabilir. Toplam sabit yazar |
| 2 · Etkiyi gör | Kullanılanın altına inilemez; sözleşme kısıtı varsa nedeni yazar |
| 3 · Teyit et | Yeniden kimlik doğrulaması; hareket hak defterine yazılır |
| 4 · **Önce kaynak düğüm azalır** | "A'nın yeni belgesi bekleniyor". Aynı hak iki yerde sayılmaz |
| 5 · Kaynağın azaldığı **doğrulanır** | A yeni hakkı uyguluyor ve eski belgeye dönemiyor. Belgenin yayımlanması yetmez |
| 6 · Sonra hedef düğüm artar | B'nin belgesi yayımlanır. Belgeleri lisans sistemi imzalar |

**Yoldaki hak ayrı yazar:** "A 20 · yolda 10 · B 10 · toplam 40". Yoldaki kapasite kullanılamaz ve başka tahsise konu olamaz. Yarım kalan aktarım hangi adımda beklediğini gösterir; Genel bakışta da görünür.

Kaynak düğüm yeni belgeyi doğrulayamıyorsa (kapalı ağ, uzun kesinti) eylem **Tahsis iste**'ye döner. Müşteri hak üretemez, belge yayımlayamaz; ajan yalnız taslak hazırlar.

---

## 7. Bir işin dört ekrandan geçişi

**"Beşinci satışçıma ERP lazım":**

| Adım | Ekran | Dönüş |
|---|---|---|
| 1 · Kişiyi davet eder, ERP atamak ister | Yönetim Merkezi | — |
| 2 · Boş hak yok: "Satın alma yetkilisinden iste" ya da yetkiliyse "Store'da aç" | Yönetim Merkezi → Store | Taslak davet bekler, kaybolmaz |
| 3 · Bir kullanıcı hakkı satın alır | Store | **Atamaya dön** |
| 4 · Atar, rol ve şube seçer, provayı görür, uygular | Yönetim Merkezi | Kişi kartı |

Kişi dört ekrandan hangisine gideceğini bilmek zorunda değildir: her adımın düğmesi sonrakini açar, **iş başladığı yerde biter** (U4).

## 8. Kısayollar

| Kısayol | İşlev |
|---|---|
| `Ctrl K` · kişi adı | Yönetim Merkezi'ndeyken kişinin yönetim kartı; Enter açar |
| `Alt N` | Yönetim'de **Kişi davet et**; Bağlantılarım'da **Bağlantı ekle** |
| `Ctrl Enter` | Provayı ya da son kontrolü açar; atlamaz |

Store ve Lisans Merkezi'nin kendine özgü kısayolu yoktur. Kısa kodlar: `ym` Yönetim Merkezi · `eg` Erişim Gezgini · `bg` Bağlantılarım. Denetim: 13 §3.

## 9. AI Asistan

| İstek | Davranış |
|---|---|
| "Deniz neden iskontoyu onaylayamıyor?" | Kaynağı ve engeli gösterir; Erişim Gezgini'ni seçili açar. Görev ayrılığıysa yetki genişletmeyi **önermez** |
| "Yeni depocu için Ali'nin yetkilerinin aynısını hazırla" | Taslak ve prova; uygulayan yöneticidir |
| "Kaç boş ERP hakkımız var?" | Sayı ve kaynağı |
| "Kargo bağlantısını kaldırırsam ne olur?" | Etki listesi |
| "Beş kullanıcı daha al" | Sipariş özetini hazırlar; satın almaz |

## 10. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü.

| Kullanıcı | Senaryo | Sonuç |
|---|---|---|
| İlk kez kullanan işletme sahibi | İlk çalışanını davet etmek | Hazır rol ve görünen kapsamla üç adım; birden çok şubesi varsa kapsam sorulur (§3.1). **Risk:** boş hak yoksa Store'a geçer; dönüş çalışmazsa yarıda kalır (bölüm 7) |
| Deneyimli yönetici | Haftada 20 erişim sorusu | Uyarıdan Erişim Gezgini'ne kişi ve işlem seçili gelir; yeniden arama yok |
| Kurumsal yönetici | Ayrılan çalışanın erişimini kapatıp işini devretmek | Acil durdurma ile planlı devir ayrı; bütün uygulamalar tek ayrılış ekranında |
| Yapay zekâya iş devreden | "Muhasebeyi Finans altına taşı, ne değişir?" | Prova gelir; uygulama insanda |

## 11. En sık işlemler (R2)

Hepsi **varsayım**.

| # | İşlem | En erişilebilir yeri |
|---|---|---|
| 1 | Kişi davet etmek ve uygulama atamak | Yönetim › `Alt N` · telefonda `+` |
| 2 | "Neden yapamıyor?" sorusunu yanıtlamak | Uyarıdaki bağlantı · `eg` |
| 3 | Rol ya da şube değiştirmek | Kişi kartı |
| 4 | Vekâlet vermek | Kullanıcılar ve Yetkiler › Vekâletler · telefonda `+` |
| 5 | Ayrılanın erişimini kapatmak | Kişi kartı |
| 6 | Bağlantının yetkisini yenilemek | Bildirimden bağlantı kartı |
| 7 | Ek kullanıcı hakkı almak | Atama ekranındaki "Store'da aç" |

## 12. Değerlendirme sonucu (ChatGPT, 21 Aralık)

| Konu | Sonuç |
|---|---|
| Y2 · Store'daki ad | **Edindiklerimiz** |
| On bölüm, üç grup | Korunur. Lisanslar ve Abonelikler sekmeye inmez: kapasite yalnız uygulama değildir |
| Telefonda Erişimi hemen durdur | Kalır; beş koşulla (§3.6) |
| Fiyat görünürlüğü | Ayrı yetki. **Onaylandı** (Mustafa, 21 Aralık) |
| Düğümler arası tahsis | Kontrollü izin (§6.1). Claude'un eki: önce kaynak azalır, sonra hedef artar. ChatGPT'nin eki: kaynağın azaldığı doğrulanır, yoldaki hak kilitlidir. **Onaylandı** (Mustafa, 21 Aralık) |
| Y7 · Lisans Merkezi oturumu | Ortak kimlik, ayrı yetki |
| Eklenenler | Düğüme tahsis engeli (§0.1) · bağlantıyı kuran ile sahip ayrımı (§5) · hazır rolde kapsam (§3.1) |

## 13. Katalog sayfalarına sonra işlenecekler

**İşlendi (23 Aralık).** Bu listedeki maddeler katalog sayfalarına aktarıldı.

- `store.md`: "Kişiler ve Erişim" → "Kullanıcılar ve Yetkiler" (Y1); "Uygulamalarım" → kabul edilen ad (Y2).
- `merkez-paneli.md`: Lisans Merkezi'nde "İşlerim" → "Lisans işleri" (Y4).
- `yonetim-genel.svg`: bölüm adları metinle eşitlenir (Y5).
- `store.md`, `uygulama-yasam-dongusu.md`: "Çatı'daki ticari yetkili" → "satın alma yetkilisi" (Y6).
