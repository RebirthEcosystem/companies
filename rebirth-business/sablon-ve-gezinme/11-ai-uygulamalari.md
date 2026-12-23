# AI uygulamaları · Ekleme istekleri ve tasarım notları · Taslak 5

23 Aralık 2026 · Tur 6. Çalışma belgesi; bu klasör dışında hiçbir depoya ya da tasarıma aktarılmaz. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.7'ye dayanır.

**Kapsam:** [AI Mail](#mail) · [AI Contacts](#contacts) · [AI Identity](#identity) için **ekleme istekleri**; [AI Files](#drive) için **tasarım notları**.

> **Bu belge ötekilerden farklıdır (Mustafa'nın yönü, kural P11).** Bu uygulamaların kendi şablonu var ve bitmek üzereler; **henüz hiçbiri bitmedi**. Baştan şablon değiştirmeleri istenmez, yalnız eklenmesini istediklerimiz yazılır. AI Files ayrı durumdadır: Tezgâh dışında çalışacak tasarımı henüz yapılmadı, bu yüzden ona not düşülür.

**Taslak 5'te ne değişti?** ChatGPT'nin Tur 6 değerlendirmesi işlendi; yaklaşım mutabık. Dört ürünün ortak hafıza deposu ([rebirth-ai-apps](https://github.com/RebirthEcosystem/rebirth-ai-apps), `c7bda26`) okundu. "Gerekli" yerine **üç kabul kapısı** geldi (§1.2, §7), AI Contacts bölümü V1 tasarımına göre güncellendi, AI Files notlarına 22 Aralık davranışları eklendi (§6.5).

**Taslak 4'te ne değişti?** ChatGPT'nin geçmiş kayıt incelemesi işlendi. AI Mail'in yeni tasarımının kalan ekranları da incelendi ve yetenekler **adına göre değil işlevine göre** karşılaştırıldı (§3.2). Ortak dosya hizmeti ile AI Files'ın, AI Identity ile komşularının sınırı yazıldı. 

**Taslak 3'te ne değişti?** 16–21 Aralık konuşmaları ve karşılaştırma listesi tarandı (§1.4). Orada zaten karara bağlanmış iki konu soru olmaktan çıktı, ödeme sözü ve kasa sahipliği gibi eksik istekler eklendi.

**Taslak 2'de ne değişti?** Taslak 1 gerçek ekranlar görülmeden yazılmıştı. Mustafa'nın gönderdiği ekranlar ve tasarımlar incelendi; zaten çözülmüş istekler çıkarıldı, kalanların yeri gerçek ekrana göre yazıldı.

---

## 1. Nasıl okunur?

### 1.1 Ürünler bugün nerede?

| Ürün | Durum (22 Aralık) | Eklemeler nereye işlenir? |
|---|---|---|
| **AI Mail** | Çalışan sürüm **0.10.3** (logosunda Mail Command yazıyor), üç hesapla pilot. [Yeni tasarım](https://claude.ai/artifact/CUdhSTFad4z27LEpRuUT5e) 25 ekran; bunu taşıyacak **0.10.4** teslimi bekleniyor | **Yalnız yeni tasarıma.** Eski arayüze ekleme yapılmaz; aynı iş iki kez çıkmasın |
| **AI Contacts** | İki örnek veriyle çalışan tasarım var: [Tur 3 prototipi](https://claude.ai/artifact/NwbdhirBR5SYJ21st738ti) ve onun üzerine kurulan ChatGPT V1 tasarımı. **Hangisinin esas olduğu atanmadı**; teknik fizibilite açık | Ürün sahibinin esas alacağı tasarıma. İkisinde de geçerli olacak biçimde yazıldı |
| **AI Identity** | Teknik çekirdek **0.35.0**, özel laboratuvar (G0 kabul, G1–G4 açık). 0.35 ekranları değiştirmedi. UI-02.2 pilotunun **nihai kabulü** ve UI-03'ün **başladığı** doğrulanamadı | Sıradaki tasarıma; laboratuvar kabuğuna değil |
| **AI Files** | Tezgâh içinde örnek arayüz var; bağımsız arayüz tasarlanmadı. 46 maddelik davranış sözleşmesi hazır | Yapılacak tasarıma (bölüm 6) |

İncelenen: AI Mail'in 25 ekranından 24'ü; 19'u okundu, 5'inde (Senkron, Güvenlik merkezi, Hesap bağla, Spam radarı, Pilot kontrolü) eksik görünen yetenekler arandı. Arapça gelen kutusu açılmadı. AI Contacts'ta Tur 3 kaynağının kart, bağlı kayıt, yeni kişi, düzen ve yönetim bölümleri ile V1 tasarım kılavuzu; **V1 HTML'ini ChatGPT inceledi, ben görmedim**. AI Identity'de ekranlar çalıştırılarak. AI Files'ta Tezgâh ekranı ve prototip kodu.

### 1.2 Dört kural

1. Her istek **eklemedir**; var olanı yerinden oynatmaz.
2. Ürün aynı işi başka yolla yapıyorsa istek **karşılanmıştır**.
3. "Nereye" sütunu öneridir; tasarımcı daha uygun yer seçebilir.
4. **Yer** uymuyorsa ürünün tasarımcısı başka yer seçer. **Güvenlik ya da veri sahipliği** isteği "şablon bozuluyor" diye düşmez; karşılanamıyorsa teslim engeli olarak yazılır.

**Öncelik üç kapıdır:**

| Kapı | Anlamı |
|---|---|
| **A · Güvenlik ve sahiplik** | İlgili yetenek yayımlanacaksa ertelenemez |
| **B · Ekosistem bağlantısı** | Tasarımda yeri ayrılır. Ürünün bağımsız geliştirmesini **durdurmaz**; hedef uygulama hazır değilse çalışıyormuş gibi gösterilmez |
| **C · Faydalı ve sonrası** | Kontrollü biçimde sonra eklenir |

Hedef davranış, örnek prototip ve çalışan özellik ayrı şeylerdir; bu belge **hedefi** yazar. Dört ürün aynı gün yayımlanmak zorunda değildir.

### 1.3 Dokunulmayacaklar

Yerleşim ve bölmeler · menü sırası · renk, tema, yazı · telefon alt çubuğu · kısayollar · ana ekran. Dört yuva, Tezgâh, sol gezinme düzeni ve profil önerisi kuralları bu ürünler için geçerli değildir.

### 1.4 Daha önce kararlaştırılanlar (16–21 Aralık)

Bunlar yeniden tartışılmaz; istekler bunlara dayanır.

| Ürün | Karar | Nerede kayıtlı |
|---|---|---|
| Dördü (AI Calendar ayrıca: 15 §1) | Ayrı ayrı konuşulur: **kendi arayüzü** (dördünde var) · **kişisel kullanım** (dördünde var) · **bağımsız geliştirme ve yayın** (dördünde var) · **satış biçimi**. AI Files ayrıca satılmaz, ekosistemle gelir; öteki üçünün fiyatı ve paketi kesinleşmedi | `rebirth-ai-apps` C22, D-024, AF-02 |
| Dördü | Kurumsal kurulum olmadan, yalnız Rebirth Hesabı ile kullanılır. AI Files'ın katılmasını Mustafa 21 Aralık'ta onayladı; kişisel alanı kotalıdır, ekip kitaplıkları kurumsal ortam ister | Denetim C25 |
| AI Mail | E-postadan doğan kayıt **her zaman taslaktır**; kazanılmış özerklik bunu atlayamaz. İletideki metin ajana komut değildir. Banka bilgisi e-postadan işlenmez | `ai-mail.md` |
| AI Mail, AI Contacts | **Kurumsal ödeme sözünün tek kaydı Ticari Çekirdek'teki cari karttadır.** Bu uygulamalar sözü yalnız **aday** olarak önerir. Yeni tarihi ve kalanı cari karttaki söz kaydı tutar; tahsilatı ve "karşılandı"yı **ERP ya da harici ERP**'nin kaydı belirler. Kişisel takip ayrı kayıttır (Söz Defteri) | Denetim C40, `sozluk.md`; M25, C23 |
| AI Mail | Çalışan ürün bugün tek sahiplidir; ortak kutu ve devir Yönetim Merkezi ile sonra gelir. "Gönderdikten sonra geri al" vaat edilmez, altyapısı yok | Karşılaştırma listesi 45 |
| AI Contacts | **Tek insan, birden çok ilişki hafızası.** Her ilişkinin sahibi, gizliliği ve yapay zekâ izni ayrıdır. Bilgiler cihazda birleşir, yetki kaynakta denetlenir | `ai-contacts.md` |
| AI Contacts | Not hangi bağlamda yazıldıysa onundur; şirket notu sonradan kişisele çevrilemez. Bir ilişki ötekinin varlığını belli etmez | `ai-contacts.md` |
| AI Contacts | Üç katman: **Contacts** (rehber, kaynak, eşitleme), **Intelligence** (ilişki hafızası, bulma, çelişki), **Delegation** (izin verilen kapsamda iş yürütme). Delegation nihai vizyondadır, V1 arayüzüne alınmaz | 20 Aralık |
| AI Contacts | Varsayılan arama uygulaması olmak, gelen aramada canlı kart ve sesli ajan **kesinleşmedi**; istenmez | 20 Aralık |
| AI Identity | Rebirth Hesabı ile açılır; **oturum kasayı açmaz**, hesap kurtarma kasayı çözmez. Kapalı ağda yerel hesap | Karşılaştırma listesi 16 |
| AI Identity | Dört kasa: kişisel, aile, proje, kurumsal; sahibi **baştan** bellidir. Kişisel kasa yalnız kişisel hesaba bağlanır | Karşılaştırma listesi 17 |
| AI Identity | Ajan parola, kod ya da oturum çerezi görmez; oturum AI Identity'de kalır. Prova ve graf kuralla hesaplanır, yapay zekâ açıklar | Karşılaştırma listesi 19, 21 |
| AI Files | Ad **Rebirth AI Files**'tır, çevrilmez. Altındaki parça düz tanımla **ortak dosya hizmetidir**; her kurulumda vardır. ERP ve ötekiler hizmeti doğrudan kullanır | Mustafa, 22 Aralık; AF-01, AF-05 |
| AI Files | Amaç genel bir bulut diskine rakip olmak değil, **ekosistemi beslemektir** (Mustafa, 21 Aralık). Asıl farkı kullanım defteridir | Sohbet; `ai-files.md` |
| AI Files | Kişisel dosya şirkete sessizce geçmez: devret, kurumsal kopya ya da taslakta geçici referans | Karşılaştırma listesi 48 |
| Ajan yetkileri | Bütün uygulamalardaki yetkilerin **tek görünümü** Yönetim Merkezi'ndedir; uygulamadaki ekran kendi ayrıntısını gösterir | Denetim C28 |

---

## 2. Ortak istekler

| # | İstek | AI Mail | AI Contacts | AI Identity | Öncelik |
|---|---|---|---|---|---|
| O1 | **Ekosisteme çıkış:** Uygulamalar (Hub), Bildirimler, Rebirth Hesabı | Yok. Üst çubuğun sonu; Komuta merkezinde "Tüm yetkileri dondur"dan sonra | Yok. Masaüstünde "Yeni kişi"den sonra; telefonda **Yönetim** listesinin ilk satırı | Yok. Kilit düğmesinin yanı ya da alttaki hesap alanı | B |
| O2 | **Geldiğin kayda dön:** "‹ T-826 teklifi" | Kapsam çubuğunun başı | Kartın üstü; telefonda geri okunun yanı | Ekmek kırıntısının başı | B |
| O3 | **Doğrudan bağlantı:** belirli bir kaydı açan adres; yetki açılışta denetlenir | İleti, yeni ileti | Kişi, kurum | Yalnız izin isteği (I3); **kasa kaydı için bağlantı yok** | B |
| O4 | **Şirketsiz tam çalışma:** şirketi olmayanda şirket ve ERP öğesi çizilmez | "Kapsam" yalnız hesapları listeler | Kişisel alanla zaten çalışıyor | Kişisel alanla zaten çalışıyor | A |
| O5 | `Ctrl K` içinde **Home** ve **İşlerim** satırları | "Tüm ekranlar" listesindeki **Komutlar** grubu | Arama sonuçlarındaki eylemler | Hızlı erişimdeki **Sayfalar** grubunun sonu | C |

**O1–O3 için ölçüt (K):**
- Telefonda çıkışın Yönetim ya da profil ekranında olması **yeterlidir**; sürekli görünen Hub düğmesi istenmez.
- Başka uygulamaya geçmek taslağı ve yarım işi kaybettirmez; dönünce çalışma şirketi kendiliğinden değişmez.
- Çıkış ekranından ve bildirimden kasa, posta ya da kişi bilgisi sızmaz.
- O5 için var olan arama ve komut yüzeyi yeniden tasarlanmaz.

**Ortak AI Asistan düğmesi istenmez.** AI Mail'in ajan merkezi, AI Contacts'ın dış asistan bağlantıları kendi yolunu kurmuş; ikinci asistan karışıklık yaratır.

Design Lab'in `mail.html` örneği O1'i üst çubukta zaten çiziyor; AI Mail aynı parçayı alabilir. Örnekteki "Meridian" düğmesinin adı artık AI Asistan'dır ve alınmaz.

---

<a id="mail"></a>

## 3. AI Mail

**Korunacak özgün yanlar:** Kapsam, Sabitlenenler, Takip, Sistem grupları ve sabitlenebilen menü · Komuta merkezindeki karar kartları · taslak rafı · kontrol şeridi · yetki haritası ve seviyeler · Bana Sor · kanıt ve katman etiketleri · Arapça yerleşim.

**Zaten çözülmüş, istenmiyor:** gönderen hesabın tahmin edilmemesi · yanlış hesaptan yanıtta kritik onay · iki adımlı gönderim · bayat kanıtla onay verilememesi · banka bilgisi değişikliğinde ajanın taslak önermemesi · benzer alan adı uyarısı · açılış ekranı seçimi · komut listesi.

| # | İstek | Nereye (yeni tasarım) | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| M1 | **İşe dönüştür**: Sipariş taslağı · Fırsat · Destek talebi · Dosyayı kaydet · WORK görevi. Hedef şirket önizlenir; kayıt hedefte **taslak** oluşur, yetkili kesinleştirir | Yer varsa Yanıtla sırasının sonu; yoksa var olan ek eylemler menüsü | Companies'in ana senaryosu; tasarımda henüz yok | B | K |
| M2 | **Bundan doğan kayıtlar**: "Sipariş taslağı · aç". Birden çok olabilir; yalnız erişebildikleri listelenir | Okuma panelinde ekin durduğu satır | Aynı işlem iki kez kayıt açmasın; ama bir iletiden meşru olarak birkaç ayrı iş çıkabilir | B | Ö |
| M3 | Dışarıdan **yeni ileti**: alıcı, konu, bağlı kayıt dolu gelir; **gönderen yine seçilir** | Yeni ileti ekranı, olduğu gibi | ERP, CRM ve AI Contacts kartındaki "E-posta" düğmesi buraya gelir | B | Ö |
| M4 | Gönderen hesabın şirketi, gelinen kaydın şirketi değilse **kritik şerit** | Var olan "Bu zincir ATL hesabına geldi" şeridinin aynısı: "Bu teklif Mobilya A.Ş.'nin" | Aynı koruma, dışarıdan gelen ileti için | A (M3 ile) | K kural |
| M5 | Bağlam kartında **Kişi kartını aç** ve, yetki varsa, **Faturayı aç** | Zincirdeki "Bağlam" kartının Kişi ve Fatura satırları | Bilgi orada, yolu yok | B | K |
| M6 | **WORK görevine bağla** | Yanıt takibinde "Takibi kapat"ın yanı | Yalnız bağlanan söz İşlerim'de görünür (K) | C | K |
| M7 | Büyük dosyada **Dosya bağlantısı olarak ekle** | "48 MB · sınır aşıldı" satırında Kaldır'ın yanı | Tasarımda sınır dosya başına 2 MB; kullanıcının başka yolu kalmıyor | C | Ö |
| M8 | Ekte **gizli sayfa ya da eski liste** uyarısı | Kontrol şeridindeki "2 ek" yazısı | Dosya Kâhyası'nın bulgusu (K) | C | K |
| M9 | Kurumsal hesapta **kurumun belirlediği** ayar kilidi | Ayarlar'da var olan kilit simgesi; "Kurumunuz belirledi" | Tasarım "Tek sahip" modelinde: bütün ayarlar sahibin. Şirket kutusunda bazı kararlar şirketindir | A (kurumsal hesap açılırsa) | K ilke; yer Ö |
| M10 | **Cari karta söz öner**: aday ERP'ye gider, yetkili kişi bağlar. Sonrasında tutar ve durum **ERP'den** okunur | Ödeme takvimi satırı ve Yanıt takibi satırı | Kurumsal sözün tek kaydı cari karttadır (§1.4). Bugünkü tasarımda söz yalnız AI Mail'de kalıyor | B; sahiplik kuralı A | K |
| M11 | **Beklenen iletiler**: "Her ayın 5'ine kadar SGK belgesi gelmezse uyar". Tarama eksikse "gelmedi" denmez | Yanıt takibinde üçüncü seçenek | Companies'in ayırt edici özelliği; taranan 24 ekranda yok | C | K |
| M12 | Alıcının **görevi değişmişse** uyarı ve yeniden seçme; adres sessizce değişmez | Yeni iletideki "Kişi kartıyla karşılaştır" sütunu | Güncel görev **Kişi ve Kuruluş Hizmeti**'nden gelir (`ai-mail.md`); AI Contacts bağlıysa ilişki bilgisini zenginleştirir | C | K |
| M13 | Şirket hesabında **İletişim Merkezi bu hesaptan gönderebilir** izni; kişisel hesapta çizilmez | Hesap yönetimi | Kişisel kutuyu bağlamak şirkete gönderim yetkisi vermez | C | K |
| M14 | Devir özeti: açık sözler ve beklenen yanıtlar; yönetici iletileri okuyamaz | Yönetim Merkezi'nden açılır | Çok kullanıcılı model gelince | C | K |
| M15 | **Söz kaydı**: tutar, tarih, dayandığı cümle, sorumlu ve kontrol tarihi. *Ertele · Tamamlandı · Yeniden aç*. İleti arşivlense de açık kalır | Komuta merkezinde yeni karar kartı ("Bu sözü takip et"); Yanıt takibinde ayrı satır türü | Bugün takipte yalnız *Yanıtla · Taslak · Takibi kapat* var; yanıt vermek sözü bitirmez (§3.1) | A: var olan takip korunur · C: tam Söz Defteri | K |
| M16 | Yetki hücresinde **hesap kırılımı**: seviye hangi ajanın hangi hesabında geçerli; ayrı seviyedeki hesap işaretlenir | Yetki haritasında hücre seçilince açılan sağ panel | Hesaba hangi ajanın erişeceği Hesaplar ve Kurulum'da var. Seviye ise **şirket** bazında; çalışan sürümde yetki ajan × hesap × işlemdir. Yeni bağlanan hesap 0'dan başladığı için şirketin içinde seviyeler ayrışır | A | K |
| M17 | Bağlam kartında **açık konular ve sözler** | Zincirdeki "Bağlam" kartının altı | İletişim hafızasının karşılığı; kart bugün kişi, yazışma sayısı ve faturayı gösteriyor | C | K |
| M18 | Üyelikte **ücret ve yenileme tarihi**; bilinmiyorsa "bilinmiyor" | Üyelik ve bülten, Üyelikler sekmesi | Dijital Envanter'in eksik iki alanı | C | K |

**M1'in sınırı:** Benzer alan adı ya da banka bilgisi değişikliği işaretli iletide **riskli veri** (hesap, tutar, ek) risk çözülmeden hedefe aktarılmaz ve nedeni yazar. Bu, iletiyle ilgili her elle işlemin yasak olduğu anlamına gelmez.

**Ek ve dayanak:** Kaydedilmemiş ek iletinin parçasıdır. Ortak dosya hizmetine kaydedilip kayda bağlanmadan kesinleşen bir işin dayanağı olamaz. Dosyayı paylaşmak yazışmayı açmaz (K).

**Karar kartları İşlerim'e taşınmaz.** Komuta merkezindeki kararlar postanın kendi işidir. İşlerim'e yalnız başkasının atadığı inceleme ve WORK'e bağlı söz düşer (K).

### 3.1 0.10.4'e geçerken kaybolmayacaklar (kapı A)

Bunlar 0.10.3'te **çalışıyor**; yeni arayüz onları göstermeli:

| Davranış | Yeni arayüzde |
|---|---|
| Kalıcı iş takibi | İleti arşivlenince kapanmaz. **Yanıtladım · Takip görevim bitti · Söz yerine geldi** ayrı durumlardır |
| Yetki: ajan × e-posta hesabı × işlem | Şirket yalnız özettir. Yeni hesap şirketin kazanılmış yetkisini almaz |
| Otomatik takip | Ayrı izin, **varsayılan kapalı**; seviye 2 ister. Yalnız yerel takip açar; göndermez, taşımaz, silmez, ERP'ye yazmaz |
| İstisnalar | Otomatik takibin yapamadıkları kullanıcıya görünür |
| Dış gönderim | Bugün hepsi insan onaylıdır. Tasarımdaki **Sessiz · 3** ve rutin yanıt yetkisi açılmadan etkin gösterilmez; "Geri al · 10 sn" de öyle |

**Ödeme sözü örneği:** 125.000 TL söz verildi, 25.000 TL tahsil edildi. AI Mail kalanı hesaplamaz; ERP'nin 100.000 TL'sini gösterir. Eski tutarla verilmiş gönderim onayı geçersizdir, yeniden sorulur. Kişisel ve ERP'siz söz takibi olduğu gibi çalışır.

### 3.2 Yetenekler yeni tasarımda duruyor mu?

Bunlar ad farkı değil, ayrı işlevlerdir. Tek ekranda birleşebilirler; anlamları kaybolmaz.

| Yetenek (katalogdaki adı) | İşlevi | Yeni tasarımda | Sonuç |
|---|---|---|---|
| Komuta merkezi | Genel görünüm; Posta özeti içindedir | Komuta merkezi | Var |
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

**Adlar.** Katalog 21 Aralık'ta bilerek değiştirildi: "Taahhüt Defteri" → **Söz Defteri** (CRM taahhüdüyle karışmasın), "Güvenlik Merkezi" → **Posta güvenliği**, "Komuta Merkezi" → **Posta özeti**, "Operasyon Merkezi" → **Gönderim takibi**. Yeni tasarımdaki ekran adları değişmez; yalnız eklenecek parça **Söz Defteri** adını kullanır. 23 Aralık: ana ekranın katalogdaki adı da **Komuta merkezi** oldu; Posta özeti onun bir bölümüdür.

---

<a id="contacts"></a>

## 4. AI Contacts

> İki tasarıma göre değerlendirildi: Tur 3 prototipi ve ChatGPT'nin V1 tasarımı. **Değişmeyecekler:** §1.4'teki sahiplik ve gizlilik kararları, V1 ile Delegation ayrımı ve "ilk açıldığında tanıdık, kullanmaya başladığında benzersiz" ilkesi.

**Ortak hizmetle sınır (K):** Kişi ve Kuruluş Hizmeti ortak kimliği tutar; AI Contacts onu anlamlandıran uygulamadır. ERP carisi kişinin kendisi değil, onunla kurulan ticari ilişkinin hesabıdır. Kayıtları bağlamak erişim yetkisi vermez. **Temel kişi seçimi AI Contacts gerektirmez**; ortak hizmetin seçicisi yeter. AI Contacts zengin kartı ve ilişki bilgisini ekler.

**Korunacak özgün yanlar:** telefonda altta arama kutusu ve üç sekme (Kişiler, Düzen, Yönetim) · harf şeridi · masaüstünde boyutlanan üç bölme · alan seçici · İlişki hafızası paneli · Düzen'deki risk sırası ve bağımsız teyit · dört ayrı kaynak işlemi · asistan yetki kartı.

**Zaten çözülmüş, istenmiyor:** asistanın alan bazında yetkisi ve kesilmesi · kurumsal kaynağın ayrılınca kaldırılması · üyesi olunmayan alanın hiç görünmemesi · silmeden önce kapsamın gösterilmesi · kritik değişiklikte bağımsız teyit · çevrimdışı kayıt.

| # | İstek ve bugünkü durum | Nereye | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| C1 | Dışarıdan **kişiyi aç** ve **kişi seç** (seçip geri dön). *Kart ve arama var; dışarıdan açma ve sonucu döndürme yok* | Var olan kart ve arama | ERP, CRM, AI Mail ve Dosya Talep Odası muhatap seçer | B | K kısmen |
| C2 | Not yazarken **nereye kaydedildiği**: "Atlas Yapı alanına kaydedilir · kurumun verisi". *Yeni kişi formunda var, nota eklerken iki tasarımda da yok* | Not kutusunda Kaydet'in solu | Kartta alan etiketi var, not yazarken yok. 20 Aralık'ta istenmişti: bağlam not ekranında görünür ve sonradan değişmez | A | K |
| C3 | **E-posta** düğmesi AI Mail'in yeni iletisini açar (M3); AI Mail yoksa cihazın uygulaması. *Düğme var, bağlantı yok* | Var olan düğme | İki uygulamanın doğal buluşma yeri | C | Ö |
| C4 | Kurulumda "Rebirth kimliğin" → **Rebirth Hesabın**. *İki tasarımda da eski ad* | Kurulum 1. adım; yalnız metin | Giriş hesabının ortak adı; "Identity" ile karışıyor | C (tek sözcük) | K sözlük |
| C5 | Dışarıdan **numara ya da adresle bul** | Ekran değil, davranış | Destek Masası'nda arayanı tanımak; yalnız kurum alanında arar | C | Ö |
| C6 | Kurum alanındaki kişide **CRM'de aç · Cari kartı aç · Destek talepleri** | "Kaynak ve işlemler" kutusu | Prototip cari bilgisini V1 dışında tutuyor; bu karar korunur | C | K |
| C7 | Çevrimdışında kurumsal bilgi **son eşitleme saatiyle** görünür; süresi dolunca kilitlenir. Bakiye "Bağlantı gerekli" yazar | C6 ile birlikte | Eski bilgi güncel, boş alan sıfır sanılmasın | A (kurumsal çevrimdışı veri sunulursa); bakiye C | K |
| C8 | Nottaki **ödeme sözü** cari karta aday gider | Düzen'deki öneri kartı | §1.4; cari bilgisi V1 dışında olduğu için sonra | C; sahiplik kuralı A | K |

**Sınır:** C1 ve C5 öteki uygulamalara **kişisel** alandan sonuç vermez; "böyle biri var" da demez (K, Y).

**C7'nin koşulu:** İlk sürüm şirket bilgisini çevrimdışı gösterecekse yetki süresi, iptal ve türetilen özetlerin kapanması o sürümün **ön koşuludur**. Göstermeyecekse sonraya kalır.

**C9 · Tek insan, birden çok ilişki: büyük ölçüde karşılanmış.** Kartta bağlı kayıt kutusu var: "… alanında da kaydı var. Notlar ve bağlar kendi alanında kalır. *Yan yana aç · Bağı ayır*". Erişilemeyen alanın varlığını söylemiyor. Ayrı ilişki sekmesi **istenmez**. Tek açık nokta: tek bir alan seçiliyken öteki alandaki kayıt görünmüyor; oraya nasıl geçileceğini ürünün tasarımcısı değerlendirir (C).

---

<a id="identity"></a>

## 5. AI Identity

Parola yöneticisi değil; dijital kimlik, güvenlik ve süreklilik ürünüdür. Aşağıdaki sınırlar ayrı ayrı korunur (K):

| Konu | Sahibi |
|---|---|
| Kullanıcının ortak kimliği | Rebirth Hesabı |
| Oturum açma | Login |
| Kurumsal üyelik, rol ve yetki | Yönetim Merkezi |
| Kişi ve kuruluş kayıtları | Kişi ve Kuruluş Hizmeti |
| Dijital erişim, parola, kasa ve izole giriş | **AI Identity** |
| Resmî API bağlantısı | Entegrasyon Merkezi |
| Teknik bağlantı sırları | Gizli Anahtarlar |
| Kurumsal işlem onayı | Karar ve Onay · Otomasyon hizmeti |

Bir ajana işlem onayı vermek kasayı açmaz; kasayı açmak da ajana onay vermez. Rebirth Hesabı açmak için AI Identity **gerekmez**.

**Korunacak özgün yanlar:** liste ve ayrıntı kartı · alan seçici · kilit düğmesi · kodun süre sayacı · Identity Graph ve erişim provası · erişim kaybı ile hesabın ele geçirilmesinin **ayrı** değerlendirilmesi · kanıtın kaynağı ve güncelliği · olay müdahalesi · seyahat modu · acil erişim ve dijital miras · çalışan ayrılınca kurumsal devir · telefon alt çubuğu (Genel, Hesaplar, Kodlar, Güvenlik, Graph).

**Yeni tasarıma geçerken:** seyahat, kurtarma ve olay ekranları laboratuvar sürümünde var. Yeni ekranlar bunları kapsamalı; ekran yenilenirken yetenek düşmez.

**Zaten çözülmüş, istenmiyor:** `Ctrl K` hızlı erişim · "Sırlar arama dizinine girmez" · Hub, HR, WORK, Meridian ve Rebirth AI için izinli bağlayıcı kataloğu.

| # | İstek | Nereye | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| I1 | O1 çıkışı **kasa kilitliyken de** çalışır; kasayı açmaz | Kilit düğmesinin yanı | Oturum ile kasa ayrıdır (K) | A | K |
| I2 | Ekosistem araması ve AI Asistan **kasadaki hiçbir kaydın adını** göstermez; "AI Identity'de ara" sunar | Öteki uygulamaların araması | Hangi sitelere üye olunduğu da özel bilgidir | A | Ö; var olan ilkenin devamı |
| I3 | **Ajan izin isteği** kartı ayrı ayrı yazar: ajan · hedef · hesap · işlem · kapsam · süre · var olan yetki · gerekiyorsa bağımsız insan onayı. *İzin ver · Reddet* | Dışarıdan açılan tek kart | Meridian ve öteki ajanlar buraya gelir. Bağlantı adresi sır ya da hesap adı taşımaz; izin işlem anında yeniden doğrulanır | B; izin denetimi A | K |
| I4 | Bildirimde **sır ve hesap adı yok**: "Kasanızda incelenecek bir konu var" | Bildirim Merkezi'ne giden metin | Kilit ekranında görünür | A | K |
| I5 | Kurumsal kasada **şirket adı**; ayrılan çalışanda "yenilenecek parolalar" | Alan seçici; güvenlik listesi | Yönetim Merkezi'nin iş devrine bağlanır. Liste yalnız yetkili kapsamda görünür; kişisel kasaya erişim vermez | A (kurumsal kasa açılırsa) | K |
| I6 | Türkçe arayüzde Türkçe bölüm adları. **Identity Graph** ürün adı olarak kalır | Yalnız metin; sıra değişmez | "Migration Intelligence", "Recovery Center" gibi adlar Türkçe menüde İngilizce | C | Ö |
| I7 | Laboratuvar bölümleri son kullanıcıda görünmez | "Uzman modülleri": Release Integrity, Üretim ve Kabul Merkezi, Deneyim ve kabul, Service & Operations | Laboratuvar kabuğunun ayrılması 17 Aralık'ta kendi tasarım turunda da istenmişti | C | K |
| I8 | Yeni kayıtta **kasa seçimi**: Kişisel · Aile · Proje · Kurumsal; sahibi yazar | Yeni kayıt penceresi; alan seçici | Bugün liste yalnız "Kişisel" ve "İş" süzgeci gösteriyor. Sahiplik baştan belli olmalı (§1.4) | A | K |
| I9 | **Rebirth Hesabı ile giriş**, ardından ayrı kasa kilidi | Giriş ve kilit ekranı; "Bağımsız Identity alanı" yazısının yerine hesap adı | Kendi hesap sistemi geçiciydi (§1.4) | B; oturum ve kasa ayrımı A | K |
| I10 | Doğrulama kodunun yeri hesap bazında: **bu kartta** ya da **ayrı uygulamada** | Hesap kartının Güvenlik sekmesi | Seçim kullanıcınındır; varsayılanı açık karar | C | K |

**Sınır:** Hiçbir uygulama parolayı ya da kodu **okuyamaz**; giriş yaptırır ve sonucu alır (K).

---

<a id="drive"></a>

## 6. AI Files · Tasarım notları

Bağımsız AI Files tasarlanırken kullanılacak notlardır. **Yön:** genel bir bulut diski değil, dosyanın işte nerede ve hangi sürümle kullanıldığını bilen uygulama. Bu yüzden sağ paneldeki kullanım ve sürüm bilgisi süs değil, ürünün kendisidir; daraltılsa da kaybolmaz. Tezgâh'taki **Dosyalar ve medya** penceresi kalır; iki yüz aynı dosyaları, aynı adları ve aynı sırayı kullanır.

**Kim neyin sahibi? (K)**

| Ortak dosya hizmeti (giriş kapısı yok, ortak ekranları var) | AI Files (uygulama) |
|---|---|
| Dosya kimliği, sürüm, izin, kullanım kaydı, tarama, saklama ve imha, depolama hedefi. Ortak seçici, kaydın dosya paneli ve dış teslim ekranı | Gezgin, arama, Dosya Kâhyası, karşılaştırma, soy ağacı ve zaman görünümü, paylaşım ve talep odası ekranları |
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
| **İş** grubu | ERP'ye **bağlı değildir**: HR, Destek ya da MRP kayıtlarındaki dosyalar da buradadır. Yalnız Eksik dayanaklar ve Toplu görsel eşleme kendi yetenek ve yetkisini ister |
| Arama | Klasör içi arama yerinde kalır. Üst çubuktaki arama **içeriğe** bakar ve sonuçta sayfayı ya da çizimin yerini gösterir (K) |
| İki klasör yan yana | Tezgâh'ta ikinci pencere var; burada **Yanda aç** (Ö) |
| Telefon | `Son kullanılan · Dosyalar · + · Paylaşılan · Ara`; `+`: Fotoğraf çek · Belge tara · Dosya yükle. Eşleme ve dayanak işleri masaüstünde daha rahattır; telefonda **yasak değildir** (Ö) |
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

### 6.5 22 Aralık'ta kesinleşenler ekranda nasıl görünür?

Kuralların tamamı [davranış sözleşmesindedir](https://github.com/RebirthEcosystem/rebirth-ai-apps/blob/main/ai-files/integrations/behavior-contract.md); burada yalnız ekrana yansıyanlar var. **Yeni sabit menü istenmez.**

| Yer | Ekranda (sözleşme maddesi) |
|---|---|
| **Gelenler** | Kişisel ve şirket Gelenler'i ayrıdır; sahibi yüklerken yazar. Şirketinkini, kitaplık kuralı açmadıkça yalnız yükleyen görür; yönetici ad, sayı ve boyut da görmez. Ayrılan çalışanın dosyaları yetkili kurtarmaya girer; yöntemi açık (32–34) |
| **Kullanım satırı** | Üç ayrı bilgi: kip · durum (etkin, sona erdi, kaldırıldı) · koruma nedenleri. Neden birden çok olabilir; biri bitince ötekiler sürer (14–15) |
| **Uyarılar** | **Kapsam eksik** ile **bozuk kullanım kaydı** ayrı iletilerdir; ikincisi inceleme açar (12) |
| **Şirkete geçiş** | Devirde yalnız seçilen sürüm geçer; eski kişisel sürümlerin adı ve sayısı şirkete görünmez. Geçici referans kesinleşmiş kayda dayanak olamaz (35–37) |
| **İmha** | Gizli kullanım da hukuki koruma da aynı iletiyi verir: "Bu dosya korunduğu için şu anda çöpe taşınamaz. İnceleme isteyebilirsiniz." Yedek, bağımsız türev ve dış kopya ayrı satırdır; imha kanıtı Denetim'den de okunur (22–24, 39) |
| **Hibrit ve dış depolama** | Ayrı durumlar: düğüme ulaşılıyor mu · önizleme var mı · bulutta ne görünebilir · şifreli aktarım açık mı. "Doğrudan indirme" ile aktarım karıştırılmaz (42–46) |
| **Dış teslim** | Davetli yalnız istenen dosyayı yükler; uygulamanın gerisini görmez (3) |
| **Arama** | Ad, etiket ve okunmuş metin model olmadan aranır; görsel arama ve karşılaştırma ayrıdır. Yapay zekâ kapalıyken gezgin tam çalışır |

### 6.6 Çizilecek ekranlar

Gezgin (dolu, boş, kişisel) · Dosya ayrıntısı · Seçim kipi · Gelenler ve öneriler · Yeni sürüm ve etki önizlemesi · Zaman Çizgisi · Karşılaştırma · Paylaş · Talep odası (sahibi ve yükleyen dış kişi) · Arama sonucu · Çöp ve hukuki koruma · Olağandışı hareket ve kurtarma · Ayarlar · Telefonda gezgin ve önizleme.

### 6.7 Ad

**Kullanım defteri.** 20 Aralık konuşmasında ve katalogda bu ad kullanıldı; prototipteki "Kullanım haritası" başlığı ona uyar.

**Sınır:** Saklama süresi, imha ve hukuki koruma ortak dosya hizmetinindir; AI Files gösterir. Hiçbir uygulama dosya eklerken AI Files'ın açılmasını istemez (K).

---

## 7. İşaretleme listesi

Her satıra **Yapılır · Sonra · Uymaz (nedeni)** yazılır. "Uymaz" geçerli bir yanıttır.

| Ürün | A · Güvenlik ve sahiplik | B · Ekosistem bağlantısı | C · Faydalı ve sonrası |
|---|---|---|---|
| Üçü | O4 | O1 · O2 · O3 | O5 |
| AI Mail | §3.1'in tamamı · M16 · M4 (M3 ile) · M9 (kurumsal hesap açılırsa) | M1 · M2 · M3 · M5 · M10 | M6 · M7 · M8 · M11 · M12 · M13 · M14 · M15'in yeni parçaları · M17 · M18 |
| AI Contacts | C2 · C7 (kurumsal çevrimdışı veri sunulursa) | C1 | C3 · C4 · C5 · C6 · C8 · C9'un açık noktası |
| AI Identity | I1 · I2 · I4 · I8 · I5 (kurumsal kasa açılırsa) | I3 · I9 | I6 · I7 · I10 |

M10, C8, I3 ve I9'un **sahiplik ve yetki kuralı** A'dır; bağlantının yapılması B ya da C'dir. AI Identity'nin kendi güvenlik kabul kapıları (G1–G4) bu tablodan bağımsızdır.

O2 ve O3 öteki uygulamalar çalışmaya başlayınca anlam kazanır; tasarımda yeri ayrılır, bağlanması sonra yapılabilir.

## 8. Öteki ürünler bu dördünü nasıl çağırır?

**Uygulama kullanılamıyorsa** sağ sütun geçerlidir; düğme bozuk ya da boş kalmaz. AI Files ayrıca satın alınmaz; onda bu sütun "tam uygulama o an açılamıyorsa" demektir.

| Öteki ekrandaki düğme | Açılan | Uygulama yoksa |
|---|---|---|
| E-posta yaz | AI Mail yeni ileti (M3) | İletişim Merkezi'nin gönderim penceresi; o da yoksa cihazın e-posta uygulaması. Cihaza yalnız alıcı ve konu geçer; kayıt bağlamı ve kurumsal ek **kendiliğinden gitmez** |
| Kişiyi aç | AI Contacts kartı (C1) | Ortak Kişi ve Kuruluş kartı |
| Dosya ekle | Ortak seçim kipi | Aynısı; ortak dosya hizmetindedir |
| AI Files'ta aç | AI Files, aynı klasör | Kaydın dosya paneli ya da izinli Tezgâh penceresi; ikisi de yoksa düğme çizilmez |
| Ajan bu hesabı kullansın | AI Identity izin kartı (I3) | Yalnız resmî API bağlantısı: Bağlantılarım |

## 9. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü.

| Kullanıcı | Senaryo | Sonuç |
|---|---|---|
| Yalnız AI Mail kullanan kişi | Şirketi ve ERP'si yok | İşe dönüştür'de yalnız kullanabildikleri görünür; hiçbiri yoksa düğme çizilmez |
| Deneyimli operasyon çalışanı | ERP'den e-posta yazıp teklife dönmek | M3 ve O2. **Risk:** gönderen seçimi zorunlu, bu yüzden bir adım fazladır; kaydın şirketine ait hesaplar üstte sıralanırsa hızlanır |
| Kurumsal yönetici | Çalışan ayrılıyor | Kişisel kutu, rehber ve kasa kişide; kurumsal olanlar **her ürünün kendi devir ya da kurtarma süreciyle** geçer. Yönetici içerikleri bu yetkiyle okuyamaz (K) |
| Yapay zekâya iş devreden | Ajan kargo paneline girecek | I3 kartı; parola ajana gitmez |

## 10. Tur 6 sonucu

ChatGPT yedi soruyu yanıtladı; yaklaşım mutabık, yeni şablon istenmiyor.

**Tek düzeltmem:** M12'de alıcının güncel görevi AI Contacts'tan değil **Kişi ve Kuruluş Hizmeti**'nden gelir. `ai-mail.md` böyle yazıyor ve C21 kararı da kişilerin tarihli ilişkilerini ortak hizmete veriyor. AI Contacts olmadan da çalışır.

**Açık kalanlar (bu çalışmayı durdurmaz):**

| Konu | Kim kapatır? |
|---|---|
| AI Contacts'ta esas alınacak tasarım ve teknik fizibilite | Mustafa ve ürünün geliştiricisi |
| AI Identity UI-02.2'nin nihai kabulü, UI-03'ün kapsamı | Mustafa ve ürünün geliştiricisi |
| Doğrulama kodunun varsayılan yeri (I10) | Ürün kararı |
| Ayrılan çalışanın Gelenler'inin kurtarma yöntemi | Ürün kararı |
| Posta özeti ile Komuta merkezi adı | Kapandı: ana ekran **Komuta merkezi**, içindeki son 24 saat bölümü **Posta özeti**; mevcut tasarım değişmez |

## 11. Katalog sayfalarına sonra işlenecekler

**İşlendi (23 Aralık).** Bu listedeki maddeler katalog sayfalarına aktarıldı. Ana ekranın adı **Komuta merkezi**, içindeki bölüm **Posta özeti** (23 Aralık).

- `ai-mail.md`: ana ekran **Komuta merkezi**, içinde **Posta özeti** ve Karar Masası (§3.2). İşlendi, 23 Aralık.
- ~~`ai-files.md`: "Gözat" düğmesinin açtığı ekranın sahibi.~~ 22 Aralık'ta düzeltildi: ortak seçici.
- `ai-identity.md`: ekosistem araması kasadaki adları göstermez (I2 kabul edilirse).
