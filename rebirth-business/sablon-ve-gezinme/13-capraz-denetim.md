# Çapraz denetim · Taslak 3

Taslak 3 (23 Aralık): telefon tablosu, kısa kodlar, yollar ve açık kalanlar yeni kararlarla eşitlendi. Bölüm 1 ve 9 22 Aralık'ın kaydıdır, değiştirilmedi.

26 Aralık 2026 · Tur 8; ChatGPT değerlendirmesi işlendi, sonuçlar bölüm 9'da. 00, 01 ve 03–12 birlikte okundu (02 tarihseldir); birbirini tutmayan yerler ilgili belgede **düzeltildi**. Bu belge neyin değiştiğini, neyin denetlendiğini ve neyin açık kaldığını yazar. Prototip işi [14](14-prototip-briefi.md)'tedir.

**Sınır:** Denetim kâğıt üzerindedir. Kullanıcı testi, gerçek klavye ve tarayıcı sınaması yapılmadı.

## 1. Bulunan ve düzeltilen tutarsızlıklar

| # | Bulgu | Sonuç | Yer |
|---|---|---|---|
| D1 | Üç merkez 12'de Hub'da, 06'nın Hub tablosunda yoktu | Eklendi; görünürlük yetenek, yetki ve profile bağlı | 06 §7 |
| D2 | 07'nin sınaması hazır rolü "bütün şirket kapsamıyla" veriyor, §3.1 bunu yasaklıyordu | Sınama düzeltildi | 07 §10 |
| D3 | ERP'de "Yazdır", katalogda ve 12'de "Çıktı al" | **Çıktı al** | 03 §6, §8 |
| D4 | 12 "Listedeki İçe aktar" diyor, ERP liste araç çubuğunda yoktu | Eklendi | 03 §6 |
| D5 | Yalın "iş emri" yasak, ama Servis ve MRP'nin telefon menüsünde ve İşlerim'de vardı | Servis iş emri, Üretim iş emri | 09, 06 §5.2 |
| D6 | CRM'de "E-posta yaz" İletişim Merkezi'ne gidiyordu; 11 §8 AI Mail diyor | AI Mail; yoksa gönderim penceresi | 04 §7 |
| D7 | Telefonda AI Asistan Ara ekranından açılır, ama HR ve LMS telefonunda Ara yoktu | Ara üst satırda simge | P16, 10 |
| D8 | Yarım iş tek yüzeyde nerede? İş rafı yalnız Tezgâh'ta; CRM belgesi olmayan bir yere gönderiyordu | Başlangıçta **Yarım kalanlar** ve boş komut alanı | 06 §9.5, 04 §3 |
| D9 | "Dönüş kaynağa" deniyor, tek yüzeyde nasıl göründüğü yazmıyordu | **‹ T-826 teklifi** | U4 |
| D10 | Sağ tık bir belgede "bütün eylemler", ötekinde "onay yok" | Tek kural | P12, 03 §7, 05 §7 |
| D11 | Aynı sekme İşlerim'de "Onayımda", POS müdüründe "Onaylar" · Store'da "Edindiklerimiz", telefonda "Kurum" | Tek ad | 08 §3.2, 07 §4.3 |
| D12 | "Talepler" dört ayrı üründe dört ayrı kayıt | Ortak ekranda tam ad | P15 |
| D13 | Siparişten üretime geçiş: ERP "Üretim durumu" açıyor, iş emri yoksa ne olduğu yazmıyordu | "Planlanmadı" ve MRP'de Planlanmamış siparişler | 03 §10, 09 §4.1 |
| D14 | 00 haritası Tur 1 öncesinde kalmıştı | 15 satır eşitlendi | 00 §3 |
| D15 | Çıktı Merkezi'nde "Çift onay" | **Bağımsız onay** | 12 §6.2 |

**D8, D9 ve D13'teki görünüm** (Yarım kalanlar satırı, adıyla dönüş, Planlanmamış siparişler) kaynakta yoktur; boşluğu doldurmak için eklendi (**Ö**).

## 2. Adların son hâli

| Kavram | Ortak ekranda | Karıştırılmayacak |
|---|---|---|
| Satış belgesinin gönderimi | İleti (İletişim Merkezi) | Gönderi: Lojistik'in kolisi · Teslimat: iletinin ya da kolinin sonucu |
| Başkasının kararı | Bağımsız onay | Teyit: kendi yetkimle sonuçlandırmak (İ3) |
| Yapılacak iş | Görev | Pozisyon, Unvan, Rol (10 §1.2) |
| Satış iş ortağı | Rebirth iş ortağı | Bayi: müşterinin kendi bayisi |
| Harici yol | Nokta (satış ve yayın) | Kanal: iletişim yolu · Sürüm kanalı: yalnız bu tam adla |
| Hak | Düğüme tahsis, kişiye atama | — |
| Sonucu bilinmeyen işlem | Sonuç belirsiz | Başarısız |

## 3. Kısayol ve kısa kodlar

### 3.1 Kısayollar

| Kısayol | Kapsam | Denetim |
|---|---|---|
| `Ctrl K` | Bütün ürünler | Uygun. Firefox'ta arama kutusunu açar; sayfa yakalamalı |
| `Alt M` · `Alt N` · `Alt P` | AI Asistan · Yeni · Çıktı al | Birbirleriyle çakışmıyor. Prototipte `Alt M` "Menüde süz"dür, bırakılır. macOS karşılığı **ayrıca belirlenecek**: Option özel karakter yazar |
| `Alt O` | CMS önizleme | `Ctrl Shift O` yerine geldi (Chrome'da yer işaretleri) |
| `Alt 1…9` | Tezgâh | **Risk:** Linux'ta Chrome ve Firefox sekme değiştirir |
| `Alt Shift` ile oklar, `Y`, `G`, `W` | Tezgâh | **Risk:** Windows'ta `Alt Shift` klavye dilini değiştirebilir; Türkçe ve İngilizce klavye kullanan kişide önce bu sınanır |
| `Shift ←/→` | CRM panosu, MRP çizelgesi | Eşitlendi; yalnız pano ya da çizelge odaktayken. MRP'deki `Alt ←/→` bırakıldı: tarayıcıda geri gider, yazılan kaybolabilir |
| `Alt ↑/↓` | CMS'te bölüm taşı | Uygun; metinde `Shift ↑` seçim yaptığı için burada `Shift` kullanılmaz |
| `F2` | ERP'de alanın rehberi · dosya gezgininde ad değiştir | Farklı odak; çakışmaz |
| `F1` · `F6` | Tezgâh | Tarayıcı işlevi var; yakalanmalı |
| `G` sonra `H` `W` `A` | Ortak | `T` ve `F` yalnız CRM'de. Harf yazmanın süzdüğü yerde çalışmaz (E4) |
| `J` `K` `R` `N` `A` · `1` `2` `3` · `Space` | Tek yüzeyli listeler | Tezgâh listelerinde kullanılmaz; aynı ürün içinde çakışma yok |
| `/` · `?` | Arama · kısayol listesi | Karaktere göre eşlenir. CMS ve Meridian'da `/` yalnız yazı alanında blok ekler |
| `Ctrl Enter` | Birincil eylem | Zorunlu kararı atlamaz (E5) |

Hiçbir tuşun tarayıcıda her ortamda yakalanacağı varsayılmaz; her birinin görünen karşılığı vardır (E5).

**Prototipte bırakılacaklar:** `Alt Q` (komut araması tek tuştur) · `Ctrl /` (Türkçe Q'da üç tuş) · `Ctrl Shift N` (Chrome'da gizli pencere; sayfa yakalayamaz).

### 3.2 Kısa kodlar

Türkçe harf katlandıktan sonra bu belgelerdeki ve prototipteki kodlar arasında **aynı kod iki işe verilmemiş**. Değişenler:

- `st` (Store) kaldırıldı: Stok arayanı Store'a götürürdü ve Store seyrek açılır. Kısa kod yalnız sık iş içindir (menü v5 §8).
- Prototipteki `şç` → `ckt`.
- `ym`/`ymx` ve `is`/`ist` birbirinin başlangıcıdır; **tam eşleşen kod** her zaman öne geçer.
- Bulunduğum ürünün kodu önce gelir. Yeni kod bu listeyle denetlenmeden verilmez. Bir kod ilk yayımlanan sürümden sonra değişmez.

Ortak: `is ho bi cs tkm ra kis`. Yönetim: `ym eg bg`. ERP (prototipteki öteki kodlar da geçerli): `yc ck cil sf tum`. Ticari: `ymx gsn gnd ist kmp`. Operasyon: `gk sie tkv uie czl mod`. Çalışan ve bilgi: `cal izn pnt brd gor prj egt atm krr syf`. Platform: `otm ent ice ckt ilt nok`.

## 4. Uçtan uca yollar

Her yol ekran ekran yürütüldü. "Boşluk" bulunanlar düzeltildi.

| # | Yol | Geçen ürünler | Sonuç |
|---|---|---|---|
| Yol 1 | Teklif T-826 → iskonto onayı → sipariş → sevk → koli → fatura → tahsilat | ERP, İşlerim, Lojistik | Kapanıyor |
| Yol 2 | Ekin Bayi'nin 120 M2 siparişi → plan → İE-41, İE-42 → istasyon → stok → sevk | ERP, MRP, istasyon | D13 düzeltildi |
| Yol 3 | Web formu → fırsat → teklif → kazanıldı → sipariş | CMS, CRM, Ticari Çekirdek | Kapanıyor; ERP olmadan da (K8) |
| Yol 4 | Arıza #2184 → SE-36 → onarım → talebin kapanması → üretime inceleme | Destek, Servis, saha, MRP | Kapanıyor (09 §1.2) |
| Yol 5 | İşe giriş → davet → boş hak yok → Store → atama → zorunlu eğitim → ilk görev | HR, Yönetim, Store, LMS, WORK | Kapanıyor; dönüş D9 ile görünür |
| Yol 6 | Ayrılış → erişimi durdur → devir → kişisel olanın kişide kalması | HR, Yönetim, Bağlantılarım, Meridian, AI uygulamaları | Kapanıyor; ayrılanın Gelenler'inin kurtarma yöntemi açık |
| Yol 7 | E-belge sağlayıcısı sustu → 37 fatura bekliyor → 2'si belirsiz → rapor kapandı | Home, Entegrasyon, Node Admin, ERP | Kapanıyor (12 §1.2) |
| Yol 8 | Excel'den ürün aktar → kesinti → sürdür → etkilenen kaydı düzelt | ERP, Stüdyo | Kapanıyor (12 §5) |
| Yol 9 | Yetkilendirilmiş akşam faturalaması çalışır → sınırı aşan onaya düşer → insan onaylar | AI Asistan, İşlerim, ERP | Kapanıyor; ajan kendi önerisini onaylayamaz |
| Yol 10 | ERP'siz Destek Masası → ortak kişi kaydı → yetkili ortak kayıt ekranı | Destek, Kişi ve Kuruluş, Ticari Çekirdek | Kapanıyor (K8, 09 §1.4) |
| Yol 11 | Şirketsiz kişi → Kişisel alanım → dosya paylaşımı | AI Files | Kapanıyor (11 §6.2) |
| Yol 12 | Bir şirkette kayıt aç → başka şirketin bildirimi → işlem → ilk kayda dön | ERP, Bildirimler | Kapanıyor (06 §4, U4) |
| Yol 13 | Bağlantı kesilir → yerel kayıt → eşitleme durumu | POS, şoför, istasyon | Kapanıyor. **POS farklıdır:** P9'a değil 08 §3.1'e uyar; nakit ve cihaz onaylı kart satışı sürer, iade ve puan harcama durur (K `pos.md`) |
| Yol 14 | Bayi gözüyle gör → salt okunur önizleme → yönetim ekranı | B2B | Kapanıyor (08 §4) |
| Yol 15 | Kişisel Meridian kararı → sahiplik önizlemesi → şirketin WORK görevi | Meridian, WORK | Kapanıyor (10 §5.2) |
| Yol 16 | Düğümde hak yok → kurumda boş hak var → düğümler arası tahsis | Yönetim, Lisans Merkezi | Kapanıyor (07 §0.1, §6.1) |
| Yol 17 | Geçerli oturum → erişimi kaldırılmış kaydın bağlantısı → bilgi sızdırmayan ret | Login, ortak kabuk | Kapanıyor (12 §12, Y) |
| Yol 18 | Zorunlu eğitim → sınav → AI Asistan ve dış yardım yolları kapalı | LMS | Kapanıyor (10 §4.3) |
| Yol 19 | Yalnız CRM'i olan kurum → CRM › Raporlar → kapalı sütun ve nedeni → Home'a ekle | CRM, Raporlar ve Analiz | Yazıldı (15 §2) |
| Yol 20 | Kişisel randevu ve şirket toplantısı aynı günde → iş arkadaşı yalnız "Meşgul" görür → toplantının gündemi WORK'te | AI Calendar, WORK | Yazıldı (15 §1) |
| Yol 21 | Servis randevusunu takvimden sürükle → öneri → planlamacı kabul eder ya da nedenini yazar | AI Calendar, Servis | Yazıldı (15 §1.3) |
| Yol 22 | Çalışanın posta bağlantısını başka hesaba geçir → etkilenen akışlar → yeniden onay → eskisi durur | Bağlantılarım, Otomasyon | Yazıldı (07 §5) |

## 5. Yetki ve şirket sınırları

| Sınır | Bütün belgelerde aynı mı? |
|---|---|
| Göremediğim kaydın adı, sayısı ve varlığı yazmaz | Evet. Login'deki hedef metni 12 §12'de düzeltildi |
| Kayda uygulanan işlem kaydın şirketinde yapılır | Evet (06 §4) |
| Uygulama değiştirmek çalışma şirketini değiştirmez | Evet |
| Toplu işlem tek şirkette | Evet (06, 08, 09) |
| Ajan yetki veremez, kendi önerisini onaylayamaz, dışarı kendiliğinden göndermez | Evet; ortak kural oldu (**İ4**). Önceden yetkilendirilmiş kural otomatik çalışabilir; ajanın yazdığı ya da alıcısını seçtiği dış ileti başlangıçta insan onayı bekler, işletme bu yetkiyi ajana verebilir (26 Aralık) |
| Yönetmek okumak değildir | Evet (07, 11 §6.4, 12 §2.3) |
| Fiyatı görmek ayrı yetkidir | Evet (07 §4.1); Pazarlama ve POS'taki fiyat bundan farklıdır, satış fiyatıdır |

**AI Asistan'ın bulunmadığı yerler:** POS kasası · üretim ve servis istasyonu · şoför ekranı · LMS sınavı · Node Admin · Login · Rebirth Status · dış portallar · kullanılabilir modeli olmayan kurulum. AI Mail, AI Contacts ve AI Identity'de ortak AI Asistan düğmesi istenmez (11 §2).

## 6. Telefon

| Ürün yüzü | Alt çubuk |
|---|---|
| Home | Home · İşlerim · Bildirimler · Ara |
| ERP | Başlangıç · İşlerim · **+** · Cariler · Ara |
| CRM | Bugün · Fırsatlar · **+** · Hesaplar · Ara |
| CMS | Başlangıç · Formlar · **+** · Yayın · Ara |
| Yönetim Merkezi | Genel bakış · Kullanıcılar · **+** · Ara |
| Store | Keşfet · Edindiklerimiz · Talepler · Ara |
| Orbit | Başlangıç · Siparişler · Mutabakat · Ara |
| POS müdürü | Bugün · Onayımda · Vardiyalar · Ara |
| B2B yönetimi | Başlangıç · Siparişler · **+** · Bayiler · Ara |
| B2B plasiyeri | Bayiler · Siparişler · **+** · Ara |
| E-Ticaret | Başlangıç · Siparişler · İadeler · Ara |
| Lojistik ofisi | Bugün · Gönderiler · İstisnalar · Ara |
| Pazarlama ve Sadakat | Başlangıç · Kampanyalar · Üyeler · Ara |
| Destek Masası | Bana atanan · Gelen kutusu · Ara |
| Servis ofisi | Bugün · Servis iş emirleri · **+** · Ara |
| Saha teknisyeni | Bugün · Araçtaki parçalar · Ara |
| MRP planlamacısı | Başlangıç · Üretim iş emirleri · Ara |
| C2C operatörü | Başlangıç · Moderasyon · Uyuşmazlıklar · Ara |
| HR uzmanı | Bugün · Talepler · Çalışanlar · Benim |
| HR yöneticisi | Ekibim · İzin takvimi · Benim |
| HR çalışanı | Benim · Taleplerim · **+** · Belgelerim |
| WORK | Bugün · Projeler · **+** · Toplantılar · Ara |
| LMS koordinatörü | Bugün · Atamalar · Oturumlar · Eğitimlerim |
| LMS öğreneni | Eğitimlerim · Keşfet · Belgelerim |
| Meridian | Son açılanlar · Sayfalar · **+** · Kararlar · Ara |
| Otomasyon | Genel bakış · Akışlar · Çalıştırmalar · Ara |
| İletişim Merkezi | Genel bakış · İletiler · Ara |
| AI Files | Son kullanılan · Dosyalar · **+** · Paylaşılan · Ara |
| AI Calendar | Gün · Hafta · **+** · Ara |

Alt çubuğu olmayanlar: şoför (tek akış) · Lisans Merkezi, Entegrasyon Merkezi, Node Admin, Merkez Paneli (tek sayfa). HR ve LMS'in beş yüzünde Ara üst satırdadır. **Bana atanan** Destek'te talepleri gösterir; İşlerim'deki sekmeyle aynı ad, aynı anlam, dar kapsamdır.

## 7. Açık kalanlar

Hiçbiri prototipi durdurmaz; brief'te geçici karşılıkları yazar.

| Konu | Kim kapatır |
|---|---|
| "Cari"nin İngilizcesi | Mustafa |
| `G` sonrası harfler ve bütün kısayollar | Kullanıcı testi |
| AI Asistan konuşmasının saklanma süresi | Ürün ve hukuk kararı |
| POS, istasyon ve saha cihazlarının donanımı | Mustafa. Prototip varsayımı: dokunmatik kasa, Android el terminali, dokunmatik istasyon; marka ya da alım kararı değildir |
| Eski sürümün destek süresi (12 §11.3, 15 §4) | Ticari karar |
| Yedekten kurulumda eski düğümün durduğu kapalı ağda nasıl doğrulanır (12 §10) | Mimari karar |
| AI Contacts'ta esas tasarım · AI Identity UI-03 kapsamı · doğrulama kodunun yeri · ayrılanın Gelenler'i | 11 §10 |

## 8. Katalog sayfalarına sonra işlenecekler: toplu dizin

Metinler ilgili belgededir, burada yinelenmez: README · 06 §16 · 07 §13 · 08 §12 · 09 §10 · 10 §10 · 11 §11 · 12 §19 · 15 §6. **Tur 8 yeni bir katalog düzeltmesi eklemedi.**

## 9. Değerlendirme sonucu (ChatGPT, 22 Aralık)

Mimariye itiraz yok; brief'e verilen koşullu onayın beş koşulu 14 Taslak 2'de karşılandı.

| Konu | Sonuç |
|---|---|
| D8 · Yarım kalanlar | Kabul; yalnız erişilebilen taslaklar, yerel ve sunucu ayrı (06 §9.5) |
| D9 · Adıyla dönüş | Kabul; dönüş zinciri ve kaynak pencere eklendi (01 U4) |
| D13 · Planlanmamış siparişler | Kabul; siparişin tamamı değil, plana bağlanmamış miktar (03 §10, 09 §4.1) |
| Sağ tık | Kabul; başlatmak ile kesinleştirmek ayrıldı (P12, 07 §3.5) |
| Kısayollar | Kabul; platforma göre tanım, görünen karşılık, odak sınırı (E5) |
| Eksik yollar | Dokuz yol eklendi (Yol 10–18) |
| P13, P14, P16 | Özel yüzler ve role bağlı başlangıçlar istisna |
| Ajan sınırı | Ortak kural oldu (İ4) |
| 12'nin beş düzeltmesi | §5, §6.1, §7, §10, §12 |
| 14 · Brief | Kaynak sırası, ERP'nin korunması, girişler, eksik ekranlar, senaryo derinliği, bütünleşik kabul, test kişileri, örnek veri, kritik durumlar, karar sınırı, kabul tablosu |

**Claude'un iki eki:** POS'un çevrimdışı davranışı P9'dan ayrı yazıldı (Yol 13). Yol 2 için yeni sipariş uydurulmadı: `mrp.md` zaten Ekin Bayi'nin **120 adetlik** ayrı siparişini anlatıyor.
