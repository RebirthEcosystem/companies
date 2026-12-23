# CMS gezinmesi · Taslak 3

Taslak 3 (23 Aralık): katalogda olup burada yazılmamış olanlar (içerik türleri, siteler, dışa aktarma) ve onaylanan yeni davranışlar (**M**) işlendi.

Taslak 2.1: Tur 8 çapraz denetimi (önizleme tuşu, sayfa arşivleme).

Taslak 2: ChatGPT'nin 21 Aralık değerlendirmesi işlendi (toplu değişiklik, sözleşme metinleri, medya, telefon, teyit ve bağımsız onay, en sık işlemler).

21 Aralık 2026 · Çalışma belgesi; bu klasör dışında hiçbir depoya aktarılmaz. Ortak gezinme kuralları Sürüm 1.7'ye dayanır; kural kodları oradandır.

**Kaynaklar:** Companies `cms.md` (çapalarıyla: tasarim, vitrin, diller, formlar, yayin, tasima); Design Lab 1.2 (CMS: Y · St; site ağacı ve sayfa editörü). **Ö** işaretli öğeler öneridir.

## 0. CMS'in gezinme ilkeleri

1. **Kip:** Tek yüzey (Y · St). Yönetim ekranı ile ziyaretçinin gördüğü site ayrı ortamlardır (`cms.md#yayin`); yayımlanan site ortak çubuk taşımaz (şablon haritası bölüm 4).
2. **Tasarım değişir, içerik kalır.** Gezinme bu ayrımı izler: içerik (sayfalar, yazılar, vitrin, diller) ile tasarım (tema, paket, bileşen) ayrı öğelerdir.
3. **Atama, hazırlık ve yayın ayrı adımlardır** (`cms.md#vitrin`); tasarımı değiştirmek de yayına almak değildir (K5).
4. **CMS satış yapmaz, fatura kesmez.** Ürün kartı ve teklif Ticari Çekirdek'tedir; CMS'ten açılır (K1, Y1). ERP'de açamadığı ama yetkili olduğu listeler için sol gezinmede **Ortak kayıtlar** grubu görünür: Ürünler · Fiyat listeleri · Teklifler (K8).
5. **Derinlik katmanlı** (T1). Ürün vitrini ürün sergileyen sitede, Diller birden çok dilde, çoklu site seçimi birden çok sitesi olan kurumda görünür.

## 1. Profiller

| | Sade | Standart | Yoğun |
|---|---|---|---|
| Kim | Sitesini kendisi açan işletme sahibi | Editör, form yanıtlayan, çeviri sorumlusu | Site sahibi ve tasarımcı, çok markalı kurumun web ekibi |
| Sol gezinme | Başlangıç · Sayfalar · Formlar · Yayın · Tasarım · Ayarlar | + Yazılar · İçerikler · Ürün vitrini · Medya · Diller | + İstatistikler · Taşıma ve yönlendirmeler |
| Başlangıç | İş hedefleri (bölüm 1.1) | Site özeti: yayında olan, taslak, onay bekleyen, yanıtsız form, **ziyaret özeti** (ölçüm açıksa) | Site ve dil bazında yayın durumu |
| AI Asistan | İlk site taslağı, metin önerisi | Çeviri, SEO önerisi | Tasarım paketi denetimi, toplu değişiklik etkisi |

### 1.1 Sade profilin başlangıcı (T2)

İş hedefleri: **İlk sayfamı hazırla** (başlangıç temasıyla, tasarım beklemeden; `cms.md`) · **Ürünlerimi sergile** (vitrin varsa) · **Tasarım paketimi hazırla** · **Alan adımı bağla** · **Sitemi yayımla**. Alan adı ve tasarım yayından önce zorunlu değildir; yayın adımında ne eksikse orada istenir.

## 2. Üst çubuk

| Öğe | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| Ürün kimliği "CMS" | CMS başlangıcı | Sol gezinmede Başlangıç | P5 |
| Çalışma bağlamı: **şirket · site · ortam** | Hangi markanın sitesinde ve taslakta mı yayında mı olduğumu bilmek | Komut: "Siteyi değiştir". Listenin altında **Siteler · Yeni site** (ortak Satış ve Yayın Noktaları ekranı, 12 §8) | Her site tek şirkete bağlı satış ve yayın noktasıdır; editör yetkisi siteye göredir (`cms.md`). Login'de CMS için site ve ortam seçilir (Companies `login.md`) |
| **Siteyi aç** (Ö) | Ziyaretçinin gördüğünü görmek | Yayın › paket satırı | Yayındaki siteye tek tık; ürün araç çubuğunda, ortak erişimlerin solunda |

## 3. Alt çubuk (masaüstü)

Yok. Sayfa editöründe alt kenarda **önizleme cihazı seçici** (masaüstü · tablet · telefon) ve dil seçici editörün parçasıdır, gezinme değildir (Ö).

## 4. Sol gezinme

| Öğe | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Başlangıç** | İş hedefleri ya da site özeti | CMS logosu | P5 |
| **Sayfalar** (site ağacı · Menüler · **Ortak bölümler** (M) sekmeleri; görünüm: **Arşivlenenler**) | Sayfayı bulmak, sırasını ve menüdeki yerini değiştirmek; editörü açmak | Komut araması; Siteyi aç'tan "Bu sayfayı düzenle" | CMS'in ana yüzeyi (DS 1.2). Ortak bölüm: üst ve alt bilgi, duyuru şeridi. Değişince etkilenen sayfa ve taslaklar gösterilir, canlı site kendiliğinden değişmez (K5). Arşivden dönen sayfa taslaktır |
| **Yazılar** (Yorumlar, sayısıyla · **Kategoriler ve etiketler** (M) sekmeleri; görünüm: Arşivlenenler) | Blog yazısı yazmak, yorumları incelemek | Komut | İçerik türü olarak sayfadan ayrı listelenir (`cms.md`); blog yoksa gizli (T1) · Ö |
| **İçerikler** (referans, ekip, şube…) | Aynı alanları taşıyan içerikleri doldurmak | Sayfadaki liste bölümü | K `cms.md`: alanlar bir kez tanımlanır (Tasarım › İçerik türleri), editör doldurur. En az bir tür varsa görünür |
| **Ürün vitrini** (şablon · seçkiler · site ataması) | 180 ürünü şablonla sergilemek, ana sayfa seçkisi | ERP ürün kartından "Web sitesindeki sayfa"; Orbit Yayın Matrisi | `cms.md#vitrin`; atama, hazırlık ve yayın ayrı adımlar |
| **Medya** | Siteye ait görselleri ve belgeleri bulmak, kırpım ve alternatif metin | Editördeki medya seçici (aynı kayıtlar); "AI Files'ta aç" | Ayrı öğe (ChatGPT ile mutabık): sitenin medya görünümü (karar 3); dosyanın fiziksel yönetimi ortak dosya hizmetinde (`cms.md#yayin`) |
| **Formlar ve yanıtlar** | Gelen başvuruyu doğru ekibe yönlendirmek; formu tanımlamak | Bildirim; İşlerim (bana atanan yanıt) | `cms.md#formlar`; yalnız yetkili olunan yanıtlar görünür |
| **Diller** | Hangi çevirinin "Kaynak değişti" durumunda olduğunu görmek | Sayfa editöründe dil sekmesi | `cms.md#diller`; tek dilli sitede gizli (T1) |
| **Yayın** (Yayında · Zamanlanmış · Onay bekleyen · Geçmiş paketler) | Neyin yayında olduğunu görmek, zamanlamak, önceki pakete dönmek | Editörde "Yayınla"; İşlerim › Onayımda | `cms.md#yayin`; yayın insan kararıdır |
| **Tasarım** (Tema · Tasarım paketi · Özel bileşenler · **İçerik türleri**) | Temayı değiştirmek, paket hazırlamak ve göndermek, gelen paketi denetlemek | Sayfa editörü: "Bu sayfanın şablonunu düzenle" · Site önizlemesi: "Tasarımı düzenle" · Ürün vitrini: "Ürün sayfası şablonunu düzenle" · Komut: "Tasarım" | `cms.md#tasarim`; ikinci yollar ChatGPT ile mutabık (S4). Ortak şablon değişikliği etkiyi önceden gösterir (K5) |
| **İstatistikler** | Temel ziyaret sayıları | Başlangıç özeti | Ölçüm ve izin ayarlarına bağlı (`cms.md`) |
| **Taşıma ve yönlendirmeler** | Eski adreslerin yeni sayfaya gitmesi · **İçeriği dışa aktar** (K) | Veri Entegrasyon Stüdyosu (içe aktarma) | `cms.md#tasima`; seyrek ama kritik |
| **Ayarlar** (en altta) | Site adresi ve alan adı · sözleşme metinleri ve sürümleri · sosyal ağ bağlantıları · ölçüm ve izin · yayın onay politikası · kurallar ve hatırlatmalar | Komut araması; sözleşme metinlerine E-Ticaret'in satış ve ödeme adımlarından bağlamsal bağlantı | A7. Sözleşme metinleri Ayarlar'da kalır (ChatGPT ile mutabık); metnin sürümü ve müşterinin kabul ettiği sürüm korunur (`cms.md#vitrin`) |

## 5. Sağ panel

| Panel | Ne zaman | İçerik | Neden burada |
|---|---|---|---|
| **Özellikler** | Sayfa editöründe bir bölüm ya da sayfa seçiliyken | Bölüm ayarları · zamanlama (kampanya alanı) · SEO başlığı ve açıklaması · dil durumu · sayfanın şablonu | Editörde içerikten ayrılmadan ayar (Ö) |
| **AI Asistan paneli** | Erişim 3 ya da editörde "Sor" | Bölüm 11 | Karar 1 |

## 6. Açılır menüler

| Yer | Açılır | İçerik |
|---|---|---|
| Üst çubuk | Çalışma bağlamı | Şirket · site · ortam (taslak / yayın) |
| Sayfalar araç çubuğu | Yeni | Sayfa · Şablondan sayfa · Klasör · Yönlendirme |
| Sayfa editörü | Bölüm ekle | Tasarımın izin verdiği bölümler (`cms.md`: editör izin verilen bölümleri ekler, sıralar, gizler) |
| Sayfa editörü | Yayınla ▾ | Şimdi yayınla · Zamanla · Onaya gönder (politikaya göre) |
| Yayınla ▾ | Yayından önce son kontrol | Zorunlu alan, eksik alternatif metin ve boş bağlantı listelenir; zorunlu olan yayını durdurur (site geneli tarama yoktur) |
| Tasarım | Paket ▾ | Tasarım paketi oluştur · Talimatı kopyala · ZIP olarak dışa aktar · Gelen paketi yükle ve denetle |
| Formlar ve yanıtlar | Yönlendir ▾ | CRM fırsat taslağı · Destek Masası talebi · Sorumluya ata |

## 7. Sağ tık menüleri

| Nerede | Satırlar |
|---|---|
| Site ağacında sayfa | Düzenle · Önizle · Alt sayfa ekle · Kopyala · Taşı · Menüye ekle. Arşivle yalnız "Daha fazla"dadır: yayındaki sayfayı ziyaretçiden kaldırır |
| Vitrin listesinde ürün | Ürün sayfasını önizle · Ürün kartını aç (CMS başlangıç görünümü) · Seçkiye ekle · Site atamasını kaldır (son kontrolü açar) |
| Editörde bölüm | Yukarı / aşağı taşı · Gizle · Kopyala · Bu bölümün şablonunu düzenle (K5) |
| Form yanıtı | Aç · Yönlendir › · Kapat |

Her satır eylem çubuğunda ya da açılırda da vardır.

## 8. Kayıt üzerindeki eylemler

| Kayıt | Birincil | Dönüşümler | Gönder / yayın | Daha fazla |
|---|---|---|---|---|
| Sayfa | Kaydet (taslak) | Şablondan yeni sayfa | Yayınla ▾ · Önizle | **Bu sayfanın şablonunu düzenle** (K5) · Çevirileri gör · Geçmiş · Arşivle |
| Ürün sayfası | Kaydet | — | Yayınla ▾ | **Ürün kartını aç** (Ticari Çekirdek, CMS başlangıç görünümü: sunum, açıklama, görseller; isteğe bağlı fiyat tek fiyat listesine yazılır ve onay eşiğinden geçer) · **Ürün sayfası şablonunu düzenle** |
| Şablon düzenleme | Kaydet | — | Değişikliği yayına hazırla | Etki seçimi: **Yalnız bu sayfa** · **Bu şablonu kullanan 180 ürün sayfası** (şablon yetkisiyle); kaydetmek yayınlamaz (K5) |
| Ürün vitrini (seçili ürünler) | **Toplu düzenle** | — | Değişikliği yayına hazırla | Üç ayrı toplu işlem, sahibine göre (K7): ortak ticari açıklama ve ana görsel → Ticari Çekirdek'te açılır · siteye özgü içerik → CMS · ortak sayfa tasarımı → şablon. Önizlemede etkilenen kayıtlar, mevcut ve yeni değerler, istisnalar (ör. elle özelleştirilmiş 12 ürünü koru), yayın etkisi |
| Form yanıtı | Yanıtla | CRM fırsat taslağı · Destek talebi | — | Sorumluya ata · Kapat |
| Gelen tasarım paketi | Önizle (canlı siteyi etkilemeden) | — | Yayınla ▾ | **Düzeltme talimatı oluştur** (ör. sayfaya gömülü telefon; `cms.md#tasarim`) |
| Yayın paketi | Kendi yetkisindeyse **Teyit et**; politika bağımsız onay istiyorsa **Bağımsız onaya gönder** (İ3) | — | — | Önceki pakete dön · İçeriği gör (dil, medya sürümleri) |
| Özel bileşen | Sürümü ve istediği alanları incele | — | Erişim izni ver | Ayar şeması (`cms.md`) |

## 9. Klavye kısayolları

| Kısayol | İşlev | Kaynak |
|---|---|---|
| `Ctrl K` | Arama ve komut ("Tasarım", sayfa adı, "Kaynak değişti") | E1 |
| `G` sonra `H` | Home | E4 |
| `Ctrl S` | Taslağı kaydet | Ö |
| `Alt O` | Önizleme | Ö. `Ctrl Shift O` bırakıldı: Chrome'da yer işareti yöneticisini açar. `Ctrl P` tarayıcının yazdırmasında kalır |
| `/` (boş satırda) | Bölüm ekle | Ö |
| `Alt` + `↑` / `↓` | Seçili bölümü taşı | Ö |
| `?` | Kısayol listesi | Ö |

## 10. Mobil gezinme (Cep)

CMS'in Cep yüzü Design Lab'de tanımlı değil (B). Telefonda: fotoğraf ekleme, içerik düzeltme, başvuruları değerlendirme, önizleme ve yetkili yayın kararları (ChatGPT ile mutabık).

`Başlangıç | Formlar | + | Yayın | Ara`

| Öğe | İhtiyaç | Neden alt çubukta |
|---|---|---|
| Başlangıç | Site durumu | Göz atma |
| Formlar | Gelen başvuruyu değerlendirmek ve yönlendirmek | En zamana duyarlı iş |
| `+` | Fotoğraf yükle (medya) · Yazı taslağı · Metin düzelt (seçili sayfada) | Sahadan içerik |
| Yayın | Önizlemek; kendi yetkisindeki yayını **teyit etmek** ya da kendisine düşen **bağımsız onayı** vermek (İ3) | Yayın kararı telefonda verilebilir |
| Ara | Sayfa, yazı, ürün | Cep kipinde arama |

Kapsamlı şablon tasarımı ve toplu düzenleme masaüstünde kalır.

## 11. AI Asistan üzerinden erişilen işlemler

| İşlem | Davranış | Kaynak |
|---|---|---|
| "İlk site taslağını hazırla" | İzin verilen şirket ve ürün bilgisinden taslak; kaynağı eksik sertifika iddiası incelemeye ayrılır | `cms.md#tasarim` |
| "Değişen İngilizce alanları çevir" | Öneri olarak; kullanıcı kabul edene kadar yayına girmez; onaylı terimler korunur | `cms.md#diller` |
| "Bu sayfanın SEO açıklamasını öner" | Özellikler panelinde öneri | Ö |
| "Hangi formlar yanıtsız?" | Formlar ve yanıtlar görünümüne götürür | Ö |
| "Tasarım paketi oluştur" | Paketi hazırlar; dışarı çıkmadan önce içerik gösterilir; müşteri kaydı, iç ticari veri ve gizli anahtar girmez | `cms.md#tasarim` |
| "Bu şablon değişikliği neyi etkiler?" | Etkilenen sayfaları listeler (K5) | Ö |

**Sınırlar:** Yayın insan kararıdır; ajan kendi önerisini onaylayamaz; bağımsız onay gerektiren yayını ajan veremez.

## 12. Dört kullanıcıyla sınama (R1)

| Kullanıcı | Senaryo | Yol | Sonuç |
|---|---|---|---|
| İlk kez kullanan işletme sahibi | Tasarım beklemeden ilk sayfayı yayımlamak | Başlangıç › "İlk sayfamı hazırla" → başlangıç teması → Yayınla | Tamamlanır; alan adı yayın adımında istenir (T2) |
| Deneyimli operasyon çalışanı | 30 ürün sayfasında görsel güncellemek | Ürün vitrini → sağ tık → editör; `Ctrl S`, `Alt ↑↓` | Hızlı. Toplu görsel değiştirme **Toplu düzenle** ile yapılır (bölüm 8, K7) |
| Kurumsal yönetici | Editöre yalnız bir sitede yetki vermek | Yönetim Merkezi (A3); CMS Ayarlar › yayın onay politikası | Ulaşılır; yetki CMS'te değil Yönetim Merkezi'nde |
| Yapay zekâya iş devreden | "Kampanya alanını cuma akşamına kadar göster" | AI Asistan → bölümün zamanlaması (taslak) → yayın teyidi | Menü bilmeden başlar; yayın insan teyitli |

## 13. Kapanan sorular (ChatGPT, 21 Aralık)

| # | Soru | Karar |
|---|---|---|
| 1 | Toplu değişiklik | Gerekli; üç ayrı toplu işlem, sahibine göre (K7; bölüm 8) |
| 2 | Sözleşme metinleri | Ayarlar'da; E-Ticaret'ten bağlamsal bağlantı; kabul edilen sürüm korunur |
| 3 | Medya | Ayrı öğe; editördeki seçici aynı kayıtları kullanır; dosya ortak dosya hizmetinde |


**Sonraya bırakılanlar:** site genelinde eksik listesi · otomatik site haritası · süreli önizleme bağlantısı · üyelere özel sayfa, A/B testi, randevu.

## 14. En sık işlemler (R2)

Hepsi **varsayım**; kullanım verisiyle doğrulanacak.

| # | İşlem | En erişilebilir yeri |
|---|---|---|
| 1 | Sayfa metnini düzenlemek | Sayfalar › editör · Siteyi aç'tan "Bu sayfayı düzenle" · telefonda `+` |
| 2 | Görsel eklemek ya da değiştirmek | Editörde medya seçici · Medya · telefonda `+` |
| 3 | Taslağı önizlemek | Editörde Önizle · `Alt O` |
| 4 | Yayınlamak ya da zamanlamak | Editörde Yayınla ▾ · Yayın |
| 5 | Gelen formu yönlendirmek | Formlar ve yanıtlar · telefonda Formlar |
| 6 | Yazı yayımlamak | Yazılar |
| 7 | "Kaynak değişti" çevirilerini güncellemek | Diller · editörde dil sekmesi |
| 8 | Ürün sayfasını ve seçkiyi güncellemek | Ürün vitrini |
