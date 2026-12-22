# AI uygulamaları · Ekleme istekleri ve tasarım notları · Taslak 4

22 Aralık 2026 · Tur 6. Çalışma belgesi; bu klasör dışında hiçbir depoya ya da tasarıma aktarılmaz. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.4'e dayanır.

**Kapsam:** [AI Mail](#mail) · [AI Contacts](#contacts) · [AI Identity](#identity) için **ekleme istekleri**; [AI Files](#drive) için **tasarım notları**.

> **Bu belge ötekilerden farklıdır (Mustafa'nın yönü, kural P11).** Bu uygulamaların kendi şablonu var ve bitmek üzereler; **henüz hiçbiri bitmedi**. Baştan şablon değiştirmeleri istenmez, yalnız eklenmesini istediklerimiz yazılır. AI Files ayrı durumdadır: Tezgâh dışında çalışacak tasarımı henüz yapılmadı, bu yüzden ona not düşülür.

**Taslak 4'te ne değişti?** ChatGPT'nin geçmiş kayıt incelemesi işlendi. AI Mail'in yeni tasarımının kalan ekranları da incelendi ve yetenekler **adına göre değil işlevine göre** karşılaştırıldı (§3.1). Ortak dosya hizmeti ile AI Files'ın, AI Identity ile komşularının sınırı yazıldı. AI Contacts bölümü ikinci tasarım görülene kadar **geçicidir**.

**Taslak 3'te ne değişti?** 16–21 Aralık konuşmaları ve karşılaştırma listesi tarandı (§1.4). Orada zaten karara bağlanmış iki konu soru olmaktan çıktı, ödeme sözü ve kasa sahipliği gibi eksik istekler eklendi.

**Taslak 2'de ne değişti?** Taslak 1 gerçek ekranlar görülmeden yazılmıştı. Mustafa'nın gönderdiği ekranlar ve tasarımlar incelendi; zaten çözülmüş istekler çıkarıldı, kalanların yeri gerçek ekrana göre yazıldı.

---

## 1. Nasıl okunur?

### 1.1 Ürünler bugün nerede?

| Ürün | Durum (22 Aralık) | Eklemeler nereye işlenir? |
|---|---|---|
| **AI Mail** | Çalışan sürüm (logosunda **Mail Command** yazıyor) eski tasarımda. [Yeni tasarım](https://claude.ai/artifact/CUdhSTFad4z27LEpRuUT5e) 25 ekran; henüz çalışan sürüme geçirilmedi | **Yalnız yeni tasarıma.** Eski arayüze ekleme yapılmaz; aynı iş iki kez çıkmasın |
| **AI Contacts** | İki tasarım var: [Tur 3 prototipi](https://claude.ai/artifact/NwbdhirBR5SYJ21st738ti) ve ondan sonra ChatGPT'nin hazırladığı V1 nihai UI/UX çalışması ile tasarım kılavuzu. İkincisini **henüz görmedim** | Hangisinin esas olduğu karşılaştırmadan sonra yazılır. V1 kapsamı dışındakiler "Sonra" |
| **AI Identity** | Depoda laboratuvar sürümü 0.34.0. Ayrıca 17 Aralık'ta ortak tasarım sistemine geçiş başladı: kasa ekranının UI-02.2 pilotu hazırlandı, sırada öteki ekranlar (UI-03) vardı. Pilot depoda yok, ekranlarını görmedim | Geçiş yapılan yeni ekranlara; 0.34.0 kabuğuna değil |
| **AI Files** | Tezgâh içinde çalışan arayüz var; Companies'teki tarife uyan bağımsız uygulama tasarlanmadı | Yapılacak tasarıma (bölüm 6) |

İncelenen: AI Mail'in 25 ekranından 24'ü; 19'u okundu, 5'inde (Senkron, Güvenlik merkezi, Hesap bağla, Spam radarı, Pilot kontrolü) eksik görünen yetenekler arandı. Arapça gelen kutusu açılmadı. AI Contacts'ta kaynağın kart, yeni kişi, düzen ve yönetim bölümleri. AI Identity'de ekranlar çalıştırılarak. AI Files'ta Tezgâh ekranı ve prototip kodu.

### 1.2 Dört kural

1. Her istek **eklemedir**; var olanı yerinden oynatmaz.
2. Ürün aynı işi başka yolla yapıyorsa istek **karşılanmıştır**.
3. "Nereye" sütunu öneridir; tasarımcı daha uygun yer seçebilir.
4. Şablonu bozmadan yapılamıyorsa **yapılmaz**, nedeni buraya yazılır.

**Gerekli:** yoksa güvenlik açığı oluşur ya da uygulama ekosistemden kopuk kalır. **Faydalı:** elle yapılan bir işi kaldırır. **Sonra:** ilk sürümden sonra.

### 1.3 Dokunulmayacaklar

Yerleşim ve bölmeler · menü sırası · renk, tema, yazı · telefon alt çubuğu · kısayollar · ana ekran. Dört yuva, Tezgâh, sol gezinme düzeni ve profil önerisi kuralları bu ürünler için geçerli değildir.

### 1.4 Daha önce kararlaştırılanlar (16–21 Aralık)

Bunlar yeniden tartışılmaz; istekler bunlara dayanır.

| Ürün | Karar | Nerede kayıtlı |
|---|---|---|
| Dördü | Üç ayrı kavram karıştırılmaz: **kendi arayüzü** (dördünde var), **kişisel kullanım** (dördünde var), **ekosistem dışında bağımsız ürün** (AI Identity, AI Mail, AI Contacts). AI Files kişisel de kullanılır ama ekosistemin dosya uygulamasıdır | ChatGPT kaydı, 21 Aralık |
| Dördü | Kurumsal kurulum olmadan, yalnız Rebirth Hesabı ile kullanılır. AI Files'ın katılmasını Mustafa 21 Aralık'ta onayladı; kişisel alanı kotalıdır, ekip kitaplıkları kurumsal ortam ister | Denetim C25 |
| AI Mail | E-postadan doğan kayıt **her zaman taslaktır**; kazanılmış özerklik bunu atlayamaz. İletideki metin ajana komut değildir. Banka bilgisi e-postadan işlenmez | `ai-mail.md` |
| AI Mail, AI Contacts | **Kurumsal ödeme sözünün tek kaydı ERP cari kartındadır.** Bu uygulamalar sözü yalnız **aday** olarak önerir. Kişisel takip ayrı kayıttır (Söz Defteri) | Denetim C40, `sozluk.md` |
| AI Mail | Çalışan ürün bugün tek sahiplidir; ortak kutu ve devir Yönetim Merkezi ile sonra gelir. "Gönderdikten sonra geri al" vaat edilmez, altyapısı yok | Karşılaştırma listesi 45 |
| AI Contacts | **Tek insan, birden çok ilişki hafızası.** Her ilişkinin sahibi, gizliliği ve yapay zekâ izni ayrıdır. Bilgiler cihazda birleşir, yetki kaynakta denetlenir | `ai-contacts.md` |
| AI Contacts | Not hangi bağlamda yazıldıysa onundur; şirket notu sonradan kişisele çevrilemez. Bir ilişki ötekinin varlığını belli etmez | `ai-contacts.md` |
| AI Contacts | Üç katman: **Contacts** (rehber, kaynak, eşitleme), **Intelligence** (ilişki hafızası, bulma, çelişki), **Delegation** (izin verilen kapsamda iş yürütme). Delegation nihai vizyondadır, V1 arayüzüne alınmaz | 20 Aralık |
| AI Contacts | Varsayılan arama uygulaması olmak, gelen aramada canlı kart ve sesli ajan **kesinleşmedi**; istenmez | 20 Aralık |
| AI Identity | Rebirth Hesabı ile açılır; **oturum kasayı açmaz**, hesap kurtarma kasayı çözmez. Kapalı ağda yerel hesap | Karşılaştırma listesi 16 |
| AI Identity | Dört kasa: kişisel, aile, proje, kurumsal; sahibi **baştan** bellidir. Kişisel kasa yalnız kişisel hesaba bağlanır | Karşılaştırma listesi 17 |
| AI Identity | Ajan parola, kod ya da oturum çerezi görmez; oturum AI Identity'de kalır. Prova ve graf kuralla hesaplanır, yapay zekâ açıklar | Karşılaştırma listesi 19, 21 |
| AI Files | Amaç genel bir bulut diskine rakip olmak değil, **ekosistemi beslemektir** (Mustafa, 21 Aralık). Asıl farkı kullanım defteridir | Sohbet; `ai-files.md` |
| AI Files | Kişisel dosya şirkete sessizce geçmez: devret, kurumsal kopya ya da taslakta geçici referans | Karşılaştırma listesi 48 |
| Ajan yetkileri | Bütün uygulamalardaki yetkilerin **tek görünümü** Yönetim Merkezi'ndedir; uygulamadaki ekran kendi ayrıntısını gösterir | Denetim C28 |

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
| M7 | Büyük dosyada **Dosya bağlantısı olarak ekle** | "48 MB · sınır aşıldı" satırında Kaldır'ın yanı | Tasarımda sınır dosya başına 2 MB; kullanıcının başka yolu kalmıyor | Faydalı | Ö |
| M8 | Ekte **gizli sayfa ya da eski liste** uyarısı | Kontrol şeridindeki "2 ek" yazısı | Dosya Kâhyası'nın bulgusu (K) | Faydalı | K |
| M9 | Kurumsal hesapta **kurumun belirlediği** ayar kilidi | Ayarlar'da var olan kilit simgesi; "Kurumunuz belirledi" | Tasarım "Tek sahip" modelinde: bütün ayarlar sahibin. Şirket kutusunda bazı kararlar şirketindir | Faydalı | K ilke; yer Ö |
| M10 | **Cari karta söz öner**: ödeme sözü ERP'ye aday gider, yetkili kişi bağlar | Ödeme takvimi satırı ve Yanıt takibi satırı | Kurumsal sözün tek kaydı cari karttadır (§1.4). Bugünkü tasarımda söz yalnız AI Mail'de kalıyor | Gerekli | K |
| M11 | **Beklenen iletiler**: "Her ayın 5'ine kadar SGK belgesi gelmezse uyar". Tarama eksikse "gelmedi" denmez | Yanıt takibinde üçüncü seçenek | Companies'in ayırt edici özelliği; taranan 24 ekranda yok | Faydalı | K |
| M12 | Alıcının **görevi değişmişse** uyarı ve güncel kişi | Yeni iletideki "Kişi kartıyla karşılaştır" sütunu | Eski muhataba yazmamak | Faydalı | K |
| M13 | Şirket hesabında **İletişim Merkezi bu hesaptan gönderebilir** izni; kişisel hesapta çizilmez | Hesap yönetimi | Kişisel kutuyu bağlamak şirkete gönderim yetkisi vermez | Sonra | K |
| M14 | Devir özeti: açık sözler ve beklenen yanıtlar; yönetici iletileri okuyamaz | Yönetim Merkezi'nden açılır | Çok kullanıcılı model gelince | Sonra | K |
| M15 | **Söz kaydı**: tutar, tarih, dayandığı cümle, sorumlu ve kontrol tarihi. *Ertele · Tamamlandı · Yeniden aç*. İleti arşivlense de açık kalır | Komuta merkezinde yeni karar kartı ("Bu sözü takip et"); Yanıt takibinde ayrı satır türü | Bugün takipte yalnız *Yanıtla · Taslak · Takibi kapat* var; yanıt vermek sözü bitirmez (§3.1) | Gerekli | K |
| M16 | Yetki hücresinde **hesap kırılımı**: seviye hangi ajanın hangi hesabında geçerli; ayrı seviyedeki hesap işaretlenir | Yetki haritasında hücre seçilince açılan sağ panel | Hesaba hangi ajanın erişeceği Hesaplar ve Kurulum'da var. Seviye ise **şirket** bazında; çalışan sürümde yetki ajan × hesap × işlemdir. Yeni bağlanan hesap 0'dan başladığı için şirketin içinde seviyeler ayrışır | Gerekli | K |
| M17 | Bağlam kartında **açık konular ve sözler** | Zincirdeki "Bağlam" kartının altı | İletişim hafızasının karşılığı; kart bugün kişi, yazışma sayısı ve faturayı gösteriyor | Faydalı | K |
| M18 | Üyelikte **ücret ve yenileme tarihi**; bilinmiyorsa "bilinmiyor" | Üyelik ve bülten, Üyelikler sekmesi | Dijital Envanter'in eksik iki alanı | Faydalı | K |

**M1'in kapalı olduğu yer:** Benzer alan adı ya da banka bilgisi değişikliği işaretli iletide **İşe dönüştür** çalışmaz, nedenini yazar.
**Karar kartları İşlerim'e taşınmaz.** Komuta merkezindeki kararlar postanın kendi işidir. İşlerim'e yalnız başkasının atadığı inceleme ve WORK'e bağlı söz düşer (K).

### 3.1 Yetenekler yeni tasarımda duruyor mu?

Bunlar ad farkı değil, ayrı işlevlerdir. Tek ekranda birleşebilirler; anlamları kaybolmaz.

| Yetenek (katalogdaki adı) | İşlevi | Yeni tasarımda | Sonuç |
|---|---|---|---|
| Komuta Merkezi (Posta özeti) | Genel görünüm | Komuta merkezi | Var |
| Karar Masası | İnsan kararı bekleyen konular, kanıtıyla | Komuta merkezinde "Senin kararın" | Var; söz kartı eksik (M15) |
| Taahhüt Defteri (**Söz Defteri**) | Verilen ve alınan sözün kalıcı takibi | Yanıt takibi söz verilen tarihte de takip açıyor; sorumlu, kontrol tarihi, erteleme ve tamamlama yok | **Kısmen** (M15, M10) |
| Yanıt takibi | Beklenen yanıtlar | "Sizden beklenen · Sizin beklediğiniz" | Var |
| Beklenen ama gelmeyen ileti | Düzenli gelenin kesilmesi | 24 ekranda karşılığı bulunamadı | **Yok** (M11) |
| Dijital Envanter | Adreslere bağlı üyelik ve varlıklar | Üyelik ve bülten, Üyelikler sekmesi | Var; iki alan eksik (M18) |
| İletişim hafızası | Kişiyle açık konular ve sözler | Bağlam kartı | **Kısmen** (M17) |
| Ödeme takvimi · Bana Sor · Akıllı temizlik | — | Aynı adlarla | Var |
| Ajan merkezi · kazanılmış özerklik | Gölge dönem, seviye, düşme | Ajan merkezi, Yetki haritası | Var |
| Ajan × hesap × işlem yetkisi | Üç eksende yetki | Erişim hesap bazında (Hesaplar, Kurulum); seviye işlem × şirket | **Kısmen** (M16) |
| Yerel karar motoru | Önce yerel, gerekirse model | Karar motoru: katman 0–3 | Var |
| Görünür arka plan işleri | Öneri, karar, işlem, kaynak sonucu | İşlem merkezi, Gönderimler, Senkron | Var |

**Adlar.** Katalog 21 Aralık'ta bilerek değiştirildi: "Taahhüt Defteri" → **Söz Defteri** (CRM taahhüdüyle karışmasın), "Güvenlik Merkezi" → **Posta güvenliği**, "Komuta Merkezi" → **Posta özeti**, "Operasyon Merkezi" → **Gönderim takibi**. Yeni tasarımdaki ekran adları değişmez; yalnız eklenecek parça **Söz Defteri** adını kullanır. Komuta merkezinin katalogdaki adı ayrıca kararlaştırılır (§11).

---

<a id="contacts"></a>

## 4. AI Contacts

> **Geçici bölüm.** İstekler Tur 3 prototipine göre yazıldı. ChatGPT'nin sonraki V1 tasarımı ve kılavuzu görülünce her satır yeniden bakılır: orada çözülmüşse **karşılanmış** sayılır, yeri farklıysa oraya göre yazılır. **Değişmeyecekler:** §1.4'teki sahiplik ve gizlilik kararları, V1 ile Delegation ayrımı ve "ilk açıldığında tanıdık, kullanmaya başladığında benzersiz" ilkesi.

**Ortak hizmetle sınır (K):** Kişi ve Kuruluş Hizmeti ortak kimliği tutar; AI Contacts onu anlamlandıran uygulamadır. ERP carisi kişinin kendisi değil, onunla kurulan ticari ilişkinin hesabıdır. Kayıtları bağlamak erişim yetkisi vermez.

**Korunacak özgün yanlar:** telefonda altta arama kutusu ve üç sekme (Kişiler, Düzen, Yönetim) · harf şeridi · masaüstünde boyutlanan üç bölme · alan seçici · İlişki hafızası paneli · Düzen'deki risk sırası ve bağımsız teyit · dört ayrı kaynak işlemi · asistan yetki kartı.

**Zaten çözülmüş, istenmiyor:** asistanın alan bazında yetkisi ve kesilmesi · kurumsal kaynağın ayrılınca kaldırılması · üyesi olunmayan alanın hiç görünmemesi · silmeden önce kapsamın gösterilmesi · kritik değişiklikte bağımsız teyit · çevrimdışı kayıt.

| # | İstek | Nereye (prototip) | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| C1 | Dışarıdan **kişiyi aç** ve **kişi seç** (seçip geri dön) | Var olan kart ve arama | ERP, CRM, AI Mail ve Dosya Talep Odası muhatap seçer | Gerekli | K kısmen |
| C2 | Not yazarken **nereye kaydedildiği**: "Atlas Yapı alanına kaydedilir · kurumun verisi" | Not kutusunda Kaydet'in solu | Kartta alan etiketi var, not yazarken yok. 20 Aralık'ta istenmişti: bağlam not ekranında görünür ve sonradan değişmez | Gerekli | K |
| C3 | **E-posta** düğmesi AI Mail'in yeni iletisini açar (M3); AI Mail yoksa cihazın uygulaması | Var olan düğme | İki uygulamanın doğal buluşma yeri | Faydalı | Ö |
| C4 | Kurulumda "Rebirth kimliğin" → **Rebirth Hesabın** | Kurulum 1. adım; yalnız metin | Giriş hesabının ortak adı; "Identity" ile karışıyor | Faydalı | K sözlük |
| C5 | Dışarıdan **numara ya da adresle bul** | Ekran değil, davranış | Destek Masası'nda arayanı tanımak; yalnız kurum alanında arar | Sonra | Ö |
| C6 | Kurum alanındaki kişide **CRM'de aç · Cari kartı aç · Destek talepleri** | "Kaynak ve işlemler" kutusu | Prototip cari bilgisini V1 dışında tutuyor; bu karar korunur | Sonra | K |
| C7 | Çevrimdışında kurumsal bilgi **son eşitleme saatiyle** görünür; süresi dolunca kilitlenir. Bakiye "Bağlantı gerekli" yazar | C6 ile birlikte | Eski bilgi güncel, boş alan sıfır sanılmasın | Sonra | K |
| C8 | Nottaki **ödeme sözü** cari karta aday gider | Düzen'deki öneri kartı | §1.4; cari bilgisi V1 dışında olduğu için sonra | Sonra | K |

**Sınır:** C1 ve C5 öteki uygulamalara **kişisel** alandan sonuç vermez; "böyle biri var" da demez (K, Y).

**Tek insan, birden çok ilişki: prototiple çelişmiyor.** Karar bellidir (§1.4): kullanıcı tek insan görür, her ilişkinin hafızası ayrıdır. Prototip bunu alan başına ayrı kayıt tutup bağlayarak yapıyor ("iki kayıt bağlı olur ama birleşmez"); sahiplik için doğru temel budur. Kullanıcının tek insan görmesi için kartta **bağlı ilişkiler arasında geçiş** gerekir ("Kişisel · KontrolSoft · RIV7"); yalnız erişebildikleri çizilir. Bu geçiş **C9**'dur, **Gerekli** sayılır; kartta bağlı kayıt kutusu varsa ve bu işi görüyorsa karşılanmıştır.

---

<a id="identity"></a>

## 5. AI Identity

Parola yöneticisi değil; dijital kimlik, güvenlik ve süreklilik ürünüdür. Aşağıdaki sınırlar ayrı ayrı korunur (K):

| Konu | Sorumlu |
|---|---|
| Rebirth oturumu | Login |
| Kasanın açılması · yalnız web paneli olan yerde izole oturum | AI Identity |
| Resmî API ile işlem | Entegrasyon Merkezi |
| API anahtarları | Gizli Anahtarlar |
| Kurumsal işlem onayı | Otomasyon hizmeti |

Bir ajana işlem onayı vermek kasayı açmaz; kasayı açmak da ajana onay vermez.

**Korunacak özgün yanlar:** liste ve ayrıntı kartı · alan seçici · kilit düğmesi · kodun süre sayacı · Identity Graph ve erişim provası · erişim kaybı ile hesabın ele geçirilmesinin **ayrı** değerlendirilmesi · kanıtın kaynağı ve güncelliği · olay müdahalesi · seyahat modu · acil erişim ve dijital miras · çalışan ayrılınca kurumsal devir · telefon alt çubuğu (Genel, Hesaplar, Kodlar, Güvenlik, Graph).

**Yeni tasarıma geçerken:** seyahat, kurtarma ve olay ekranları 0.34.0'da var. UI-03 bunları kapsamalı; ekran yenilenirken yetenek düşmez.

**Zaten çözülmüş, istenmiyor:** `Ctrl K` hızlı erişim · "Sırlar arama dizinine girmez" · Hub, HR, WORK, Meridian ve Rebirth AI için izinli bağlayıcı kataloğu.

| # | İstek | Nereye | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| I1 | O1 çıkışı **kasa kilitliyken de** çalışır; kasayı açmaz | Kilit düğmesinin yanı | Oturum ile kasa ayrıdır (K) | Gerekli | K |
| I2 | Ekosistem araması ve AI Asistan **kasadaki hiçbir kaydın adını** göstermez; "AI Identity'de ara" sunar | Öteki uygulamaların araması | Hangi sitelere üye olunduğu da özel bilgidir | Gerekli | Ö; var olan ilkenin devamı |
| I3 | **Ajan izin isteği** kartı: hangi ajan, hangi hesap, hangi işlem, ne kadar süre. *İzin ver · Reddet* | Dışarıdan açılan tek kart | Meridian ve öteki ajanlar buraya gelir | Gerekli | K |
| I4 | Bildirimde **sır ve hesap adı yok**: "Kasanızda incelenecek bir konu var" | Bildirim Merkezi'ne giden metin | Kilit ekranında görünür | Gerekli | K |
| I5 | Kurumsal kasada **şirket adı**; ayrılan çalışanda "yenilenecek parolalar" | Alan seçici; güvenlik listesi | Yönetim Merkezi'nin iş devrine bağlanır | Faydalı | K |
| I6 | Türkçe arayüzde Türkçe bölüm adları. **Identity Graph** ürün adı olarak kalır | Yalnız metin; sıra değişmez | "Migration Intelligence", "Recovery Center" gibi adlar Türkçe menüde İngilizce | Faydalı | Ö |
| I7 | Laboratuvar bölümleri son kullanıcıda görünmez | "Uzman modülleri": Release Integrity, Üretim ve Kabul Merkezi, Deneyim ve kabul, Service & Operations | Laboratuvar kabuğunun ayrılması 17 Aralık'ta kendi tasarım turunda da istenmişti | Faydalı | K |
| I8 | Yeni kayıtta **kasa seçimi**: Kişisel · Aile · Proje · Kurumsal; sahibi yazar | Yeni kayıt penceresi; alan seçici | Bugün liste yalnız "Kişisel" ve "İş" süzgeci gösteriyor. Sahiplik baştan belli olmalı (§1.4) | Gerekli | K |
| I9 | **Rebirth Hesabı ile giriş**, ardından ayrı kasa kilidi | Giriş ve kilit ekranı; "Bağımsız Identity alanı" yazısının yerine hesap adı | Kendi hesap sistemi geçiciydi (§1.4) | Gerekli | K |
| I10 | Doğrulama kodunun yeri hesap bazında: **bu kartta** ya da **ayrı uygulamada** | Hesap kartının Güvenlik sekmesi | Seçim kullanıcınındır; varsayılanı açık karar | Faydalı | K |

**Sınır:** Hiçbir uygulama parolayı ya da kodu **okuyamaz**; giriş yaptırır ve sonucu alır (K).

---

<a id="drive"></a>

## 6. AI Files · Tasarım notları

Bağımsız AI Files tasarlanırken kullanılacak notlardır. **Yön:** genel bir bulut diski değil, dosyanın işte nerede ve hangi sürümle kullanıldığını bilen uygulama. Bu yüzden sağ paneldeki kullanım ve sürüm bilgisi süs değil, ürünün kendisidir; daraltılsa da kaybolmaz. Tezgâh'taki **Dosyalar ve medya** penceresi kalır; iki yüz aynı dosyaları, aynı adları ve aynı sırayı kullanır.

**Kim neyin sahibi? (K)**

| Ortak dosya hizmeti (giriş kapısı yok, ortak ekranları var) | AI Files (uygulama) |
|---|---|
| Dosya kimliği, sürüm, izin, kullanım kaydı, tarama, saklama ve imha, depolama hedefi | Gezgin, arama, Dosya Kâhyası, karşılaştırma, soy ağacı ve zaman görünümü, paylaşım ve talep odası ekranları |
| Her uygulamanın "Dosya ekle" ve seçim kipi | Tezgâh dışındaki bütün yüz |
| Dosya seçilen hedefte kalır; ERP kimliğini, küçük önizlemesini ve referansını tutar | Göstermek için kopya üretmez |

### 6.1 Tezgâh'tan aynen taşınacaklar

| Parça | Neden |
|---|---|
| Sol gruplar: Gelenler, Son kullanılanlar, Tüm dosyalar, Benimle paylaşılanlar · **Kitaplıklar** · **İş** · **Yaşam döngüsü** | Kullanıcı iki yerde ayrı düzen öğrenmesin |
| Geri, ileri, üst klasör; yazılabilir adres; yıldız | Dosya gezgini alışkanlığı |
| Beş görünüm, süzgeçler, "Alt klasörler" kutusu | Medya ve belge farklı bakılır |
| Sağ panelin sırası: önizleme · kimlik · erişim · eylemler · **Sürümler** · **kullanım** · hukuki koruma | "Güvenle değiştirebilir miyim?" sorusunun yanıtı bu sırada |
| `F2` ad değiştir · `Ctrl X/C/V` · `Alt ↑` · `Delete` · `Shift F10` · sürükle, `Ctrl` ile kopyala | Bilgisayardaki alışkanlık |
| Seçim kipi: "Bu dosyayı kullan" | Bütün uygulamaların dosya seçicisi; ortak dosya hizmetinin parçasıdır |

### 6.2 Dışarıda farklı olacaklar

| Konu | Not |
|---|---|
| Kabuk | Tek yüzey; pencere, ray ve `DM·1` numarası yok. Üst çubukta O1 vardır |
| İlk açılış | Şirketsiz kullanıcı yalnız **Kişisel alanım**'ı ve altında kalan kotayı görür; ekip kitaplığı kurumsal ortam ister (K). Hedefler: *İlk dosyamı yükle · Bir klasör paylaş · Bir şeyi içeriğinden bul* |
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
| Etki önizlemesi | "Yeni sürüm yükle" akışının son adımı. Yalnız hiçbir kullanım ve etki bulunmadığı güvenle doğrulanırsa ve adımın atlanması gizli kullanım bilgisi sızdırmazsa önizleme atlanabilir. Boş görünür liste yokluk kanıtı değildir; eksik kapsamda güvenli değerlendirme atlanmaz. Ekran davranışı gizli kullanımın varlığını da ele vermez. |
| Dosya Soy Ağacı | Sağ panelde Sürümler'in altında **Türetilenler** |
| Zaman Çizgisi | Adres çubuğunun sonunda tarih seçici: "15 Kasım'daki hâli" (salt okunur, üstte şerit) |
| Belge karşılaştırma | İki dosya seçilince eylem çubuğunda **Karşılaştır** |
| Güncellik radarı | **İş** grubunda *Güncelliğini yitirenler* |
| Dosya Talep Odası | Sol listede Benimle paylaşılanlar'ın altında **Talep odaları** |
| Mükerrer dosya zekâsı | **Gelenler** önerilerinde ve klasör eylemlerinde *Aynı olanları incele*; kendiliğinden birleştirmez |
| İçerikten bulma | Üst çubuktaki arama (§6.2) |
| Olağandışı hareket ve kurtarma provası | **Yaşam döngüsü** grubunda *Kurtarma*; yalnız inceleme yetkisi olanda. Prova içeriği değiştirmez |
| Dosya Kâhyası'na iş devri | Kâhya sekmesinde görev; sonuç dosya listesi olarak döner, uygulamak ayrı adımdır |
| Akıllı koleksiyon | Kitaplıklar'ın altında **Koleksiyonlar**; dosya yerinde kalır |
| Kişisel dosyanın şirkete geçişi | Seçim kipinin ve taşımanın son adımı: **Şirkete devret · Kurumsal kopya · Geçici referans** |
| Paylaşmadan önce alıcının göreceği hâl | "Paylaş…" penceresinin ikinci adımı |
| Saklama yeri (bulut, hibrit, yerel) | Kitaplık ayarı; satırda küçük simge |

### 6.4 Tasarımda korunacak davranışlar

2 Aralık'ta kabul edilen prototipten ve 20–21 Aralık konuşmalarından; hepsi `ai-files.md`'de de yazılı (K).

| Konu | Ekranda |
|---|---|
| Üç bağlama biçimi | Kullanım satırında yazar: **Günceli izle · Sürüme sabit · Kesinleşince sabit**. Her bağlamada kullanıcıya sorulmaz |
| Eksik görünürlük | "Hiçbir yerde kullanılmıyor" denmez; bir uygulama bildiremiyorsa **Kapsam eksik**. Yetki dışındaki kullanımın adı, sayısı, şirketi ve türü yazmaz |
| Yönetmek okumak değildir | Kitaplık yöneticisi kısıtlı içeriği açamaz; ekran yetkiyi "Yönetir · içeriği göremez" diye ayırır. Şirketin Gelenler'inde ad, sayı ve boyut da kitaplık kuralına bağlıdır |
| Silme kademeleri | Bağlantıyı kaldır · Arşivle · Çöpe taşı · Kalıcı imha; dördü ayrı. Kullanımdaki veya korunan dosya çöpe taşınamaz. Neden görülebiliyorsa yazar; görülemiyorsa gizli kullanım ve hukuki koruma için aynı ileti çıkar |
| Çöpten dönen dosya | Eski dış paylaşımları kendiliğinden açılmaz; bu söylenir |
| Karşılaştırma dili | "Bulunamadı" der, "kaldırılmış" demez; okunamayan sayfa sayısını yazar |
| Kâhya | Yalnız onaylanmış eşlemeden öğrenir. Mükerrer araması kullanıcının görebildiği alanla sınırlıdır |
| Dış depolama hesabı | Bağlantılarım'da yetkilendirilir; kitaplık ayarında o hedefin **neyi koruyabildiği** yazar. Koruma doğrulanamazsa kayıt kesinleşmez |
| Dışarıdan gelen dosya | Tarama bitmeden açılmaz; "Teslim alındı" ile "Kabul edildi" ayrıdır |

### 6.5 Çizilecek ekranlar

Gezgin (dolu, boş, kişisel) · Dosya ayrıntısı · Seçim kipi · Gelenler ve öneriler · Yeni sürüm ve etki önizlemesi · Zaman Çizgisi · Karşılaştırma · Paylaş · Talep odası (sahibi ve yükleyen dış kişi) · Arama sonucu · Çöp ve hukuki koruma · Olağandışı hareket ve kurtarma · Ayarlar · Telefonda gezgin ve önizleme.

### 6.6 Ad

**Kullanım defteri.** 20 Aralık konuşmasında ve katalogda bu ad kullanıldı; prototipteki "Kullanım haritası" başlığı ona uyar.

**Sınır:** Saklama süresi, imha ve hukuki koruma ortak dosya hizmetinindir; AI Files gösterir. Hiçbir uygulama dosya eklemek için AI Files edinmeyi istemez (K).

---

## 7. İşaretleme listesi

Her satıra **Yapılır · Sonra · Uymaz (nedeni)** yazılır. "Uymaz" geçerli bir yanıttır.

| Ürün | Gerekli | Faydalı | Sonra |
|---|---|---|---|
| Üçü | O1 · O2 · O3 · O4 | O5 | — |
| AI Mail | M1 · M2 · M3 · M4 · M10 · M15 · M16 | M5 · M6 · M7 · M8 · M9 · M11 · M12 · M17 · M18 | M13 · M14 |
| AI Contacts | C1 · C2 · C9 | C3 · C4 | C5 · C6 · C7 · C8 |
| AI Identity | I1 · I2 · I3 · I4 · I8 · I9 | I5 · I6 · I7 · I10 | — |

O2 ve O3 öteki uygulamalar çalışmaya başlayınca anlam kazanır; tasarımda yeri ayrılır, bağlanması sonra yapılabilir.

## 8. Öteki ürünler bu dördünü nasıl çağırır?

**Uygulama edinilmemişse** sağ sütun geçerlidir; düğme bozuk ya da boş kalmaz.

| Öteki ekrandaki düğme | Açılan | Uygulama yoksa |
|---|---|---|
| E-posta yaz | AI Mail yeni ileti (M3) | İletişim Merkezi'nin gönderim penceresi; o da yoksa cihazın e-posta uygulaması |
| Kişiyi aç | AI Contacts kartı (C1) | Ortak Kişi ve Kuruluş kartı |
| Dosya ekle | Ortak seçim kipi | Aynısı; ortak dosya hizmetindedir |
| AI Files'ta aç | AI Files, aynı klasör | Tezgâh'ta Dosyalar ve medya; o da yoksa düğme çizilmez |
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
4. **§3.1:** İşlev karşılaştırması mühendislik devir belgene uyuyor mu? Özellikle Taahhüt Defteri (M15) ve ajan × hesap × işlem yetkisi (M16).
5. **§4 ve §5:** AI Contacts'ta V1 tasarımın hangi istekleri zaten karşılıyor? AI Identity'de UI-02.2 kabul edildi mi, UI-03 başladı mı?
6. **§6:** AI Files notlarında eksik ekran ya da yanlış yerleştirilmiş yetenek var mı?
7. "Gerekli" saydıklarımdan **ilk sürümü geciktirmeye değmeyen** var mı?

## 11. Katalog sayfalarına sonra işlenecekler

- `ai-mail.md`: "Posta özeti" ile tasarımdaki "Komuta merkezi" arasında tek ad seçilmeli; Karar Masası'nın onun içindeki yeri yazılmalı (§3.1).
- ~~`ai-files.md`: "Gözat" düğmesinin açtığı ekranın sahibi.~~ 22 Aralık'ta düzeltildi: ortak seçici.
- `ai-identity.md`: ekosistem araması kasadaki adları göstermez (I2 kabul edilirse).
