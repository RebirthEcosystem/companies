# AI uygulamaları · Ekleme istekleri ve tasarım notları · Taslak 2

22 Aralık 2026 · Tur 6. Çalışma belgesi; bu klasör dışında hiçbir depoya ya da tasarıma aktarılmaz. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.4'e dayanır.

**Kapsam:** [AI Mail](#mail) · [AI Contacts](#contacts) · [AI Identity](#identity) için **ekleme istekleri**; [AI Drive](#drive) için **tasarım notları**.

> **Bu belge ötekilerden farklıdır (Mustafa'nın yönü, kural P11).** Bu uygulamaların kendi şablonu var ve bitmek üzereler; **henüz hiçbiri bitmedi**. Baştan şablon değiştirmeleri istenmez, yalnız eklenmesini istediklerimiz yazılır. AI Drive ayrı durumdadır: Tezgâh dışında çalışacak tasarımı henüz yapılmadı, bu yüzden ona not düşülür.

**Taslak 2'de ne değişti?** Taslak 1 gerçek ekranlar görülmeden yazılmıştı. Mustafa'nın gönderdiği ekranlar ve tasarımlar incelendi; zaten çözülmüş istekler çıkarıldı, kalanların yeri gerçek ekrana göre yazıldı.

---

## 1. Nasıl okunur?

### 1.1 Ürünler bugün nerede?

| Ürün | Durum (22 Aralık) | Eklemeler nereye işlenir? |
|---|---|---|
| **AI Mail** | Çalışan sürüm (logosunda **Mail Command** yazıyor) eski tasarımda. [Yeni tasarım](https://claude.ai/artifact/CUdhSTFad4z27LEpRuUT5e) 25 ekran; henüz çalışan sürüme geçirilmedi | **Yalnız yeni tasarıma.** Eski arayüze ekleme yapılmaz; aynı iş iki kez çıkmasın |
| **AI Contacts** | [Tur 3 prototipi](https://claude.ai/artifact/NwbdhirBR5SYJ21st738ti), telefon ve masaüstü | Prototipin sonraki turuna. V1 kapsamı dışındakiler "Sonra" |
| **AI Identity** | Laboratuvar sürümü 0.34.0 | Uygulamanın kendisine |
| **AI Drive** | Tezgâh içinde çalışan arayüz var; Companies'teki tarife uyan bağımsız uygulama tasarlanmadı | Yapılacak tasarıma (bölüm 6) |

İncelenen: AI Mail'de Komuta merkezi, Gelen kutusu, Okuma ve zincir, Yeni ileti, Brifing, Ayarlar, Tüm ekranlar ve Mobil yazma ekranlarının kaynağı, ötekilerin adı. AI Contacts'ta kaynağın kart, yeni kişi, düzen ve yönetim bölümleri. AI Identity'de ekranlar çalıştırılarak. AI Drive'da Tezgâh ekranı ve prototip kodu.

### 1.2 Dört kural

1. Her istek **eklemedir**; var olanı yerinden oynatmaz.
2. Ürün aynı işi başka yolla yapıyorsa istek **karşılanmıştır**.
3. "Nereye" sütunu öneridir; tasarımcı daha uygun yer seçebilir.
4. Şablonu bozmadan yapılamıyorsa **yapılmaz**, nedeni buraya yazılır.

**Gerekli:** yoksa güvenlik açığı oluşur ya da uygulama ekosistemden kopuk kalır. **Faydalı:** elle yapılan bir işi kaldırır. **Sonra:** ilk sürümden sonra.

### 1.3 Dokunulmayacaklar

Yerleşim ve bölmeler · menü sırası · renk, tema, yazı · telefon alt çubuğu · kısayollar · ana ekran. Dört yuva, Tezgâh, sol gezinme düzeni ve profil önerisi kuralları bu ürünler için geçerli değildir.

---

## 2. Ortak istekler

| # | İstek | AI Mail | AI Contacts | AI Identity | Öncelik |
|---|---|---|---|---|---|
| O1 | **Ekosisteme çıkış:** Uygulamalar (Hub), Bildirimler, Rebirth Hesabı | Yok. Üst çubuğun sonu; Komuta merkezinde "Tüm yetkileri dondur"dan sonra | Yok. Masaüstünde "Yeni kişi"den sonra; telefonda **Yönetim** listesinin ilk satırı | Yok. Kilit düğmesinin yanı ya da alttaki hesap alanı | Gerekli |
| O2 | **Geldiğin kayda dön:** "‹ T-826 teklifi" | Kapsam çubuğunun başı | Kartın üstü; telefonda geri okunun yanı | Ekmek kırıntısının başı | Gerekli |
| O3 | **Doğrudan bağlantı:** belirli bir kaydı açan adres; yetki açılışta denetlenir | İleti, yeni ileti | Kişi, kurum | Yalnız izin isteği (I3); **kasa kaydı için bağlantı yok** | Gerekli |
| O4 | **Şirketsiz tam çalışma:** şirketi olmayanda şirket ve ERP öğesi çizilmez | "Kapsam" yalnız hesapları listeler | Kişisel alanla zaten çalışıyor | Kişisel alanla zaten çalışıyor | Gerekli |
| O5 | `Ctrl K` içinde **Home** ve **İşlerim** satırları | "Tüm ekranlar" listesindeki **Komutlar** grubu | Arama sonuçlarındaki eylemler | Hızlı erişimdeki **Sayfalar** grubunun sonu | Faydalı |

**Ortak AI Asistan düğmesi istenmez.** AI Mail'in ajan merkezi, AI Contacts'ın dış asistan bağlantıları kendi yolunu kurmuş; ikinci asistan karışıklık yaratır.

Design Lab'in `mail.html` örneği O1'i üst çubukta zaten çiziyor; AI Mail aynı parçayı alabilir. Örnekteki "Meridian" düğmesinin adı artık AI Asistan'dır ve alınmaz.

---

<a id="mail"></a>

## 3. AI Mail

**Korunacak özgün yanlar:** Kapsam, Sabitlenenler, Takip, Sistem grupları ve sabitlenebilen menü · Komuta merkezindeki karar kartları · taslak rafı · kontrol şeridi · yetki haritası ve seviyeler · Bana Sor · kanıt ve katman etiketleri · Arapça yerleşim.

**Zaten çözülmüş, istenmiyor:** gönderen hesabın tahmin edilmemesi · yanlış hesaptan yanıtta kritik onay · iki adımlı gönderim · bayat kanıtla onay verilememesi · banka bilgisi değişikliğinde ajanın taslak önermemesi · benzer alan adı uyarısı · açılış ekranı seçimi · komut listesi.

| # | İstek | Nereye (yeni tasarım) | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| M1 | **İşe dönüştür ▾**: Sipariş taslağı · Fırsat · Destek talebi · Dosyayı kaydet · WORK görevi. Hedefte yetkili kesinleştirir | Gelen kutusunda ve zincirde, Yanıtla · Tümünü yanıtla · İlet sırasının sonu | Companies'in ana senaryosu; tasarımda henüz yok | Gerekli | K |
| M2 | **Bundan doğan kayıt**: "Sipariş taslağı · aç" | Okuma panelinde ekin durduğu satır | Aynı ileti iki kez siparişe dönmesin | Gerekli | Ö |
| M3 | Dışarıdan **yeni ileti**: alıcı, konu, bağlı kayıt dolu gelir; **gönderen yine seçilir** | Yeni ileti ekranı, olduğu gibi | ERP, CRM ve AI Contacts kartındaki "E-posta" düğmesi buraya gelir | Gerekli | Ö |
| M4 | Gönderen hesabın şirketi, gelinen kaydın şirketi değilse **kritik şerit** | Var olan "Bu zincir ATL hesabına geldi" şeridinin aynısı: "Bu teklif Mobilya A.Ş.'nin" | Aynı koruma, dışarıdan gelen ileti için | Gerekli | K kural |
| M5 | Bağlam kartında **Kişi kartını aç** ve, yetki varsa, **Faturayı aç** | Zincirdeki "Bağlam" kartının Kişi ve Fatura satırları | Bilgi orada, yolu yok | Faydalı | K |
| M6 | **WORK görevine bağla** | Yanıt takibinde "Takibi kapat"ın yanı | Yalnız bağlanan söz İşlerim'de görünür (K) | Faydalı | K |
| M7 | Büyük dosyada **Drive bağlantısı olarak ekle** | "48 MB · sınır aşıldı" satırında Kaldır'ın yanı | Tasarımda sınır dosya başına 2 MB; kullanıcının başka yolu kalmıyor | Faydalı | Ö |
| M8 | Ekte **gizli sayfa ya da eski liste** uyarısı | Kontrol şeridindeki "2 ek" yazısı | Dosya Kâhyası'nın bulgusu (K) | Faydalı | K |
| M9 | Kurumsal hesapta **kurumun belirlediği** ayar kilidi | Ayarlar'da var olan kilit simgesi; "Kurumunuz belirledi" | Tasarım "Tek sahip" modelinde: bütün ayarlar sahibin. Şirket kutusunda bazı kararlar şirketindir | Faydalı | K ilke; yer Ö |

**M1'in kapalı olduğu yer:** Benzer alan adı ya da banka bilgisi değişikliği işaretli iletide **İşe dönüştür** çalışmaz, nedenini yazar.
**Karar kartları İşlerim'e taşınmaz.** Komuta merkezindeki kararlar postanın kendi işidir. İşlerim'e yalnız başkasının atadığı inceleme ve WORK'e bağlı söz düşer (K).

**Ad farkı (tasarım değişmez, katalog sonra uyarlanır):** Companies "Karar Masası", "Söz Defteri", "Dijital Envanter", "Posta güvenliği" diyor; tasarımda karşılıkları **Komuta merkezi**, **Yanıt takibi**, **Üyelik ve bülten**, **Güvenlik merkezi**. Hangi adın kalacağı Mustafa'nın kararıdır.

---

<a id="contacts"></a>

## 4. AI Contacts

**Korunacak özgün yanlar:** telefonda altta arama kutusu ve üç sekme (Kişiler, Düzen, Yönetim) · harf şeridi · masaüstünde boyutlanan üç bölme · alan seçici · İlişki hafızası paneli · Düzen'deki risk sırası ve bağımsız teyit · dört ayrı kaynak işlemi · asistan yetki kartı.

**Zaten çözülmüş, istenmiyor:** asistanın alan bazında yetkisi ve kesilmesi · kurumsal kaynağın ayrılınca kaldırılması · üyesi olunmayan alanın hiç görünmemesi · silmeden önce kapsamın gösterilmesi · kritik değişiklikte bağımsız teyit · çevrimdışı kayıt.

| # | İstek | Nereye (prototip) | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| C1 | Dışarıdan **kişiyi aç** ve **kişi seç** (seçip geri dön) | Var olan kart ve arama | ERP, CRM, AI Mail ve Dosya Talep Odası muhatap seçer | Gerekli | K kısmen |
| C2 | Not yazarken **nereye kaydedildiği**: "Atlas Yapı alanına kaydedilir · kurumun verisi" | Not kutusunda Kaydet'in solu | Kartta alan etiketi var, not yazarken yok. Kurumsal not şirkette kalır (K) | Gerekli | K |
| C3 | **E-posta** düğmesi AI Mail'in yeni iletisini açar (M3); AI Mail yoksa cihazın uygulaması | Var olan düğme | İki uygulamanın doğal buluşma yeri | Faydalı | Ö |
| C4 | Kurulumda "Rebirth kimliğin" → **Rebirth Hesabın** | Kurulum 1. adım; yalnız metin | Giriş hesabının ortak adı; "Identity" ile karışıyor | Faydalı | K sözlük |
| C5 | Dışarıdan **numara ya da adresle bul** | Ekran değil, davranış | Destek Masası'nda arayanı tanımak; yalnız kurum alanında arar | Sonra | Ö |
| C6 | Kurum alanındaki kişide **CRM'de aç · Cari kartı aç · Destek talepleri** | "Kaynak ve işlemler" kutusu | Prototip cari bilgisini V1 dışında tutuyor; bu karar korunur | Sonra | K |
| C7 | Bakiye gösterilirse çevrimdışında **Bağlantı gerekli** | C6 ile birlikte | Boş alan sıfır sanılmasın | Sonra | K |

**Sınır:** C1 ve C5 öteki uygulamalara **kişisel** alandan sonuç vermez; "böyle biri var" da demez (K, Y).

**Birlikte bakılacak bir fark:** Companies aynı kişiyi **tek kart, birden çok ilişki** olarak anlatıyor. Prototip alan başına **ayrı kayıt** tutup bunları bağlıyor ("iki kayıt bağlı olur ama birleşmez"). Prototipin yolu sahiplik açısından daha güvenlidir. Şablon değişikliği istenmez; kartta bağlı kayıtlar arasında geçiş görünürse iki anlatım aynı sonuca varır. (Ö)

---

<a id="identity"></a>

## 5. AI Identity

**Korunacak özgün yanlar:** liste ve ayrıntı kartı · alan seçici · kilit düğmesi · kodun süre sayacı · Identity Graph ve erişim provası · telefon alt çubuğu (Genel, Hesaplar, Kodlar, Güvenlik, Graph).

**Zaten çözülmüş, istenmiyor:** `Ctrl K` hızlı erişim · "Sırlar arama dizinine girmez" · Hub, HR, WORK, Meridian ve Rebirth AI için izinli bağlayıcı kataloğu.

| # | İstek | Nereye | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| I1 | O1 çıkışı **kasa kilitliyken de** çalışır; kasayı açmaz | Kilit düğmesinin yanı | Oturum ile kasa ayrıdır (K) | Gerekli | K |
| I2 | Ekosistem araması ve AI Asistan **kasadaki hiçbir kaydın adını** göstermez; "AI Identity'de ara" sunar | Öteki uygulamaların araması | Hangi sitelere üye olunduğu da özel bilgidir | Gerekli | Ö; var olan ilkenin devamı |
| I3 | **Ajan izin isteği** kartı: hangi ajan, hangi hesap, hangi işlem, ne kadar süre. *İzin ver · Reddet* | Dışarıdan açılan tek kart | Meridian ve öteki ajanlar buraya gelir | Gerekli | K |
| I4 | Bildirimde **sır ve hesap adı yok**: "Kasanızda incelenecek bir konu var" | Bildirim Merkezi'ne giden metin | Kilit ekranında görünür | Gerekli | K |
| I5 | Kurumsal kasada **şirket adı**; ayrılan çalışanda "yenilenecek parolalar" | Alan seçici; güvenlik listesi | Yönetim Merkezi'nin iş devrine bağlanır | Faydalı | K |
| I6 | Türkçe arayüzde Türkçe bölüm adları | Yalnız metin; sıra değişmez | "Migration Intelligence", "Recovery Center" gibi adlar Türkçe menüde İngilizce | Faydalı | Ö |
| I7 | Laboratuvar bölümleri son kullanıcıda görünmez | "Uzman modülleri": Release Integrity, Üretim ve Kabul Merkezi, Deneyim ve kabul, Service & Operations | Kullanıcının işi değil | Faydalı | Ö |

**Sınır:** Hiçbir uygulama parolayı ya da kodu **okuyamaz**; giriş yaptırır ve sonucu alır (K).

---

<a id="drive"></a>

## 6. AI Drive · Tasarım notları

Bağımsız AI Drive tasarlanırken kullanılacak notlardır. Tezgâh'taki **Dosyalar ve medya** penceresi kalır; iki yüz aynı dosyaları, aynı adları ve aynı sırayı kullanır.

### 6.1 Tezgâh'tan aynen taşınacaklar

| Parça | Neden |
|---|---|
| Sol gruplar: Gelenler, Son kullanılanlar, Tüm dosyalar, Benimle paylaşılanlar · **Kitaplıklar** · **İş** · **Yaşam döngüsü** | Kullanıcı iki yerde ayrı düzen öğrenmesin |
| Geri, ileri, üst klasör; yazılabilir adres; yıldız | Dosya gezgini alışkanlığı |
| Beş görünüm, süzgeçler, "Alt klasörler" kutusu | Medya ve belge farklı bakılır |
| Sağ panelin sırası: önizleme · kimlik · erişim · eylemler · **Sürümler** · **kullanım** · hukuki koruma | "Güvenle değiştirebilir miyim?" sorusunun yanıtı bu sırada |
| `F2` ad değiştir · `Ctrl X/C/V` · `Alt ↑` · `Delete` · `Shift F10` · sürükle, `Ctrl` ile kopyala | Bilgisayardaki alışkanlık |
| Seçim kipi: "Bu dosyayı kullan" | Bütün uygulamaların dosya seçicisi; Drive Hizmeti'nin parçasıdır |

### 6.2 Dışarıda farklı olacaklar

| Konu | Not |
|---|---|
| Kabuk | Tek yüzey; pencere, ray ve `DM·1` numarası yok. Üst çubukta O1 vardır |
| İlk açılış | Şirketsiz kullanıcı yalnız **Kişisel alanım**'ı görür. Hedefler: *İlk dosyamı yükle · Bir klasör paylaş · Bir şeyi içeriğinden bul* |
| Kitaplıklar | Şirketi olanda şirket adıyla gruplanır; yükleme yapılan yerin şirketi başlıkta yazar |
| **İş** grubu | Eksik dayanaklar ve Toplu görsel eşleme yalnız ERP yeteneği ve yetkisi varsa çizilir |
| Arama | Klasör içi arama yerinde kalır. Üst çubuktaki arama **içeriğe** bakar ve sonuçta sayfayı ya da çizimin yerini gösterir (K) |
| İki klasör yan yana | Tezgâh'ta ikinci pencere var; burada **Yanda aç** (Ö) |
| Telefon | `Son kullanılan · Dosyalar · + · Paylaşılan · Ara`; `+`: Fotoğraf çek · Belge tara · Dosya yükle. Eşleme ve dayanak işleri masaüstündedir (Ö) |
| Dosya Kâhyası | Sağ panelin sekmesi; kapatılınca gezgin tam çalışır (K) |

### 6.3 Companies'te olup prototipte olmayanlar nereye?

| Yetenek (K) | Yeri |
|---|---|
| Dosya Kâhyası'nın dosyalama önerileri | **Gelenler**; seçilenler birlikte incelenir |
| Etki önizlemesi | "Yeni sürüm yükle" akışının son adımı; kullanım yoksa açılmaz |
| Dosya Soy Ağacı | Sağ panelde Sürümler'in altında **Türetilenler** |
| Zaman Çizgisi | Adres çubuğunun sonunda tarih seçici: "15 Kasım'daki hâli" (salt okunur, üstte şerit) |
| Belge karşılaştırma | İki dosya seçilince eylem çubuğunda **Karşılaştır** |
| Güncellik radarı | **İş** grubunda *Güncelliğini yitirenler* |
| Dosya Talep Odası | Sol listede Benimle paylaşılanlar'ın altında **Talep odaları** |
| Akıllı koleksiyon | Kitaplıklar'ın altında **Koleksiyonlar**; dosya yerinde kalır |
| Kişisel dosyanın şirkete geçişi | Seçim kipinin ve taşımanın son adımı: **Şirkete devret · Kurumsal kopya · Geçici referans** |
| Paylaşmadan önce alıcının göreceği hâl | "Paylaş…" penceresinin ikinci adımı |
| Saklama yeri (bulut, hibrit, yerel) | Kitaplık ayarı; satırda küçük simge |

### 6.4 Çizilecek ekranlar

Gezgin (dolu, boş, kişisel) · Dosya ayrıntısı · Seçim kipi · Gelenler ve öneriler · Yeni sürüm ve etki önizlemesi · Zaman Çizgisi · Karşılaştırma · Paylaş · Talep odası (sahibi ve yükleyen dış kişi) · Arama sonucu · Çöp ve hukuki koruma · Ayarlar · Telefonda gezgin ve önizleme.

### 6.5 Kararlaştırılacak ad

Companies **Kullanım defteri**, prototip **Kullanım haritası** diyor. Öneri: ikisinde de **Kullanım defteri**.

**Sınır:** Saklama süresi, imha ve hukuki koruma Drive Hizmeti'nindir; AI Drive gösterir. Hiçbir uygulama dosya eklemek için AI Drive edinmeyi istemez (K).

---

## 7. İşaretleme listesi

Her satıra **Yapılır · Sonra · Uymaz (nedeni)** yazılır. "Uymaz" geçerli bir yanıttır.

| Ürün | Gerekli | Faydalı | Sonra |
|---|---|---|---|
| Üçü | O1 · O2 · O3 · O4 | O5 | — |
| AI Mail | M1 · M2 · M3 · M4 | M5 · M6 · M7 · M8 · M9 | — |
| AI Contacts | C1 · C2 | C3 · C4 | C5 · C6 · C7 |
| AI Identity | I1 · I2 · I3 · I4 | I5 · I6 · I7 | — |

O2 ve O3 öteki uygulamalar çalışmaya başlayınca anlam kazanır; tasarımda yeri ayrılır, bağlanması sonra yapılabilir.

## 8. Öteki ürünler bu dördünü nasıl çağırır?

**Uygulama edinilmemişse** sağ sütun geçerlidir; düğme bozuk ya da boş kalmaz.

| Öteki ekrandaki düğme | Açılan | Uygulama yoksa |
|---|---|---|
| E-posta yaz | AI Mail yeni ileti (M3) | İletişim Merkezi'nin gönderim penceresi; o da yoksa cihazın e-posta uygulaması |
| Kişiyi aç | AI Contacts kartı (C1) | Ortak Kişi ve Kuruluş kartı |
| Dosya ekle | Ortak seçim kipi | Aynısı; Drive Hizmeti'ndedir |
| AI Drive'da aç | AI Drive, aynı klasör | Tezgâh'ta Dosyalar ve medya; o da yoksa düğme çizilmez |
| Ajan bu hesabı kullansın | AI Identity izin kartı (I3) | Yalnız resmî API bağlantısı: Bağlantılarım |

## 9. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü.

| Kullanıcı | Senaryo | Sonuç |
|---|---|---|
| Yalnız AI Mail kullanan kişi | Şirketi ve ERP'si yok | İşe dönüştür'de yalnız kullanabildikleri görünür; hiçbiri yoksa düğme çizilmez |
| Deneyimli operasyon çalışanı | ERP'den e-posta yazıp teklife dönmek | M3 ve O2. **Risk:** gönderen seçimi zorunlu, bu yüzden bir adım fazladır; kaydın şirketine ait hesaplar üstte sıralanırsa hızlanır |
| Kurumsal yönetici | Çalışan ayrılıyor | Kişisel kutu, rehber ve kasa kişide; kurumsal olanlar devredilir (K) |
| Yapay zekâya iş devreden | Ajan kargo paneline girecek | I3 kartı; parola ajana gitmez |

## 10. Değerlendirme için sorular

1. **§1.2, P11:** "Yalnız ekleme" ilkesi yeterince açık mı?
2. **§2 O1:** Telefonda çıkışın yalnız Yönetim ya da profil ekranında olması yeterli mi?
3. **§3 M1–M2:** "İşe dönüştür" yanıtlama düğmelerinin yanında AI Mail'in akışını bozar mı?
4. **§3 M9:** AI Mail'in "Tek sahip" modeli şirket kutularında yeterli mi, yoksa kurum politikası ilk sürümde mi gerekir?
5. **§4:** Tek kart ile alan başına ayrı kayıt arasındaki farkı Companies mi, prototip mi belirlemeli?
6. **§6:** AI Drive notlarında eksik ekran ya da yanlış yerleştirilmiş yetenek var mı?
7. "Gerekli" saydıklarımdan **ilk sürümü geciktirmeye değmeyen** var mı?

## 11. Katalog sayfalarına sonra işlenecekler

- `ai-mail.md`: Karar Masası, Söz Defteri, Dijital Envanter, Posta güvenliği adları (§3).
- `ai-contacts.md`: tek kart ile alan başına kayıt (§4).
- `ai-drive.md`: "Gözat düğmesi AI Drive'ı seçim için açar" cümlesi AI Drive gerekiyormuş gibi okunuyor; açılan Drive Hizmeti'nin seçim kipidir.
- `ai-identity.md`: ekosistem araması kasadaki adları göstermez (I2 kabul edilirse).
