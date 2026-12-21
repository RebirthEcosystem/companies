# Gezinme denemesi · ERP, CRM, CMS · Taslak 1.1

21 Aralık 2026 · Ortak gezinme kurallarının (`01-ortak-gezinme-kurallari.md`) üç üründe sınanması. Bu üç ürün aynı ticari kaydı (ürün, cari, teklif) farklı amaçla kullanır (ChatGPT önerisi). Çalışma belgesidir; bu klasör dışında hiçbir depoya aktarılmaz.

**Durum: yerini ürün belgelerine bıraktı** (`03-erp.md`, `04-crm.md`, `05-cms.md`). Bu belge kuralların ilk sınaması ve kapanan soruların kaydı olarak kalır.

**Okuma:** Her gezinme öğesi üç soruya yanıt verir (kural G1): **İhtiyaç**, **Diğer yollar**, **Neden burada**. Kaynak sütunu: **K** Companies ya da menü v5'te var; **Ö** bu çalışmanın önerisi.

---

## 1. ERP · Tezgâh (T · Yğ)

**Üst çubuk:** sekiz ortak erişim (kurallar E). Kapsam çipinde şirket, şube ve dönem (K, Companies ERP 13).

### 1.1 Ray

Menü v5'in rayı korunur; **opsiyonel uygulama düğmeleri kaldırılır** (karar 2).

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| `ANA` Başlangıç | Günün durumunu ve kokpiti görmek | ERP logosu (ürün kimliği ERP başlangıcına götürür) | ERP kullanıcısının günü kokpitle başlar; Home'a gitmeden | K (menü v5) |
| `İŞ` İşlerim | ERP'de bana atanmış ya da kararımı bekleyen işler | Üst çubuk İşlerim (bütün uygulamalar); alan panellerinin Bekleyenler yuvası (alanın bütün kuyruğu) | Yoğun kullanıcı raydan ayrılmadan kendi işine döner. Ortak İşlerim'in **ERP** süzgeçli görünümü; süzgeç görünür ve kaldırılabilir (kurallar İ) | K (menü v5 §4); ChatGPT |
| `FAV` Favoriler | Sık kullandığım satırlar | Komut araması | Kişisel kısayol; raydan tek tıkla | K |
| `SA` Satış · `AL` Satın Alma · `CR` Cari · `ÜR` Ürünler · `DP` Stok ve Depo · `FN` Finans · `MH` Muhasebe | O alanın işini başlatmak, kaydını bulmak, kuyruğunu görmek | Komut araması; kayıttan geçiş | ERP'nin iş alanları; rol düzeni gizleyebilir | K (menü v5) |
| `ED` e-Dönüşüm | e-belgeleri ve istisnaları çalışmak | Faturadaki e-belge sekmesi; İşlerim'deki hatalı gönderim | Muhasebeci belgeyi değil e-belgeyi çalışır | K (menü v5 §4) |
| `BL` Belgeler | Bütün ticari belgeler tek listede | Alan panellerindeki Kayıtlar | Belge türünü bilmeden arama | K |
| `RP` Raporlar ve Analiz | İş sorusunun cevabını bulmak | Alanın İzleme ve analiz yuvası; komut araması | 104 yeteneğin tek keşif yeri | K |
| `TÜM` Tümü | Seyrek kullanılanı bulmak; ERP ayarları | Komut araması | Keşfet kataloğu, ortak araçlar, **ERP Ayarları** | K; Ö: "Uygulamalar" bölümü çıkarıldı (Hub'a), "Yönetim" Yönetim Merkezi'ne bağlantı |

**Raydan çıkanlar** (karar 2): `KN` Kanallar, `PS` POS, `ÜT` Üretim, `PZ` Pazarlama, `PR` Proje ve Servis; CRM'in Cari paneline eklediği satırlar ve CMS'in `TÜM` içindeki yeri. Bu uygulamalar Hub'dan açılır; ERP'den bağlamsal geçişle ulaşılır (aşağıda 1.3).

### 1.2 Alan paneli örneği · Cari (CR)

| Yuva · öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Başlat** · Yeni cari | Yeni müşteri ya da tedarikçi açmak | Komut; CRM'de fırsat kazanılınca; Destek'te ticari ilişki doğunca | Cari açmak ticari ilişkinin başlangıcıdır; Kişi ve Kuruluş'tan bağlanır | K |
| Başlat · Mutabakat gönder | Bakiye mutabakatı istemek | Cari kartın eylemi | Toplu gönderim alan işidir | K |
| **Kayıtlar** · Cariler (görünümler: müşteriler, tedarikçiler, borçlular, riskli, arşiv) | Cariyi bulmak | Komut; kayıt bağlantıları | Tek liste, görünümleri sekmede (G4) | K |
| Kayıtlar · Açık kalemler | Hangi fatura açık, hangi söz verildi | Cari kart sekmesi | Tahsilat ekibi carilerden değil kalemlerden çalışır | K |
| **Bekleyenler** · Vadesi geçen alacaklar | Tahsilata başlamak | Finans ve Satış panelinde aynı kuyruk; İşlerim'de yalnız bana atananlar | Alanın bütün kuyruğu; 500 kalemin hepsi kişisel İşlerim'e düşmez (kurallar İ) | K; ChatGPT |
| Bekleyenler · Limit aşanlar | Risk istisnası kararı | İşlerim (Onayımda) | Risk cari kararıdır | K |
| Bekleyenler · **Kur farkları** | Dövizli carilerde kapanmayan TL farkını kesmek | Finans › Bekleyenler (ikinci giriş, aynı kayıtlar); İşlerim (bana atanmış incelemeler); cari kartın kur farkları; toplu karar ekranı | **Ana giriş Cari:** kur farkı cari açık kaleminden doğar (Companies ERP 15). Dönem sonu döviz değerlemesi ayrı Muhasebe işlemidir (kurallar İ2) | ChatGPT |
| **İzleme ve analiz** · Alacak yaşlandırma · Dövizli bakiye ve kur farkı | Riski ve döviz pozisyonunu görmek | Raporlar ve Analiz | Cari alanının iş sorusu | K |
| Panel sonu · Cari ayarları | Kur politikasını, cari tanımlarını değiştirmek | Tümü › ERP Ayarları; komut araması | Ayrı ekran değil; **ERP Ayarları'nın Cari bölümüne kısayol** (kurallar A7) | ChatGPT |

Öteki alanların panelleri menü v5 §5'teki gibi kalır; her satır bu tablo biçiminde yeniden yazılacak.

### 1.3 ERP'den bağlamsal geçişler ("İlgili uygulamalar")

Ray düğmesi değil; kaydın içindeki bağlantı (kural U2). Yalnız kurumun edindiği uygulamalar görünür (K3).

| Nereden | Bağlantı | Gider | İhtiyaç |
|---|---|---|---|
| Cari kart | Fırsatlar · Görüşmeler | CRM | Müşteriyle süren satış ilişkisini görmek |
| Cari kart | Talepler | Destek Masası | Açık destek taleplerini görmek |
| Ürün kartı | Web sitesindeki sayfa | CMS | Ürünün sitede nasıl göründüğünü görmek |
| Ürün kartı | Yayın Matrisi | Orbit | Ürünün hangi noktada yayında olduğunu görmek |
| Satış siparişi | Üretim durumu | MRP | Siparişin üretim aşamasını görmek |
| Sevkiyat | Koliler | Lojistik | Kolilerin nerede olduğunu görmek |
| Teklif | Fırsat | CRM | Teklifin bağlı olduğu fırsat |

### 1.4 İşi söyleyerek yapmak (E2)

"Ekin Bayi'nin vadesi geçen faturalarını göster", "Atlas Yapı'ya kur farkı faturası hazırla": komut alanı ve AI Asistan aynı komut kaydını kullanır; kesinleştirme ve onay kuralları değişmez (Ö).

---

## 2. CRM · Tek yüzey (Y · St), telefonda Cep

**Üst çubuk:** sekiz ortak erişim. Kapsam: şirket; satış ekibi (K, Companies CRM).

### 2.1 Sol gezinme (masaüstü)

Companies CRM sayfasının sorularından türetildi (Ö: sıra ve adlar).

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Bugün** (CRM'in başlangıcı; CRM logosu buraya götürür) | Satış günümü yönetmek: bugünkü görüşmeler, aranacak müşteriler, yanıt gelmeyen teklifler, uzun süredir hareketsiz fırsatlar, verilmiş sözler, hedefin gerçekleşmesi, AI Asistan'ın önerdiği öncelikli görüşmeler | İşlerim'de yalnız bana atanmış CRM görevleri; Home kartı | **Ayrı ekran olarak kalır:** İşlerim sorumluluklarımı, Bugün satış günümü gösterir. Çoğu satır sinyaldir, görev değildir; kullanıcı ya da yetkili otomasyon sinyalden görev üretebilir (kurallar İ1, P5) | ChatGPT; K (Companies "sıradaki adım") |
| **Fırsatlar** (pano + liste görünümü) | Fırsatı aşamasında ilerletmek | Cari karttan "Fırsatlar"; AI Mail'den fırsat taslağı | CRM'in ana nesnesi | K (Companies `crm.md#ilk-temas`) |
| **Hesaplar** | Bir müşterideki bütün ilişkiyi ve satın alma komitesini görmek | Kişi ve Kuruluş kartı; cari kart | Kurumsal satışta karar masası hesap düzeyindedir | K (`crm.md#hesap`) |
| **Kişiler** | Karar verici, etkileyen, kullanıcı kim | AI Contacts; Kişi ve Kuruluş | Kişi kaydı Kişi ve Kuruluş'ta; CRM rolü gösterir | K (CRM'de ikinci kişi kartı yok) |
| **Tahmin** | Dönem tahmini, temsilci taahhüdü, müdür düzeltmesi | Raporlar | Cuma toplantısının tek ekranı | K (`crm.md#tahmin`) |
| **Bayi tescilleri** | İki bayinin aynı projeyi bildirmesini çözmek | B2B portalı (giriş); İşlerim (karar) | Tescil kararı CRM'de, giriş B2B'de | K (`crm.md#bayi`) |
| **Sonuçlar** (kazanılan, kaybedilen, nedenler) | Neden kaybettik, kazandığımız iş nasıl bitti | Raporlar | Kayıp nedeni CRM'de tek kayıt | K (`crm.md#sonuc`) |
| **Ayarlar** (sol gezinmenin en altı) | Aşamalar, kayıp nedenleri, ekip hedefleri | Komut araması | Ayar ekranı; ana çalışma ekranı değil (kurallar G2, A7) | Ö |

**CRM'de olmayanlar:** teklif belgesi (Ticari Çekirdek; fırsattan açılır), segment ve kampanya (Pazarlama), prim (kapsam dışı) (K).

### 2.2 Telefon (Cep) · alt çubuk

`Bugün | Fırsatlar | + | Hesaplar | Ara` (ChatGPT; kurallar P2a)

| Öğe | İhtiyaç | Neden alt çubukta |
|---|---|---|
| Bugün | Görüşme öncesi sıradaki adım | Sahada en çok açılan |
| Fırsatlar | Görüşmeden sonra aşamayı güncellemek | Tek elle ilerletme |
| `+` (eylem, sekme değil) | Sesli not ("lobiden çıkarken telefona bir not", Companies `crm.md`), görüşme kaydı, yeni fırsat | Hızlı eylemler tek düğmede; yeni eylem sekme eklemez |
| Hesaplar | Görüşmeye girmeden müşterinin karar masasını görmek | Kurumsal satışın hesap düzeyi |
| Ara | Kişiyi ya da hesabı bulmak | Cep kipinde arama alt çubuktadır (DS 04) |

### 2.3 Ortak kayıtlar CRM'den

| Kayıt | CRM'den nasıl açılır | Görünen | Dönüş |
|---|---|---|---|
| Cari hesap | Hesaptan "Cari kart" | Kurumun Ticari Çekirdek yeteneği ve kullanıcının alan ve işlem yetkisine göre (kurallar Y1); ERP edisyonu tek başına belirleyici değil | Hesap |
| Teklif | Fırsattan "Teklifi aç" | Teklif belgesi; düzenleme yetkiye göre | Fırsat |
| Satış siparişi | Kazanılan fırsattan | Sipariş durumu | Fırsat |

---

## 3. CMS · Tek yüzey (Y · St)

**Üst çubuk:** sekiz ortak erişim. Kapsam: şirket ve **site** (K, Companies CMS ve Design Lab 1.2).

### 3.1 Sol gezinme

| Öğe | İhtiyaç | Diğer yollar | Neden burada | Kaynak |
|---|---|---|---|---|
| **Site ağacı** | Sayfayı bulmak, düzenlemek, sırayı değiştirmek | Komut araması | CMS'in ana yüzeyi; editör buradan açılır | K (DS 03 "Site ağacı + sayfa editörü"; `cms.md`) |
| **Ürün vitrini** | 180 ürünü şablonla sergilemek, seçki hazırlamak | ERP ürün kartından "Web sitesindeki sayfa" | Ürün sayfası şablonu ve seçkiler vitrin işidir | K (`cms.md#vitrin`) |
| **Diller** | Hangi çevirinin güncelliğini kaybettiğini görmek | Sayfa editöründe dil sekmesi | Çok dilli sitede "Kaynak değişti" kuyruğu | K (`cms.md#diller`) |
| **Formlar ve başvurular** | Gelen formu doğru ekibe yönlendirmek | Destek Masası, CRM (yönlendirilmiş olanlar) | Genel sorular CMS'te kalır | K (`cms.md#formlar`) |
| **Yayın** | Neyin yayında, neyin taslakta olduğunu görmek; zamanlamak | Sayfa editörünün yayın düğmesi | Yayın insan kararıdır; tek bakış | K (`cms.md#yayin`) |
| **Tasarım** | Temayı değiştirmek, tasarım paketi göndermek | Komut araması (başka doğal yol bulunamadı) | Tasarım içerikten ayrıdır; seyrek ama tasarımcının ana ekranı | K (`cms.md#tasarim`) |
| **Taşıma ve yönlendirmeler** | Eski adreslerin yeni sayfaya gitmesi | Veri Entegrasyon Stüdyosu (içe aktarma) | Site taşıması seyrek ama kritik | K (`cms.md#tasima`) |
| **Ayarlar** (sol gezinmenin en altı) | Site adresi, alan adı, sözleşme metni sürümleri | Komut araması | Ayar ekranı (G2, A7); sözleşme metinleri CMS'te | K / Ö |

### 3.2 Ortak kayıtlar CMS'ten (kural K2'nin sınandığı yer)

| Kayıt | CMS'ten nasıl açılır | CMS kullanıcısının gördüğü | Görmediği | Kaynak |
|---|---|---|---|---|
| Ürün kartı | Ürün vitrininde ürünü seçmek | Başlangıç görünümü: web sunumu, açıklama, görseller, site seçimi, isteğe bağlı fiyat (tek fiyat listesine yazılır). Öteki bölümlere sekmeyle, yalnız yetkisi varsa | ERP menüleri; yetkisi yoksa stok hareketleri, maliyet, muhasebe (yüklenmez, kurallar K2) | K (`cms.md` tekil paket satırı); ChatGPT |
| Teklif isteği | Formdan | Başvuru ve yönlendirme | Teklif belgesi (yetkisi varsa "Teklifi aç") | K |
| Satış ve yayın noktası | Ayarlar › site | Sitenin nokta kaydı | Öteki noktalar | K |

---

## 4. Üç ürünün sınadığı kurallar

| Kural | ERP | CRM | CMS | Sonuç |
|---|---|---|---|---|
| G1 üç soru | Uygulandı | Uygulandı | Uygulandı | Taslak 1'de CRM Ayarlar, CMS Tasarım ve CMS Ayarlar satırlarında "diğer yollar" boştu; sonuç yanlışlıkla "yanıtsız satır yok" diyordu. Düzeltildi: üçünün ikinci yolu yalnız komut araması. Ayar satırları G2'nin istisnasına girer; CMS Tasarım için doğal ikinci yol açık soru |
| U2 ana giriş kapısı olmaz | Raydan yedi uygulama çıktı | — | — | Menü v5 §6 değişir |
| K1–K2 ortak kart | — | Cari kart özeti | Ürün kartı web sunumu başlangıç görünümüyle | Başlangıç görünümü + sekme; yetkisiz alan yüklenmez |
| P2 kip ve gezinme | T: ray + panel | Y: sol liste; C: alt çubuk ve `+` | Y: sol liste | Dört yuva yalnız T'de zorunlu |
| A7 uygulama ayarları | Tümü › ERP Ayarları; panel sonu kısayol | Sol gezinmenin en altı | Sol gezinmenin en altı | Tek davranış, kipe göre yerleşim |

## 5. Kapanan sorular (ChatGPT, 21 Aralık)

| # | Soru | Karar |
|---|---|---|
| 1 | ERP rayındaki `İŞ` | Kalır; ERP süzgeçli ortak İşlerim, süzgeç kaldırılabilir. Operasyonel kuyruk ile kişisel görev ayrı |
| 2 | Uygulama ayarlarının yeri | Tek davranış, kipe göre yerleşim (kurallar A7) |
| 3 | CRM Bugün ve İşlerim | Bugün ayrı ekran ve CRM'in başlangıcı; sinyal ile görev ayrı |
| 4 | Ürün kartı: sekme mi, açılış görünümü mü | İkisi birlikte; üç sınırla (kurallar K1–K2) |
| 5 | Kur farkı kuyruğu | Cari ana giriş, Finans ikinci giriş; aynı kayıtlar (kurallar İ2) |

## 6. Açık kalan

Yok. CMS Tasarım ekranının ikinci doğal yolu kapandı: sayfa editörü, site önizlemesi ve ürün vitrininden şablon düzenleme (kurallar K5, S4).
