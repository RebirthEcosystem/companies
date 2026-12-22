# Prototip brief'i · Claude Fable · Taslak 1

22 Aralık 2026 · Tur 8. **Yapacak olan: Claude Fable.** Bu brief ChatGPT değerlendirmesinden ve Mustafa'nın "başla" demesinden sonra kullanılır.

## 1. Görev

Rebirth'in bütün ürünlerinin gezinmesini tek bir çalışan prototipte görünür kıl. Kullanıcı bir üründen ötekine geçebilmeli, menüleri açabilmeli ve §6'daki yolları baştan sona yürüyebilmelidir.

**Başarı ölçütü:** Bir geliştirme ajanı prototipe bakıp hangi menünün nerede olduğunu, ne açtığını ve nereye döndüğünü tahmin etmeden söyleyebilir.

**Prototip şunları kanıtlamaz:** gerçek yetki, veri, lisans, çevrimdışı eşitleme, güvenlik. Bunları çalışıyormuş gibi sunma; örnek olduğunu bir kez, görünür yerde yaz.

## 2. Ne geçerlidir?

Çelişki görürsen yukarıdaki kazanır. Kendin karar verip geçme; teslim notuna yaz.

1. Mustafa'nın bu iş için söyledikleri
2. [01 Kurallar](01-ortak-gezinme-kurallari.md) (1.6)
3. Ürün belgeleri 03–12
4. [Tasarım sistemi 1.2](https://github.com/RebirthEcosystem/rebirth-design-lab/tree/main/design-system/1.2) (`dbb7025`): renk, yazı, bileşen, yoğunluk, simge. **Görünüşün tek kaynağıdır**
5. Tezgâh prototipi (aynı depo, `src/`): çalışan davranış
6. Menü v5: yalnız kaynak

Bir ürünü çizerken yalnız 01, 06, o ürünün bölümü ve tasarım sisteminin o ürüne ait satırı okunur. Hepsini baştan okuma.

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
- Kabul edilmiş ERP ekranlarının **içi değişmez**: cari kartı, belge editörü, finans, muhasebe, stok, dosya gezgini aynen kullanılır.

## 3. Dokunulmayacaklar

| Ürün | Prototipte |
|---|---|
| AI Mail · AI Contacts · AI Identity | **Yeniden çizilmez** (P11). Hub'dan açılınca "Bu uygulama kendi tasarımıyla geliştiriliyor" yazan tek yer tutucu gelir. Ona giden ve ondan dönen yollar çalışır (11 §8) |
| Lisans Merkezi (canlı) | Yeniden çizilmez. Yalnız 12 §11.2'deki eklemeler tek ekranda işaretli gösterilir |
| Bayi portalı, vitrin, yayımlanan site, C2C'nin alıcı ve satıcı yüzü, dış akademi | Kapsam dışı; işletmenin kimliğindedir |

Hiçbir depoya, tasarım kaynağına ya da canlı sisteme yazılmaz; çıktının yerini Mustafa söyler. Gerçek müşteri adı, kişi, e-posta, tutar ya da anahtar kullanılmaz.

## 4. Derinlik

Her ekranı aynı ayrıntıda çizmek gerekmez.

| Düzey | Anlamı |
|---|---|
| **T · Tam** | Menü, liste, kayıt, eylem çubuğu, sağ panel, sağ tık, kısayol, telefon; işlem örnek veride sonuç verir |
| **Ç · Çekirdek** | Bütün menü açılır; başlangıç, ana liste ve bir kayıt çalışır; öteki satırlar başlığı ve tek cümlelik amacı olan boş ekran açar |
| **G · Giriş** | Açıldığı yer, ilk ekran ve dönüş |

Boş ekran da dürüsttür: "Bu ekran prototipte çizilmedi" yazar, sahte veri göstermez.

## 5. Aşamalar

**Her aşama tek başına açılıp gezilebilir.** Aşama bitince dur, bağlantıyı ve teslim notunu ver, Mustafa'nın yanıtını bekle. Sonraki aşama öncekinin kabuğunu yeniden çizmez.

| Aşama | Ekranlar | Düzey | Belge |
|---|---|---|---|
| **1 · Kabuk** | Ortak üst çubuk · arama ve komut · çalışma bağlamı · İşlerim ve toplu karar · Bildirimler · Hub · Hesap · Home · AI Asistan'ın üç biçimi · Login · açılış ekranı | T | 06, 12 §12 |
| **2 · Üç kip** | ERP (Tezgâh; sade, standart, yoğun) · CRM (tek yüzey ve telefon) · CMS (editörlü tek yüzey) · ortak kartlar: ürün, cari, kişi ve kuruluş, teklif | T | 03, 04, 05, 00 §5 |
| **3 · Yönetim ve platform** | Yönetim Merkezi · Store · Bağlantılarım · Çıktı al ve Çıktı Merkezi · Veri Entegrasyon Stüdyosu | T | 07, 12 §5–6 |
| | Otomasyon · Entegrasyon Merkezi · İletişim Merkezi · Satış ve Yayın Noktaları · Kesinti raporu · Node Admin | Ç | 12 |
| | Merkez Paneli · Lisans Merkezi müşteri görünümü · Rebirth Status | G | 07 §6, 12 §11, §13 |
| **4 · Ticari ve operasyon** | POS kasası · Destek Masası · MRP planlama ve istasyon · saha teknisyeni | T | 08, 09 |
| | Orbit · POS müdürü · B2B · E-Ticaret · Lojistik ofis ve şoför · Pazarlama · Servis planlama · C2C | Ç | 08, 09 |
| **5 · Çalışan ve bilgi** | WORK · HR çalışan ve yönetici · Meridian | T | 10 |
| | HR uzmanı · LMS koordinatörü ve öğrenen · bağımsız AI Files | Ç | 10, 11 §6 |

**Aşama 1 ve 2 en önemlisidir:** ortak kabuk ve üç kip oturmadan ötekiler çizilmez. AI Files'ın bağımsız tasarımı ayrı bir tasarım işidir; burada yalnız gezinme iskeleti çizilir.

## 6. Yürütülecek yollar

Kayıtlar [örnek veri kartından](../ornek-veri.md) gelir; numara, tutar ve kişi oradakiyle aynıdır. Kartta olmayan kayıt gerekirse uydur ama teslim notuna yaz.

| # | Yol (ayrıntı 13 §4) | Aşama |
|---|---|---|
| Yol 1 | T-826: %8 iskonto → Ece Kaya onaylar → sipariş → sevk → fatura → tahsilat | 2 (Lojistik kolisi 4'te) |
| Yol 3 | Web formu → fırsat → teklif → kazanıldı | 2 |
| Yol 8 | Ürünleri içe aktar → prova → yarım kalma → sürdür → etkilenen kayıtlar | 3 |
| Yol 7 | E-belge kesintisi: Home, rapor, Entegrasyon, Node Admin aynı olayı kendi kapsamında gösterir | 3 |
| Yol 2 | S-100 → plan → istasyon → sevk | 4 |
| Yol 4 | #2184 → SE-36 → saha → talebin kapanması | 4 |
| Yol 5 | İşe giriş → davet → Store → atama → eğitim → ilk görev | 5 |
| Yol 6 | Ayrılış ve devir | 5 |
| Yol 9 | Akşam faturalaması: ajan taslak hazırlar, sınırı aşan İşlerim'e düşer | 2 |

**Rol değiştirici:** Üst çubuğun dışında, prototipe ait olduğu belli küçük bir denetimle kişi, profil (sade, standart, yoğun), kurumdaki ürünler ve bağlantı profili değişir. Menünün bu seçimlere göre değiştiği görülmelidir. En az beş kişi: işletme sahibi · satış temsilcisi · satış müdürü · BT yöneticisi · koltuğu olmayan çalışan.

## 7. Her ekranda

- **Durumlar:** dolu, boş, yükleniyor, hata, bağlantı kesik, işlem yetkisi yok, kayıt değişti. T düzeyinde hepsi; Ç düzeyinde dolu ve boş.
- **Klavye:** 01 E5 ve 13 §3. Odak her zaman görünür; `Esc` veri kaybettirmez.
- **Telefon:** 390 px genişlikte 13 §6'daki alt çubuk. Tablet 820 px.
- **Dil:** Metinler tek dosyada, Türkçe. İngilizce için yer hazır; yerleşim başlangıç ve bitiş kenarıyla yazılır (T4). "Cari" İngilizcede geçici olarak "Account" yazılır ve işaretlenir.
- **Tema:** Ürünün 1.2'deki teması; koyu ve açık ikisi de çalışır.
- **Tarih:** Prototipin bugünü **22 Aralık 2026**'dır.
- **Düğme sonucu söyler:** "Onayla" değil "%8 iskontoyu onayla".

## 8. Yapılmayacaklar

- Belgelerde olmayan menü, ürün davranışı ya da ayar eklemek. Eksik görürsen boş bırakma, tahmin de etme: en küçük çözümü koy, **işaretle**, teslim notuna yaz.
- Her ürünü aynı kabuğa zorlamak: kasa, istasyon, saha ve sınav ekranları kendi düzenindedir (P7).
- Onayı, reddi ya da silmeyi sağ tıka, kaydırmaya veya tek tuşa bağlamak.
- Göremediği kaydın sayısını yazmak: "2 kayıt daha var" gibi.
- Tek ekrana bütün derinliği yığmak: sade profil gerçekten sade olmalıdır.

## 9. Aşama kabulü

Hepsi "evet" olmalıdır:

1. O aşamanın yolları (§6) hatasız, baştan sona ve **yalnız klavyeyle** yürüyor. Dokunmatik ekranlarda yalnız dokunarak.
2. Her menü satırı bir yere gidiyor; açılan ekran nereye döneceğini gösteriyor (U4).
3. Kişi, profil ve kurumdaki ürünler değişince menü belgedeki gibi değişiyor.
4. Telefon görünümünde yatay kaydırma ve üst üste binme yok.
5. R1'in dört kullanıcısı o aşamanın bir işini ekranda bitirebiliyor.
6. Menü adları belgeyle **harfi harfine** aynı; fark varsa teslim notunda nedeni var.

**Teslim notu (kısa):** ne çizildi · hangi düzeyde · belgeden sapmalar · işaretli tahminler · hangi tarayıcı ve klavyede denendi, hangisinde denenmedi · Mustafa'ya sorular.

**Aşama 1'de ayrıca:** 13 §3.1'deki kısayolları en az Chrome'da, Türkçe Q ve İngilizce klavyeyle dene; "Risk" yazanların sonucunu ayrı yaz.
