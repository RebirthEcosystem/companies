# Prototip brief'i · Claude Fable · Taslak 3

23 Aralık 2026 · Tur 8. **Yapacak olan: Claude Fable.** ChatGPT değerlendirmesi işlendi; Taslak 3 (23 Aralık) yeni ortak ekranları, görünme koşullarını ve dört yolu ekler. İş, Mustafa'nın "başla" demesiyle başlar.

> **Önce görsel ekranlar çizilir:** [18 · Görsel ekran brief'i](18-gorsel-ekran-briefi.md). Bu belge çalışan gezinme prototipi içindir ve ancak Mustafa ayrıca isterse uygulanır.

## 1. Görev

Rebirth'in bütün ürünlerinin gezinmesini tek bir çalışan prototipte görünür kıl. Bu yeni bir tasarım turu değildir: var olan tasarım yeni gezinme mimarisine bağlanır. Kullanıcı bir üründen ötekine geçebilmeli, menüleri açabilmeli ve §6'daki yolları baştan sona yürüyebilmelidir.

**Başarı ölçütü:** Bir geliştirme ajanı prototipe bakıp hangi menünün nerede olduğunu, ne açtığını ve nereye döndüğünü tahmin etmeden söyleyebilir.

**Prototip şunları kanıtlamaz:** gerçek yetki, veri, lisans, çevrimdışı eşitleme, güvenlik. Bunları çalışıyormuş gibi sunma; örnek olduğunu bir kez, görünür yerde yaz.

## 2. Ne geçerlidir?

Çelişki görürsen yukarıdaki kazanır; teslim notuna yaz.

1. Mustafa'nın onaylanmış kararları
2. [01 Ortak kurallar](01-ortak-gezinme-kurallari.md) ve **açıkça tanımlanmış istisnaları** (P7 özel yüzler, P11 bağımsız tasarımlar, belgede "istisna" diye yazılanlar)
3. [16 Görünme koşulları](16-gorunme-kosullari.md): hangi satır, hangi profilde ve koşulda
4. Ürün belgeleri 03–12, [15 Ortak takvim, raporlar, telefon](15-ortak-takvim-rapor-telefon.md) ve [17 Ortak yetenekler](17-ortak-yetenekler.md)
5. [Tasarım sistemi 1.2](https://github.com/RebirthEcosystem/rebirth-design-lab/tree/dbb7025/design-system/1.2): renk, yazı, bileşen, yoğunluk, simge. **Görünüşün tek kaynağıdır**
6. Önceki prototip ve tarihsel kaynaklar (Tezgâh prototipi, menü v5)

**Sürüm sabittir.** Design Lab `dbb7025`. Bu klasörün commit'ini Mustafa başlarken verir; iş boyunca o commit okunur, `main` değil. Teslim notunun başında iki commit de yazar.

**Okuma sırası:** önce 01, 06 ve [00 §3 ile §5](00-ekran-ve-sablon-haritasi.md) (bütün ekranların adresi, geçişi ve ortak kartlar), 15, 16 ve 17, sonra yalnız çizilen ürünün bölümü ve tasarım sistemindeki satırı.

### 2.1 Tasarım sistemi 1.2'den bilinen farklar

| 1.2'de | Prototipte |
|---|---|
| Ortak yardımcının adı Meridian | **AI Asistan** (`Alt M`). Meridian ayrı üründür |
| Erişim 8 tek: açık işler | İkiye ayrıldı: üst çubukta **İşlerim**, Tezgâh'ta **iş rafı** (06 §1, §9.3) |
| "Yetkim yoksa görürüm ama yapamam" | Bölüm Y: göremediğim kayıt iz bırakmaz; işlem yetkim yoksa kapalı ve nedenli |
| Kanallar · AI Drive | **Orbit** · **AI Files** |
| Orbit ve Lojistik "T ya da Y" | Tek yüzey |
| HR'da dört bölüm | Konu adlarıyla menü (10 Ç15) |
| Servis Yönetimi ve C2C "atanmadı" | Kipler 09 §1.3'te. Tema için geçici: `light`, standart yoğunluk |
| Bildirimde kapsam sorusu | Sormadan açar; çalışma şirketi değişmez (06 S8) |

### 2.2 Tezgâh prototipinde değişecekler

- Raydan opsiyonel uygulama düğmeleri kalkar (03 §0); `TÜM` içeriği 03 §4.10'daki gibidir.
- `Alt M` AI Asistan'a geçer. `Alt Q`, `Ctrl /`, `Ctrl Shift N` ve `şç` kodu bırakılır (13 §3).
- "Yazdır" düğmesi **Çıktı al** olur; "Şablon ve çıktı tasarımı" ayrı **Çıktı Merkezi**'ne taşınır.
- **Rapor ekranı ERP'den çıkar:** aynı kabuk Hub'dan da açılır, `RP` ona ERP süzgeciyle gider (15 §2).
- **Kabul edilmiş ERP ekranları korunur:** cari kartı, belge editörü, finans, muhasebe, stok ve dosya gezgininin işlevsel iç düzeni, alanları ve görsel yapısı değişmez. Yalnız bu belgelerde açıkça kararlaştırılmış menü, ortak erişim, eylem adı ve geçiş değişiklikleri uygulanır. Yeni ERP tasarımı üretilmez.

## 3. Dokunulmayacaklar

| Ürün | Prototipte |
|---|---|
| AI Mail · AI Contacts · AI Identity | **İçi çizilmez** (P11). Girişleri ve dönüşleri çalışır: §3.1 |
| Lisans Merkezi (canlı) | KontrolSoft ve iş ortağı yüzü yeniden çizilmez; açıklamalı yer tutucuda 12 §11.2'deki eklemeler ve geçişler gösterilir |
| Bayi portalı, vitrin, yayımlanan site, C2C'nin alıcı ve satıcı yüzü, dış akademi | Kapsam dışı; işletmenin kimliğindedir. İki özel geçiş çizilir: **Bayi gözüyle gör** ve **dış dosya teslimi** |

Hiçbir depoya, tasarım kaynağına ya da canlı sisteme yazılmaz; çıktının yerini Mustafa söyler. Gerçek müşteri adı, kişi, e-posta, tutar ya da anahtar kullanılmaz.

### 3.1 Üç AI uygulamasının girişleri

| Ürün | Sınanacak giriş |
|---|---|
| AI Mail | Yeni ileti · ilgili yazışmayı aç |
| AI Contacts | İlgili kişi kartını aç |
| AI Identity | Ajanın hesap kullanma iznini değerlendir |

Yer tutucu prototipe ait olduğunu açıkça yazar ve üç şey gösterir: hangi bağlamla açıldığı (kayıt, şirket, kişi) · izinli dönüş yolu · uygulama kullanılamıyorsa ne olacağı (11 §8).

**AI Files** için çizilen gezinme iskeleti bağımsız ürünün nihai tasarımı **değildir**; ekranında da böyle yazar.

## 4. Derinlik

Her ekranı aynı ayrıntıda çizmek gerekmez.

| Düzey | Anlamı |
|---|---|
| **T · Tam** | Menü, liste, kayıt, eylem çubuğu, sağ panel, sağ tık, kısayol, telefon; işlem örnek veride sonuç verir |
| **Ç · Çekirdek** | Bütün menü açılır; başlangıç, ana liste ve bir kayıt çalışır; öteki satırlar başlığı ve tek cümlelik amacı olan boş ekran açar |
| **G · Giriş** | Açıldığı yer, ilk ekran ve dönüş |

**Senaryo, ürünün çizim düzeyinden önce gelir.** Ürünün düzeyi Ç ya da G olsa bile §6'daki bir yolda kullanılan ekran, o yolu tamamlayacak kadar çalışır. Node Admin'in tamamı çizilmez; ama kesinti durumu ve kanal seçimi çalışır.

Boş ekran da dürüsttür: "Bu ekran prototipte çizilmedi" yazar, sahte veri göstermez.

## 5. Beş aşama ve son kabul

**Her aşama tek başına açılıp gezilebilir.** Aşama bitince dur, bağlantıyı ve teslim notunu ver, Mustafa'nın yanıtını bekle. Sonraki aşama öncekinin kabuğunu yeniden çizmez.

| Aşama | Ekranlar | Düzey | Belge |
|---|---|---|---|
| **1 · Kabuk** | Ortak üst çubuk · arama ve komut · çalışma bağlamı · İşlerim ve toplu karar · Bildirimler · Hub · Hesap · Home · AI Asistan'ın üç biçimi · Login · açılış ekranı | T | 06, 12 §12 |
| | **AI Calendar** (15 §1'deki ilk tur) | Ç | 15 |
| | Öteki bütün ürünlerin girişi: Hub'dan ve adresten açılan, "henüz çizilmedi" yazan geçici ekran | G | 00 §3 |
| **2 · Üç kip** | ERP (Tezgâh; sade, standart, yoğun) · CRM (tek yüzey ve telefon) · CMS (editörlü tek yüzey) · ortak kartlar: ürün, cari, kişi ve kuruluş, teklif · **ortak dosya seçici** · **kaydın dosya paneli** | T | 03, 04, 05, 00 §2 ve §5, 11 §8 |
| | **Raporlar ve Analiz** (ERP ve CRM raporlarıyla) · Kişi ve kuruluşlar | Ç | 15 |
| **3 · Yönetim ve platform** | Yönetim Merkezi · Store · Bağlantılarım · Çıktı al ve Çıktı Merkezi · Veri Entegrasyon Stüdyosu | T | 07, 12 §5–6 |
| | Otomasyon · Entegrasyon Merkezi · İletişim Merkezi · Satış ve Yayın Noktaları · Kesinti raporu · Node Admin | Ç | 12 |
| | Merkez Paneli · Lisans Merkezi (müşteri görünümü; Yol 16 için tahsis çalışır · KontrolSoft ve iş ortağı yer tutucusu) · Rebirth Status | G | 07 §6, 12 §11, §13 |
| **4 · Ticari ve operasyon** | POS kasası · Destek Masası · MRP planlama ve istasyon · saha teknisyeni | T | 08, 09 |
| | Orbit · POS müdürü · B2B ve **Bayi gözüyle gör** · E-Ticaret · Lojistik ofis ve şoför · Pazarlama · Servis planlama ve **atölye istasyonu** · C2C | Ç | 08, 09 |
| **5 · Çalışan ve bilgi** | WORK · HR çalışan ve yönetici · Meridian · **LMS sınavı** | T | 10 |
| | HR uzmanı · LMS koordinatörü, öğrenen ve **eğitici tableti** · bağımsız AI Files | Ç | 10, 11 §6 |
| | Dış dosya teslim ekranı | G | 11 §6.5–6.6 |
| **Son kabul** | Yeni ekran yok. Bütün ürünler, geçişler ve yirmi iki yol birlikte yeniden yürütülür | — | §6, §9 |

**Geçici giriş tamamlanmış ürün sayılmaz;** kabul tablosunda öyle yazar.

**Aşama 1 ve 2 en önemlisidir:** ortak kabuk ve üç kip oturmadan ötekiler çizilmez.

## 6. Yürütülecek yollar

Bir yol birden çok aşamaya yayılıyorsa her aşama **kendi bölümünü** bitirir; sonraki ürün geçici girişle karşılanır. Yolun tamamı son kabulde yürütülür.

| # | Yol (ayrıntı 13 §4) | Aşamada biten bölüm |
|---|---|---|
| Yol 17 | Erişimi kaldırılmış kaydın bağlantısı; bilgi sızdırmayan ret | 1 |
| Yol 1 | T-826: %8 iskonto → Ece Kaya onaylar → sipariş → sevk → koli → fatura → tahsilat | 2; koli 4 |
| Yol 3 | Web formu → fırsat → teklif → kazanıldı | 2 |
| Yol 9 | Akşam faturalaması: yetkili kural çalışır, sınırı aşan İşlerim'e düşer | 2 |
| Yol 12 | Şirketler arası bildirim, işlem ve ilk kayda dönüş | 2 |
| Yol 7 | E-belge kesintisi: Home, rapor, Entegrasyon ve Node Admin aynı olayı kendi kapsamında gösterir | 3 |
| Yol 8 | İçe aktar → prova → yarım kalma → sürdür → hatalı satırı düzeltip aynı aktarıma geri ver → etkilenen kayıtlar | 3 |
| Yol 16 | Düğümde hak yok, kurumda boş hak var → düğümler arası tahsis | 3 |
| Yol 2 | Ekin Bayi'nin 120 M2 siparişi → plan → istasyon → sevk | 4 |
| Yol 4 | #2184 → SE-36 → saha → talebin kapanması | 4 |
| Yol 10 | ERP'siz Destek Masası → ortak kişi ve kayıt ekranı | 4 |
| Yol 13 | Bağlantı kesilir: POS, şoför, istasyon; şoförün telefonu başka çalışana geçer, öncekinin kaydı görünmez | 4 |
| Yol 14 | Bayi gözüyle gör → önizleme → yönetim ekranı | 4 |
| Yol 5 | İşe giriş → davet → Store → atama → eğitim → ilk görev | 3 (davet, Store, atama); 5 |
| Yol 6 | Ayrılış ve devir | 3 (erişim, devir); 5 |
| Yol 11 | Şirketsiz kişi → kişisel AI Files → paylaşım | 5 |
| Yol 15 | Kişisel Meridian kararı → sahiplik önizlemesi → WORK | 5 |
| Yol 18 | Zorunlu eğitim → sınav; yardım yolları kapalı | 5 |
| Yol 19 | Yalnız CRM'i olan kurumun kendi raporu; yetkisiz sütun kapalı ve nedenli | 2 |
| Yol 20 | Kişisel ve kurumsal takvim ayrı; toplantının gündemi WORK'te | 1 (takvim); 5 |
| Yol 21 | Servis randevusunu takvimden taşıma önerisi → planlamacı kararı | 4 |
| Yol 22 | Bağlantıyı başka hesaba geçirme → yeniden onay | 3 |

### 6.1 Örnek veri

Kayıtlar [örnek veri kartından](../ornek-veri.md) gelir; numara, tutar ve kişi oradakiyle aynıdır. **Var olan numaraya yeni anlam yüklenmez.**

- **S-100 üretim örneği değildir:** 100 adedin 80'i hazır, 20'si **mal kabulüne** bağlıdır. Yalnız sevk ve B2B'de kullanılır.
- Yol 2, `mrp.md`'deki Ekin Bayi'nin **120 adetlik M2** siparişini ve İE-41 ile İE-42'yi kullanır. Kartta sipariş numarası yoktur; prototip bir numara verirse teslim notuna yazar.
- Kartta olmayan kayıt gerekirse yeni numarayla uydurulur ve teslim notunda listelenir.

### 6.2 Kişi ve durum seçici

Prototipin **denetim aracıdır**, Rebirth arayüzünün parçası değildir: ekranın dışında durur ve farklı görünür. Kişi, profil (sade, standart, yoğun), kurumdaki ürünler, bağlantı profili ve bağlantı kesintisi seçilir; menü buna göre değişir.

| Grup | Hazır kişiler | Aşama |
|---|---|---|
| Sabit beş | İşletme sahibi · satış temsilcisi (Deniz) · satış müdürü (Ece Kaya) · BT yöneticisi · koltuğu olmayan çalışan | 1 |
| Kapsam | Şirketsiz bireysel kullanıcı · tek uygulaması olan çalışan · birden çok şirkette çalışan | 1 |
| Platform | Sistem sahibi · düğüm operatörü · Rebirth iş ortağı · dosyayı yönetip içeriğini okuyamayan yönetici | 3 |
| Saha ve mağaza | Kasiyer · mağaza müdürü · atölye ustası · şoför · saha teknisyeni | 4 |
| Çalışan ve bilgi | İK uzmanı · ekip yöneticisi · çalışan · LMS eğitici · öğrenen | 5 |

**Kişi değişince** öncekinin açık penceresi, önizlemesi, bildirimi, taslağı ve arama sonucu kalmaz.

## 7. Her ekranda

- **Durumlar:** dolu, yükleniyor, hata, işlem yetkisi yok, kayıt değişti ve 01 Y2'deki dokuz durum. T düzeyinde hepsi; Ç düzeyinde dolu ve boş.
- **Kritik durumlar düzeyden bağımsızdır:** ekran Ç ya da G olsa da şunlar gösterilir.

  | Ekran | Durum |
  |---|---|
  | Entegrasyon Merkezi · ERP e-belge · POS ödeme | Sonuç belirsiz |
  | İletişim Merkezi | Gönderilemedi; tekrar sınırına ulaşıldı |
  | AI Files | Hukuki koruma; kapsam eksik |
  | Node Admin | Bağlantı kesik; ortak hizmetler dururken çalışması |
  | Merkez Paneli | İzlenmiyor |
  | C2C | İncelenemeyen kanıt; satıcı kanıtı bekleniyor |
  | Lisans Merkezi | Yoldaki ve kilitli hak |

- **Klavye:** 01 E5 ve 13 §3. Odak her zaman görünür; `Esc` veri kaybettirmez.
- **Telefon:** 390 px genişlikte 13 §6'daki alt çubuk. Tablet 820 px.
- **Dil:** Metinler tek dosyada, Türkçe. İngilizce için yer hazır; yerleşim başlangıç ve bitiş kenarıyla yazılır (T4). "Cari" İngilizcede geçici olarak "Customer account" ya da "Supplier account" yazılır ve işaretlenir.
- **Tema:** Ürünün 1.2'deki teması; koyu ve açık ikisi de çalışır.
- **Tarih:** Prototipin bugünü **23 Aralık 2026**'dır.
- **Düğme sonucu söyler:** "Onayla" değil "%8 iskontoyu onayla".

## 8. Yapılmayacaklar

- Belgelerde olmayan menü, ürün davranışı ya da ayar eklemek. Eksik görürsen türüne bak:

  | Belirsizlik | Yapılacak |
  |---|---|
  | **Görsel:** hangi bileşen, boşluk, hizalama, simge | Tasarım sistemindeki en uygun bileşeni seç, teslim notuna yaz |
  | **Mimari ya da ürün davranışı:** yeni menü, geçiş, durum, alan | **Karar verme.** Yerini "Karar bekliyor" diye işaretle, soruyu yaz, öteki ekranlara devam et |

  Yetki, veri sahipliği, ticari işlem ve onay davranışı hiçbir zaman varsayımla doldurulmaz.
- Her ürünü aynı kabuğa zorlamak: kasa, istasyon, saha ve sınav ekranları kendi düzenindedir (P7).
- Onayı, reddi ya da silmeyi sağ tıka, kaydırmaya veya tek tuşa bağlamak.
- Göremediği kaydın sayısını yazmak: "2 kayıt daha var" gibi.
- "Sonraya bırakılanlar"ı çizmek.
- Tek ekrana bütün derinliği yığmak: sade profil gerçekten sade olmalıdır.

## 9. Kabul ve teslim

Hepsi "evet" olmalıdır:

1. O aşamanın yol bölümleri (§6) hatasız, baştan sona ve **yalnız klavyeyle** yürüyor. Dokunmatik ekranlarda yalnız dokunarak.
2. Her menü satırı bir yere gidiyor; açılan ekran nereye döneceğini gösteriyor (U4).
3. Kişi, profil ve kurumdaki ürünler değişince menü 16'daki tabloya göre değişiyor.
4. Telefon görünümünde yatay kaydırma ve üst üste binme yok.
5. R1'in dört kullanıcısı o aşamanın bir işini ekranda bitirebiliyor.
6. Kritik durumlar (§7) görünüyor.
7. Menü adları belgeyle **harfi harfine** aynı; fark varsa teslim notunda nedeni var.
8. Paket simgesi yalnız şirket içinde (şirket adının yanı, hesap menüsü, Lisanslar ve Abonelikler) görünüyor; durum rengiyle karışmıyor.
9. Ortak yetenekler (17) her üründe aynı ekranı ve aynı kaydı açıyor; ikinci bir form, ödeme ya da varlık ekranı yok.

**Her aşamayla iki şey verilir.**

1. **Ekran kabul tablosu.** O aşamanın §5'teki her ekranı bir satırdır; çizilmeyen de yazılır.

   | Ekran | Kaynak | Derinlik | Geçişler | Sınama |
   |---|---|---|---|---|
   | CRM fırsat kartı | 04 | T | Çalışıyor | Geçti |
   | AI Mail | 11 §8 | G | Yer tutucu | Yalnız geçiş |
   | (örnek) Lojistik | 08 §6 | Geçici giriş | Hub'dan açılıyor | Aşama 4'te |

   "Geçti" yalnız gerçekten denenen için yazılır.
2. **Kısa not.** İki commit · belgeden sapmalar · görsel seçimler · karar bekleyen noktalar · uydurulan kayıtlar · hangi tarayıcı ve klavyede denendi, hangisinde denenmedi.

**Son kabul:** yirmi iki yolun tamamı, bütün hazır kişiler ve bütün aşamaların tabloları tek listede.

**Aşama 1'de ayrıca:** 13 §3.1'deki kısayolları en az Chrome'da, Türkçe Q ve İngilizce klavyeyle dene; "Risk" yazanların sonucunu ayrı yaz.
