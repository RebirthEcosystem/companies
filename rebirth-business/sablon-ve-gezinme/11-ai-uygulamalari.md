# AI uygulamaları · Ekleme istekleri · Taslak 1

21 Aralık 2026 · Tur 6. Çalışma belgesi; bu klasör dışında hiçbir depoya aktarılmaz. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.4'e dayanır.

**Kapsam:** [AI Mail](#mail) · [AI Contacts](#contacts) · [AI Drive](#drive) · [AI Identity](#identity).

> **Bu belge ötekilerden farklıdır (Mustafa'nın yönü, kural P11).** Bu dört uygulama kendi şablonuyla geliştirildi ve büyük ölçüde tamamlandı. Baştan şablon değiştirmeleri istenmez. Belge gezinme tarif etmez; yalnız **ekosisteme bağlanmak için eklenmesini istediklerimizi** ve **dokunulmayacakları** yazar.

---

## 1. Nasıl okunur?

### 1.1 Dört kural

1. Her istek **eklemedir**: var olan bir çubuğa, menüye ya da karta girer; var olanı yerinden oynatmaz.
2. Ürün aynı işi başka yolla zaten yapıyorsa istek **karşılanmıştır**; yeniden yapılmaz.
3. "Nereye" sütunu öneridir. Ürün ekibi kendi yerleşimine daha uygun bir yer seçebilir.
4. Bir istek şablonu bozmadan yapılamıyorsa **yapılmaz**, nedeni buraya yazılır.

| Öncelik | Anlamı |
|---|---|
| **Gerekli** | Yoksa güvenlik açığı oluşur ya da uygulama ekosistemden kopuk kalır |
| **Faydalı** | İki uygulama arasında elle yapılan bir işi kaldırır |
| **Sonra** | İlk sürümden sonra |

### 1.2 Neye baktım?

| Ürün | Görebildiğim | Göremediğim |
|---|---|---|
| AI Identity | Depodaki 0.34.0 laboratuvar sürümü; ekranları çalıştırıldı | Yayımlanmış ürün. Depo kendini "private lab preview" diye tanımlıyor |
| AI Mail | Design Lab'in **yeniden kurduğu örnek** (`mail.html`) ve Companies sayfası | Gerçek uygulama. Atlas: ekosistem depolarının dışında geliştiriliyor |
| AI Contacts | Companies sayfası; Design Lab geçiş notları | Gerçek uygulama (aynı neden) |
| AI Drive | Design Lab'deki Dosyalar ve Gezgin prototipinin kaynak kodu; Companies sayfası | Ayrı bir AI Drive uygulaması |

Bu yüzden AI Mail ve AI Contacts isteklerinin bir kısmı üründe **zaten var olabilir**. Bölüm 7'deki liste bunu ürün ekibinin işaretlemesi içindir.

### 1.3 Dokunulmayacaklar

Yerleşim ve bölmeler · menü sırası ve adları · renk, tema ve yazı · telefon alt çubuğu · tek harfli kısayollar · ana ekran. Dört kuralın dışında kalan ortak kurallar (dört yuva, Tezgâh, sol gezinme düzeni, profil önerisi) bu ürünler için **geçerli değildir**.

---

## 2. Dördüne ortak istekler

| # | İstek | Nereye | Neden | Öncelik |
|---|---|---|---|---|
| O1 | **Ekosisteme çıkış yolu:** uygulamalar (Hub), bildirimler, Rebirth Hesabı | Var olan üst çubuğun sonuna ya da hesap menüsüne. Telefonda yalnız profil ekranına; alt çubuğa girmez | Kullanıcı ERP'den gelip geri dönebilmeli | Gerekli |
| O2 | **Geldiğin kayda dön:** "‹ T-826 teklifi" | Başlığın üstünde tek satır; yalnız başka uygulamadan gelindiyse | Bağlam kaybolmasın (U4) | Gerekli |
| O3 | **Doğrudan bağlantı:** belirli bir kaydı açan adres | Ekran değil, davranış. Yetki açılışta yeniden denetlenir; yetki yoksa kaydın adı yazmaz | Öteki uygulamaların "aç" düğmeleri buna dayanır | Gerekli |
| O4 | **Şirketsiz tam çalışma:** şirketi olmayan kullanıcıda şirket çipi, ERP ya da "edinilebilir" düğmesi çizilmez | — | Dördü de kişisel hesapla başlar (K) | Gerekli |
| O5 | **İlgili uygulamalar:** kayıttan ERP, CRM, WORK, Destek'e geçiş | Var olan "daha fazla" menüsü; yalnız edinilmiş ve yetkili olunan (K3) | Tek yerden devam | Faydalı |
| O6 | `Ctrl K` içinde **Home** ve **İşlerim** satırları | Var olan komut listesinin sonu. `Ctrl K` yoksa yeni palet istenmez | Klavye kullanıcısı için O1'in kısa yolu | Faydalı |
| O7 | Ortak AI Asistan | **Ayrı düğme istenmez.** Üründe kendi asistanı varsa (Dosya Kâhyası, Rehber Kâhyası) o kalır | İki asistan yan yana karışıklık yaratır | — |

**Bildirim sayısı iki yerde tutulmaz:** uygulamanın kendi sayacı (okunmamış ileti) kalır; ortak bildirim ayrı simgedir.

---

<a id="mail"></a>

## 3. AI Mail

**Korunacak özgün yanlar:** klasör ve hesapların doğrudan solda olması · liste ve okuma bölmesi · `J K R E C` · taslak rafı · Posta özeti · Karar Masası · Söz Defteri · gölge modu ve yetki haritası.

| # | İstek | Nereye | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| M1 | **İşe dönüştür ▾**: Sipariş taslağı · Fırsat · Destek talebi · Dosyayı kaydet · WORK görevi | İletinin var olan eylem çubuğu; tek düğme, altında liste | E-postadan iş kaydına elle kopyalama bitsin. Taslağı hedef uygulamada yetkili kesinleştirir | Gerekli | K |
| M2 | İletide **"Bundan doğan kayıt"** çipi: "Sipariş taslağı · ERP'de aç" | İletinin başlık satırı | Aynı ileti iki kez siparişe dönmesin | Gerekli | Ö |
| M3 | Dışarıdan **yeni ileti aç**: alıcı, konu ve bağlı kayıt dolu gelir | Var olan yazma penceresi | ERP, CRM ve kişi kartındaki "E-posta yaz" | Gerekli | Ö |
| M4 | Gönderen hesabın şirketi, gelinen kaydın şirketinden farklıysa **uyarı** | Yazma penceresinde Gönderen'in altı | Yanlış şirket adına gönderim | Gerekli | K kural |
| M5 | Kişi adına tıklayınca **kişi kartı** | Var olan kişi ipucu; AI Contacts varsa orada, yoksa ortak Kişi ve Kuruluş kartı | Kişinin güncel görevi (K) | Faydalı | K |
| M6 | Söz Defteri'nde **WORK görevine bağla** | Söz satırının menüsü | Yalnız bağlanan söz İşlerim'de görünür (K) | Faydalı | K |
| M7 | Ekte **Dosya Kâhyası kontrolü** | Gönderim öncesi son kontrolün içinde bir satır | Gizli sayfa ya da eski fiyat listesi dışarı çıkmasın | Faydalı | K |
| M8 | Kaydın yazışmalarını veren **salt okunur liste**: "Bu teklifin yazışmaları" | Mail'de ekran değil; öteki uygulamanın yan panelinde görünür, yalnız kendi kutumdakiler | Teklif ekranından çıkmadan bakmak | Sonra | Ö |

**Yapılmayacak:** Karar Masası'nı İşlerim'e taşımak. Karar Masası postanın kendi kararlarıdır; İşlerim'e yalnız atanan inceleme ve WORK'e bağlı söz düşer (K).
**Banka bilgisi değişikliği** iletisinde "İşe dönüştür" listesi ERP cari kartını düzenleme seçeneği **sunmaz** (K).

---

<a id="contacts"></a>

## 4. AI Contacts

**Korunacak özgün yanlar:** telefon öncelikli tek el kullanımı · harf şeridi · masaüstünde üç bölme · tek arama alanındaki Kişiler, Bağlam, Kuruluşlar, Eylemler · ilişki hafızası · Rehber Kâhyası · röntgen.

| # | İstek | Nereye | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| C1 | Dışarıdan **kişiyi aç** ve **kişi seç** (seçip geri dön) | Var olan kişi kartı ve arama ekranı | ERP, CRM ve Dosya Talep Odası'nın muhatap seçmesi | Gerekli | K kısmen |
| C2 | Not yazarken **hafızanın sahibi** her zaman görünür: "Kişisel" ya da "KontrolSoft" | Not alanının üstü | Kurumsal not şirkette, kişisel not kişide kalır (K) | Gerekli | K |
| C3 | Kurumsal ilişkide **CRM'de aç · Cari kartı aç · Destek talepleri** | İlişki seçiliyken var olan "daha fazla" | Karttan işe geçiş; yalnız yetkili olunan | Faydalı | K |
| C4 | Görüşme notundan çıkan önerilerde **hedef** yazar: "WORK görevi", "CRM notu", "Kişisel hatırlatma" | Var olan öneri kartları | Kullanıcı kaydın nereye gideceğini bilsin | Faydalı | K kısmen |
| C5 | Dışarıdan **numara ya da adresle bul** | Ekran değil, davranış | Destek Masası'nda arayanı tanımak; yalnız kurumsal kayıtta arar | Faydalı | Ö |
| C6 | Bakiye alanında **Bağlantı gerekli** | Var olan alan | Boş alan sıfır sanılmasın | Gerekli | K |

**Sınır:** C1 ve C5 öteki uygulamalara **kişisel** rehberden sonuç vermez. "Böyle biri kişisel rehberde var" bilgisi de verilmez (K, Y).
AI Contacts edinilmemişse öteki uygulamalar ortak Kişi ve Kuruluş kartını açar; hiçbir ekran AI Contacts'a bağımlı değildir (K4).

---

<a id="drive"></a>

## 5. AI Drive

**Korunacak özgün yanlar:** klasör ağacı ve adres çubuğu · beş görünüm · dosya gezgini alışkanlıkları (`F2` ad değiştir, kes, kopyala, yapıştır, sürükle bırak) · sağ tık menüsü · Kullanım defteri · Zaman Çizgisi · Dosya Soy Ağacı.

| # | İstek | Nereye | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| D1 | **Seçim kipi** bütün uygulamalarda aynı: "Bu dosyayı kullan" ve geri dön | Prototipte var; aynen korunur | CMS, Mail, LMS, Destek ek almak için ayrı pencere yapmasın | Gerekli | K PR |
| D2 | Kullanım defterinden **kaydı aç** | Var olan kullanım satırı | "Nerede kullanılıyor?" sorusundan işin kendisine | Gerekli | K |
| D3 | Dışarıdan **kaydın klasörünü aç** | Var olan gezgin; O2 satırıyla | Uygulama içi dosyalardan "AI Drive'da aç" (karar 3) | Gerekli | K |
| D4 | Kişisel dosya kurumsal kayda bağlanırken üç seçenek: **Şirkete devret · Kurumsal kopya · Geçici referans** | Seçim kipinin son adımı | Çalışan ayrılınca dayanak kaybolmasın | Gerekli | K |
| D5 | Yeni sürüm yüklenince **etki önizlemesi** açılır | Var olan yükleme akışının sonu; kullanım yoksa açılmaz | Canlı sayfa ve ders fark edilmeden değişmesin | Faydalı | K |
| D6 | Dosya Talep Odası'nda inceleme **İşlerim**'e düşer; bağlantı odayı açar | Ekran değil, davranış | Teslim alınan belge beklemesin | Faydalı | K |
| D7 | Şirketin kitaplığında **şirket adı** görünür | Kitaplık başlığı | Birden çok şirketle çalışanda yanlış yere yükleme | Faydalı | Ö |

**Sınır:** Saklama süresi, imha ve hukuki koruma Drive Hizmeti'nindir; AI Drive bunları gösterir. Hiçbir uygulama dosya eklemek için AI Drive edinmeyi istemez (K).

---

<a id="identity"></a>

## 6. AI Identity

**Korunacak özgün yanlar:** koyu ve sessiz görünüm · liste ve ayrıntı kartı · kasa seçici · kilit düğmesi · kodun süre sayacı · Identity Graph ve erişim kaybı provası · telefon alt çubuğu (Genel, Hesaplar, Kodlar, Güvenlik, Graph).

Laboratuvar sürümünde **zaten olanlar**, yeniden istenmez: `Ctrl K` hızlı erişim · "Sırlar arama dizinine girmez" ilkesi · Hub, HR, WORK, Meridian ve Rebirth AI için izinli bağlayıcı kataloğu.

| # | İstek | Nereye | Neden | Öncelik | Kaynak |
|---|---|---|---|---|---|
| I1 | O1 çıkış yolu **kasa kilitliyken de** çalışır; kasayı açmaz | Üst çubuktaki kilit düğmesinin yanı ya da alttaki hesap alanı | Oturum ile kasa ayrıdır (K). Görülen sürümde Hub ve bildirim yolu yok | Gerekli | K |
| I2 | Ekosistem araması ve AI Asistan **kasadaki hiçbir kaydın adını** göstermez; "AI Identity'de ara" satırı sunar | Öteki uygulamaların arama sonucu | Hangi sitelere üye olunduğu da özel bilgidir | Gerekli | Ö; K ilkesiyle uyumlu |
| I3 | **Ajan izin isteği** ekranı: hangi ajan, hangi hesap, hangi işlem, ne kadar süre. *İzin ver · Reddet* | Dışarıdan açılan tek kart; geçmişi var olan paylaşım ya da ajan bölümünde | Meridian ve öteki ajanlar buraya gelir | Gerekli | K |
| I4 | Bildirimlerde **sır ve hesap adı yok**: "Kasanızda incelenecek bir konu var" | Bildirim Merkezi'ne giden metin | Kilit ekranında görünür | Gerekli | K |
| I5 | Kurumsal kasada **şirket adı**; ayrılan çalışanda "yenilenecek parolalar" listesi | Kasa seçici; var olan güvenlik listesi | Yönetim Merkezi'nin iş devrine bağlanır | Faydalı | K |
| I6 | Arayüz dili seçilince menü adları da o dilde | Yalnız metin; menü sırası değişmez | Türkçe arayüzde "Migration Intelligence", "Recovery Center" yazıyor; Companies "Dijital kimlik haritası", "Erişim Kaybı Provası" diyor | Faydalı | K ad |
| I7 | Laboratuvar bölümleri son kullanıcıda görünmez: Release Integrity, Üretim ve Kabul Merkezi, Deneyim ve kabul, Service & Operations | "Uzman modülleri" listesi | Kullanıcının işi değil; büyük olasılıkla zaten planlı | Faydalı | Ö |

**Sınır:** Hiçbir uygulama parolayı ya da kodu AI Identity'den **okuyamaz**; giriş yaptırır ve sonucu alır (K).

---

## 7. Ürün ekipleri için işaretleme listesi

Her satıra **Var · Yapılır · Uymaz (nedeni)** yazılır. "Uymaz" geçerli bir yanıttır.

| Ürün | Gerekli | Faydalı | Sonra |
|---|---|---|---|
| Dördü | O1 · O2 · O3 · O4 | O5 · O6 | — |
| AI Mail | M1 · M2 · M3 · M4 | M5 · M6 · M7 | M8 |
| AI Contacts | C1 · C2 · C6 | C3 · C4 · C5 | — |
| AI Drive | D1 · D2 · D3 · D4 | D5 · D6 · D7 | — |
| AI Identity | I1 · I2 · I3 · I4 | I5 · I6 · I7 | — |

## 8. Öteki ürünler bu dördünü nasıl çağırır?

Bu tablo ERP, CRM ve öteki ekranları yapanlar içindir. **Uygulama edinilmemişse** sağ sütun geçerlidir; düğme bozuk ya da boş kalmaz.

| Öteki ekrandaki düğme | Açılan | Uygulama yoksa |
|---|---|---|
| E-posta yaz | AI Mail yazma penceresi (M3) | İletişim Merkezi'nin gönderim penceresi; o da yoksa cihazın e-posta uygulaması |
| Kişiyi aç | AI Contacts kartı (C1) | Ortak Kişi ve Kuruluş kartı |
| Dosya ekle | Ortak seçim kipi (D1) | Aynısı; Drive Hizmeti'ndedir |
| AI Drive'da aç | Gezgin (D3) | Düğme çizilmez |
| Ajan bu hesabı kullansın | AI Identity izin kartı (I3) | Yalnız resmî API bağlantısı: Bağlantılarım |

## 9. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü.

| Kullanıcı | Senaryo | Sonuç |
|---|---|---|
| Yalnız AI Mail kullanan kişi | Şirketi yok, ERP yok | O4: ekosistem düğmeleri yük olmaz; "İşe dönüştür"de yalnız kullanabildikleri görünür, hiçbiri yoksa düğme çizilmez |
| Deneyimli operasyon çalışanı | ERP'den e-posta yazıp teklife dönmek | M3 ve O2. **Risk:** iki uygulama iki sekmede açılırsa dönüş satırı işe yaramaz; aynı sekme mi, yeni sekme mi Tur 8'de kesinleşir |
| Kurumsal yönetici | Çalışan ayrılıyor | Kişisel kutu, rehber ve kasa kişide; kurumsal olanlar devredilir (K) |
| Yapay zekâya iş devreden | Ajan kargo paneline girecek | I3 kartı; parola ajana gitmez |

## 10. Değerlendirme için sorular

1. **P11 ve §1.1:** "Yalnız ekleme" ilkesi yeterince sıkı mı? Zorunlu saydığımız dört şey (yetki, ortak kayıt, geçiş, çıkış yolu) doğru mu?
2. **§2 O1:** Telefonda çıkış yolunun yalnız profil ekranında olması yeterli mi?
3. **§2 O7:** Bu dört uygulamada ortak AI Asistan düğmesini istememek doğru mu, yoksa ekosistem tutarlılığı için gerekli mi?
4. **§3 M1–M2:** "İşe dönüştür" AI Mail'in özgün akışını bozar mı? Karar Masası ile çakışır mı?
5. **§6 I2:** Kasadaki kayıt adlarını ekosistem aramasına hiç vermemek fazla mı katı?
6. **§8:** "Uygulama yoksa" sütununda eksik bir yol var mı?
7. Gerekli saydıklarımdan **ilk sürümü geciktirmeye değmeyen** var mı?

## 11. Katalog sayfalarına sonra işlenecekler

- `ai-drive.md`: ERP, mail ve öteki uygulamalardaki "Gözat"ın Drive Hizmeti'nin ortak seçim kipi olduğu; "AI Drive'ı seçim için açar" cümlesi AI Drive gerekiyormuş gibi okunuyor.
- `ai-identity.md`: ekosistem aramasının kasadaki adları göstermediği (I2 kabul edilirse).
- `ai-mail.md`: iletiden doğan kaydın iletide görünmesi (M2 kabul edilirse).
