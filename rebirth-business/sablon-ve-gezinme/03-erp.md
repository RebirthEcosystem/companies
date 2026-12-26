# ERP gezinmesi · Taslak 3

Taslak 3 (23 Aralık): menü, Mustafa'nın kabul ettiği Satın Alma, Finans ve Muhasebe prototipleriyle eşitlendi (**PR**); dış incelemede onaylanan yeni davranışlar eklendi (**M**). Prototipin kabulü ekran ve kullanım içindir; içindeki ticari politika kararı ayrıca onaylanır.

Taslak 2.1: Tur 8 çapraz denetimi (Çıktı al, İçe aktar'ın yeri, sağ tık sınırı, ortak kısayollar, siparişten üretime geçiş).

Taslak 2: ChatGPT'nin 21 Aralık değerlendirmesi işlendi (menü adları, Stok ve Depo eşiği, Bekleyen işlerim, finansal projeler, sağ panel, telefon, profil önerisi, kısayollar, en sık işlemler).

23 Aralık 2026 · Çalışma belgesi; bu klasör dışında hiçbir depoya aktarılmaz. Ortak gezinme kuralları Sürüm 1.7'ye (`01-ortak-gezinme-kurallari.md`) dayanır; kural kodları (T0, G1, İ2, K1…) oradandır.

**Kaynaklar:** Companies `erp.md` (bölüm numaralarıyla, ör. ERP 14); menü v5 (Design Lab `docs/Rebirth_V2_Menu_Mimarisi_v5.md`, bölüm numaralarıyla, ör. v5 §5). **Ö** işaretli öğeler bu çalışmanın önerisidir.

**Üç soru (G1):** Her satırda *İhtiyaç* (kullanıcı neden arar), *Diğer yollar* (başka nereden ulaşır), *Neden burada* sütunları vardır. Menü v5'ten aynen gelen ve gerekçesi açık satırlarda gerekçe kısa tutuldu.

## 0. ERP'nin gezinme ilkeleri

1. **Tek ERP, üç kullanım profili** (T0, T3). Sade, standart ve yoğun profil aynı rayı, aynı alan adlarını ve aynı komutları kullanır; profil yalnız neyin öne çıktığını değiştirir. İşletme büyüdüğünde kullanıcı yeni bir menü öğrenmez, raya yeni alanlar gelir.
2. **Çalışma ortamı her profilde Tezgâh.** Sade profilde pencereler tek pencere ağırlıklı açılır; Tezgâh'ın çok pencere yeteneği yerinde durur.
3. **Dört yapı taşı** (v5 §3): Başlat, Kayıtlar, Bekleyenler, İzleme ve analiz. Belge dönüşümü menü satırı değildir; kaydın eylemidir.
4. **Opsiyonel uygulama düğmesi yok** (karar 2, U2). CRM, POS, MRP, CMS, Orbit, Pazarlama ve Servis'e Hub'dan ya da kayıttaki "İlgili uygulamalar"dan gidilir (bölüm 10).
5. **Derinlik katmanlı** (T1). Çok şirket, grup raporu, lot, finansal proje, e-Dönüşüm gibi öğeler yalnız kurumun kullandığı yetenekle görünür.

## 1. Profiller ve başlangıç

| | Sade | Standart | Yoğun |
|---|---|---|---|
| Kim | İlk kez ERP kullanan işletme sahibi; tek kişilik ofis | Rolü belli çalışan (satış, satın alma, depo, finans) | Muhasebeci, yoğun veri giren operatör, çok şirketli yapıdaki uzman |
| Ray (orta bölüm) | Satış · Satın Alma · Cari · Ürünler · Finans (+ Stok ve Depo, stok izleniyorsa); **tam metin ve açıklamalı** (T5) | Başlangıç düzenine göre (v5 §9); tam metin | Kullanıcının düzeni; daraltılmış ray (iki harfli kodlar) seçilebilir |
| `ANA` açılınca | İş hedefleri + para özeti (bölüm 1.1) | Kişisel kokpit | Kayıtlı çalışma düzeni (pencereler yerinde) |
| Panel satırları | Çekirdek satırlar; İzleme ve analiz yuvası en fazla iki satır | Rolün önerdiği izleme ve analizler | Sabitlenmiş satırlar |
| Pencere | Yeni kayıt mevcut pencerenin yerine açılır; "Yan yana aç" isteğe bağlı | Yeni pencere | Yeni pencere; düzen kaydedilir |
| Yoğunluk | Rahat | Standart | Yoğun |

**Profil nasıl belirlenir (Ö):** İlk girişte tasarım terimi sorulmaz (T3). Rol ve iş bilgisi kullanıcının kendisinden gelir: kurumu açan kişiye "Bu hesabı daha çok ne için kullanacaksınız?" sorusu iş diliyle sorulur (teklif ve satış · alış ve stok · para ve tahsilat · muhasebe · hepsi). Davet edilen çalışanın profilini yönetici rolle birlikte önerir. Profil sonradan Tümü › Çalışma düzenim'den değişir. ERP öneri sunabilir; açık tercih olmadan düzeni değiştirmez; kullanıcı dener, geri döner ya da öneriyi kapatır (T3a). Profil yetki değildir.

**Sade profilde Stok ve Depo ile Muhasebe:** **Stok ve Depo**, ilk stoklu ürün oluşturulduğunda ya da kullanıcı stok takibini açtığında rayda belirir; tek depolu işletme de stoğunu her gün izler (ChatGPT). **Muhasebe**, muhasebe yeteneği kullanılmaya başlandığında belirir (Ö). İkisi de kullanıcıya bir kez bildirilir. Gizli alan erişilmez değildir; komut aramasında her zaman çıkar (v5 §9).

### 1.1 Sade profilin başlangıcı

| Bölüm | İçerik | İhtiyaç | Neden burada |
|---|---|---|---|
| **İş hedefleri** (T2) | İlk müşterimi ekle · Ürünlerimi içeri aktar · İlk teklifimi hazırla · İlk satışımı yap · Banka hesabımı bağla | "Bu yazılımla ilk ne yapacağım?" | Kurulum listesi değil, ilk gerçek iş. Hedef tamamlanınca çekilir; liste bitince bölüm kaybolur |
| **Para özeti** | Kasa ve banka toplamı · Bekleyen tahsilat · Yaklaşan ödemeler | Küçük işletme sahibinin ilk sorusu "param ne durumda?" | `FN` alanına ve `CR` Bekleyenler'e götürür |
| **Bekleyen işlerim** | İşlerim'in ilk üç satırı (Onayımda, Bana atanan, Beklediklerim) | Onay ve atama | Tamamı `İŞ`'te. Ad "Bekleyenler" değil: o ad alanların operasyonel kuyruğudur (İ) |
| **Sor** | AI Asistan giriş satırı: "Ne yapmak istiyorsunuz?" | Menüyü bilmeden başlamak | Sade profilde AI Asistan rehberdir (bölüm 12) |

Zorunluluk yalnız gerektiren işlemden önce gelir: ilk satış faturası kesilirken e-belge kurulumu, ilk sevkte depo, ilk banka eşleştirmede banka bağlantısı istenir. Teklif için hiçbiri gerekmez (T2).

**Menü adları (karar, kurallar T5):** Alan adları her profilde aynıdır. Sade profilde ray tam metin ve açıklamalıdır; gündelik dil ("müşterilerim", "param", "kazancım") eşanlamlı olarak aramada çalışır. Açıklama ve eşanlamlı tablosu kurallar T5'tedir.

## 2. Üst çubuk

Sekiz ortak erişim (kurallar E). ERP'ye özgü olanlar:

| Öğe | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| Ürün kimliği "ERP" | ERP başlangıcına dönmek | Rayda `ANA` | Ürün kimliği her üründe ürün başlangıcına götürür (E, P5) |
| Çalışma bağlamı çipi: **şirket · şube · dönem** | Kimin adına, hangi şube ve dönemde çalıştığımı görmek ve değiştirmek | Komut: "Çalışma şirketini değiştir", "Dönemi değiştir" | ERP 13: üst çubukta şirket, şube ve dönem görünür. Görüntüleme kapsamı yalnız çok şirketli kurumda görünür (T1) |
| Açık belgede **kaydın şirketi** | Açtığım belge başka şirketinse fark etmek | — | ERP 13: açık belgede kaydın şirketi ayrıca görünür. Pencere başlığındadır, üst çubukta değil |

## 3. Alt çubuk (masaüstü)

Tezgâh'ın **iş rafı** (erişim 8'in açık çalışmalar yarısı; karar 5).

| Öğe | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| Açık pencereler | Yarım bıraktığım teklife dönmek (ERP 02) | Komut aramasında "Açık pencereler" | Tezgâh'ın kalıcı yeri; pencere kaybolmaz |
| Taslaklar | Kaydetmediğim belgeyi bulmak | Belgeler › Taslaklar görünümü | Yarım iş kaybolmaz (E1) |
| Arka plan işleri | 5.000 faturalık dışa aktarımın durumu (ERP 02) | Bildirim (iş bitince) | Süren iş, bildirim değildir |
| Çalışma düzenleri | "Satış düzeni" ile "Satın alma düzeni" arasında geçmek (ERP 02) | Tümü › Çalışma düzenim | Yalnız yoğun profilde görünür; düzen pencere dizilişidir |

## 4. Sol ray ve alan panelleri

### 4.1 Ray

| Öğe | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| `ANA` Başlangıç | Günün durumu; sade profilde iş hedefleri | ERP logosu | ERP içinde Home'a gitmeden başlangıç |
| `İŞ` İşlerim | ERP'deki Onayımda, Bana atanan, Beklediklerim | Üst çubuk İşlerim (bütün uygulamalar) | Ortak İşlerim'in **ERP** süzgeçli görünümü; süzgeç görünür ve kaldırılabilir (İ) |
| `FAV` Favoriler | Sabitlediğim satır, görünüm, kuyruk, rapor ya da kayıt | Komut araması | Favori komut kimliği tutar, menü değişince bozulmaz (v5 §8) |
| `SA` `AL` `CR` `ÜR` `DP` `FN` `MH` | Alanın işini başlatmak, kaydını bulmak, kuyruğunu çalışmak | Komut araması; kayıttan geçiş | İş alanları; profil hangilerinin görüneceğini seçer |
| `ED` e-Dönüşüm | e-belgeleri ve istisnaları çalışmak | Faturadaki e-belge sekmesi; İşlerim'deki hatalı gönderim | v5 §4. Ülke paketi e-belge gerektiriyorsa görünür (T1); ABD'de yoktur |
| `BL` Belgeler | Türünü bilmeden belge bulmak | Alan panellerindeki Kayıtlar | Bütün ticari belgeler tek listede |
| `RP` Raporlar ve Analiz | İş sorusunun cevabı | Alanın İzleme ve analiz yuvası | Yeteneklerin tek keşif yeri (v5 §4) |
| `TÜM` Tümü | Seyrek kullanılan, ayarlar, araçlar | Komut araması | Bölüm 4.10 |

Ray düğmesinin üzerine gelince ya da tıklayınca **alan paneli** açılır (v5 §4). Panel sırası sabittir: Başlat · Kayıtlar · Bekleyenler · İzleme ve analiz; sonunda "Alan: bütün izleme ve analizler", "Alan: tümünü Keşfet'te gör" ve alan ayarlarına kısayol (A7).

### 4.2 `SA` Satış

| Yuva · satır | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Başlat** · Yeni teklif | Fiyat istenen müşteriye teklif | CRM fırsatından "Teklif hazırla"; cari kartından; komut | Satışın ilk belgesi |
| Başlat · Yeni sipariş | Teklifsiz gelen siparişi girmek | Teklifte "Siparişe çevir"; AI Mail'den sipariş taslağı (ERP 14) | Siparişin tek kaydı Ticari Çekirdek'te; ERP'nin giriş ekranı |
| Başlat · Yeni satış faturası | Doğrudan fatura | Siparişte "Faturala"; cari kartında "Satış faturası kes"; kısa kod `sf` (v5 §7) | En sık işlem; sade profilde ilk hedeflerden |
| Başlat · Yeni satış irsaliyesi · Satış iadesi | Sevk ve iade | Siparişte "Sevk et"; faturada "İade al" | v5 §5 |
| **Kayıtlar** · Teklifler · Siparişler · İrsaliyeler · Satış faturaları · Satış sözleşmeleri | Belgeyi bulmak | Belgeler listesinin görünümleri | Satışçı kendi alanından arar |
| **Bekleyenler** · Vadesi geçen tahsilatlar | Tahsilata başlamak | Cari ve Finans'ta aynı kuyruk (İ2) | v5 §4: tek kuyruk, üç giriş. Sade profilde bu satır Cari'dedir; Cari'ye giremeyen satış personelinde Satış'ta kalır (M) |
| Bekleyenler · Onay bekleyen teklifler · Sevk bekleyen siparişler · Faturalanacak irsaliyeler · **Karar bekleyen retler** (kısmi teslim: yeniden sevk, iade, kalanı kapat) | Belge akışında takılanı görmek | İşlerim (bana atanmış olanlar) | Satışın operasyonel kuyrukları |
| Bekleyenler · **Dönem faturası gelenler** | Bakım ya da hizmet sözleşmesinin bu dönemki faturası | Satış sözleşmesi › "Dönem faturası hazırla" | K `erp.md`; yalnız sözleşme varsa. Aynı sözleşme ve dönem için ikinci taslak açılmaz |
| Bekleyenler · **Tekrarlayan taslaklar** | Kira, aidat gibi yinelenen fatura | Faturada "Tekrarla" | M; yalnız tarihli tekrar kurulduysa. Taslaktır, kendiliğinden kesinleşmez ve gönderilmez. Satın Alma'da gider faturası için aynı satır |
| Bekleyenler · Eşleşmeyen grup içi belgeler | Grup içi satışta karşı kaydın tutmadığını görmek | Satın Alma'da aynı kuyruk | ERP 13; yalnız çok şirketli kurumda (T1) · Ö |
| **İzleme ve analiz** · Satış analizi · Satış kârlılığı · İade ve iptal analizi · Uyuyan müşteriler · Satış noktası performansı | Satış nasıl gidiyor? Hangi noktadan geliyor? | Raporlar ve Analiz | v5 §5; Satış Noktası Performansı ERP 14. Kârlılık maliyet yetkisine bağlı (v5 §9) |

### 4.3 `AL` Satın Alma

| Yuva · satır | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Başlat** · Yeni talep · Yeni satın alma siparişi · Mal kabul · Yeni alış faturası · Gider faturası | Alım sürecini başlatmak | Kritik stok kuyruğundan "Sipariş ver"; gelen e-belgeden "Alış faturasına dönüştür" (`ED`); Otomasyon'un oluşturduğu talep | v5 §5. Gider faturasının sahibi Satın Alma |
| **Kayıtlar** · Talepler · Tedarikçi teklifleri · Siparişler · Mal kabuller · **Alış iadeleri** (PR) · Alış faturaları · Gider faturaları | Alım belgesini bulmak | Belgeler | v5 §5 |
| **Bekleyenler** · **Tedarik masası** | Hangi ürünü, ne kadar, neden almalıyım? | MRP üretim iş emrinden "Üretim ihtiyacı"; kritik stok (Stok ve Depo) | Yeniden sipariş, üretim ihtiyacı ve otomasyon önerileri tek kuyrukta, mükerrersiz (`erp.md`, `mrp.md`). Tur 4'te eklendi |
| Bekleyenler · Onay bekleyen talepler · Teslimi geciken siparişler · Faturası gelmemiş mal kabuller · **Fatura farkları** (PR) · Ödenecekler | Sipariş, teslim ve faturanın tutup tutmadığını görmek (ERP 07) | Finans › Ödenecekler (aynı kuyruk); İşlerim | v5 §5 |
| Bekleyenler · Eşleşmeyen grup içi belgeler | Grup içi alımda alıcı ve satıcı siparişi farklı | Satış'ta aynı kuyruk | ERP 13; T1 · Ö |
| **İzleme ve analiz** · Harcama analizi · Sipariş–irsaliye–fatura fark denetimi | Neye ne harcıyoruz, fark nerede | Raporlar ve Analiz | v5 §5, §9 |

### 4.4 `CR` Cari

| Yuva · satır | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Başlat** · Yeni cari | Ticari ilişki başlatmak | CRM'de kazanılan fırsattan; Kişi ve Kuruluş kartından "Ticari hesap aç" (K4); `yc` | Her kişi cari değildir; cari ticari ilişkiyle açılır |
| Başlat · Cari kartı aç · Mutabakat gönder | Cariyi açmak; bakiye mutabakatı | Komut `ck`; belgedeki cari alanından | v5 §5, §7 |
| **Kayıtlar** · Cariler (görünümler: müşteriler, tedarikçiler, borçlular, riskli, arşiv) · **Mutabakatlar** (PR) · Cari hareketler · Cari ekstre · Açık kalemler | Cariyi ve hareketini bulmak | Komut; kayıt bağlantıları | Görünümler satır değildir (G4). "İlgili kişiler" satırı kaldırıldı: kişiler Kişi ve Kuruluş kartındadır, cari kartında sekme olarak görünür (K4) · Ö |
| **Bekleyenler** · Vadesi geçen alacaklar · **Ödeme sözü adayları** (AI Mail, AI Contacts, Destek Masası ve B2B önerir; yetkili kişi cariye bağlar) | Tahsilat | Satış ve Finans'ta aynı kuyruk; İşlerim'de yalnız bana atananlar · toplu eylem **Ödeme hatırlat** | İ, İ2 |
| Bekleyenler · Limit aşanlar · Risk istisnası talepleri | Vadeli satış yapabilir miyim? (ERP 03) | İşlerim › Onayımda | Risk istisnası belge, tavan ve süre taşır (ERP 03) |
| Bekleyenler · Kur farkları | Dövizli carilerde kur farkı faturası | Finans › Bekleyenler (ikinci giriş); cari kartın kur farkları; İşlerim | **Ana giriş Cari** (ERP 15; İ2). Yalnız dövizli işlem varsa (T1) |
| Bekleyenler · Yanıt bekleyen mutabakatlar | Mutabakatı kapatmak | — | v5 §5 |
| **İzleme ve analiz** · Alacak yaşlandırma · Borç yaşlandırma · Dövizli bakiye ve kur farkı | Risk ve döviz pozisyonu | Raporlar ve Analiz | v5 §5 |

### 4.5 `ÜR` Ürünler

| Yuva · satır | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Başlat** · Yeni ürün · Ürün kartı aç · Etiket ve barkod bas · Toplu fiyat güncelle | Ürün tanımlamak ve fiyatlamak | Komut; sade profilde "Ürünlerimi içeri aktar" hedefi (Veri Entegrasyon Stüdyosu) | v5 §5 |
| **Kayıtlar** · Ürünler ve hizmetler · Fiyat listeleri · İskonto ve kampanya koşulları · Sınıflandırma | Ürünü ve fiyatını bulmak | Ürün rehberi `F2` (ERP 02) | v5 §5; fiyat listesinin sahibi Ticari Çekirdek |
| Kayıtlar · Satış ve yayın noktaları | Ürünü hangi mağaza, site, portalda satacağım | Ürün kartında **Yayına Hazırlık**; Orbit Yayın Matrisi | ERP 14; ortak ekran (K6). Yalnız birden fazla nokta varsa (T1) · Ö |
| Kayıtlar · Seri numaraları ve kurulu cihazlar | Servise gelen ürünün geçmişi | Satış faturasından; Servis Yönetimi | ERP 05 (kurulu cihaz); yalnız seri izlemede (T1) · Ö |
| **Bekleyenler** · Fiyatı eksik ürünler · Onay bekleyen fiyat değişiklikleri · Yayına hazır olmayan ürünler | Satışa çıkamayan ürünü görmek | Orbit | Son satır ERP 14'ten · Ö |
| **İzleme ve analiz** · Ürün performansı ve ABC · Fiyat ve marj listesi | Hangi ürün kazandırıyor | Raporlar ve Analiz | v5 §5; marj maliyet yetkisine bağlı |

### 4.6 `DP` Stok ve Depo

| Yuva · satır | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Başlat** · Depolar arası transfer · Sayım başlat · Stok düzeltme · Barkod listesinden sayım | Stok hareketi | Ürün kartında "Stok"; komut | v5 §5 |
| **Kayıtlar** · Stok durumu · Stok hareketleri · Transferler · Sayımlar · Sevkiyatlar | Neyin nerede olduğunu görmek | Ürün kartının stok sekmesi | Stok durumu kullanılabilir ve ayrılmış miktarı ayrı gösterir (ERP 05); depo içi lokasyon da burada yazar (PR) |
| Kayıtlar · Lotlar ve son kullanma | Hangi lot ne zaman bitiyor | Ürün kartı; sevkte lot seçimi (FEFO) | ERP 05; yalnız lot izlemede (T1) |
| **Bekleyenler** · Hazırlanacak sevkiyatlar · Yoldaki transferler · Onay bekleyen sayım farkları · **Beklenen iadeler** · Kritik stok · Negatif stok ve tutarsızlık · Son kullanma tarihi yaklaşanlar | Depo iş yükü | İşlerim; Lojistik (koliler) | v5 §5; son satır ERP 05 lot · Ö |
| **İzleme ve analiz** · Stok değerleme · Hareketsiz ve yavaş dönen stok · Sayım farkları | Stoktaki para ve israf | Raporlar ve Analiz | v5 §5 |

### 4.7 `FN` Finans

| Yuva · satır | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Başlat** · Tahsilat · Ödeme · Havale, EFT, virman · Çek ya da senet girişi · **Gün sonu** (PR) · Günlük kur girişi | Para hareketi | Cari kartında "Tahsilat al"; faturada "Tahsil et"; kuyruk satırı eylemi (v5 §7) | Para işlemlerinin tek alanı |
| **Kayıtlar** · **Tahsilat ve ödemeler** (PR) · Kasalar · Banka hesapları · Çek ve senet portföyü · Kart ve POS tahsilatları · Krediler ve vadeli hesaplar · Kurlar | Para nerede | Sade başlangıçtaki para özeti | v5 §5. Çek ve senet işlemleri kaydın durum geçişidir, satır değildir. Portföyde toplu çıkış (tahsile ver, ciro et): her evrakın uygunluğu ayrı bakılır, belirsiz olan yeniden işlenmez |
| Kayıtlar · Finansal projeler | Proje bazında gelir, maliyet, bütçe | WORK projesinden | ERP 11 (proje boyutu); yalnız kullanılıyorsa (T1). **Ana giriş Finans**, Muhasebe'den ikinci giriş, WORK projesinden bağlamsal geçiş; finansal proje tek yerde oluşturulur (ChatGPT) |
| **Bekleyenler** · Vadesi geçen tahsilatlar · Eşleşmemiş banka hareketleri · Muhasebeleşmemiş kart işlemleri · Vadesi yaklaşan çekler · Ödenecekler · **Finansal kesinleşme bekleyenler** (kasa farkı, pazaryeri hakedişi, taşıyıcı farkı, geri ödeme; kaynağa göre süzülür) | Mutabakat ve ödeme | Cari, Satın Alma (aynı kuyruklar) | ERP 08: "Para geldi mi?" eşleşmemiş banka hareketinde cevaplanır |
| Eşleşmemiş banka hareketleri › **Ekstre al** | Bankadan dosyayla gelen hareketi yüklemek | Banka hesabı kartı | PR. Kuyruğun görünür düğmesidir, menü satırı değildir; banka bağlantısı Bağlantılarım'da kurulur |
| Ödenecekler › **Talimat paketine al** · görünüm **Çalışanlar** | Bankaya toplu ödeme talimatı; onaylı avans ve masrafı ödemek | Komut "Ödeme talimat paketleri" | PR; talep HR'da onaylanır, ödeme buradadır (K `hr.md`). Talimat paketleri menü satırı değildir |
| Bekleyenler · Kur farkları | Finans ekibinin kur farkına doğrudan erişimi | Cari › Bekleyenler (ana giriş) | İ2: ikinci giriş, aynı kayıtlar |
| **İzleme ve analiz** · Kasa defteri · Banka hareketleri · Nakit akış tahmini | Cuma günü kasada ne olur (ERP 12) | AI Asistan | v5 §5 |

### 4.8 `MH` Muhasebe

| Yuva · satır | İhtiyaç | Diğer yollar | Neden burada |
|---|---|---|---|
| **Başlat** · Muhasebe fişi · Dönem kapat (**yeniden aç** gerekçe ve yetkiyle; düzeltme açık döneme fark kaydıdır) · Dönem sonu döviz değerlemesi | Muhasebe işlemi | Komut | Değerleme ayrı Muhasebe işlemidir, kur farkı kuyruğu değildir (İ2) |
| **Kayıtlar** · Hesap planı · Fişler · **Hesap belirleme kuralları** (PR) · **Demirbaşlar** (M; ortak varlık kartının muhasebe yüzü, [17 §3](17-ortak-yetenekler.md#y3)) · Vergi ve beyan dönemleri · e-Defter dönemleri | Muhasebe kaydı | `ED` (e-Defter) | v5 §5; e-Defter ülke paketine bağlı. Demirbaşlar yalnız kullanılıyorsa çıkar: amortisman sonraya bırakıldı. Kart ERP olmadan da ortak kayıtlardadır |
| **Bekleyenler** · Muhasebeleşmeyi bekleyen belgeler · Hatalı kayıtlar · **Sınıflama denetimi** · **Alt defter mutabakatı** (PR) · Kapanmamış dönemler | Kapanışa hazırlık | İşlerim | v5 §5 |
| **Kayıtlar** · Finansal projeler (ikinci giriş) | Proje hareketlerinin kayıt ve rapor tarafı | Finans (ana giriş) | Aynı kayıt; ayrı oluşturma yok (İ2'nin kayıt karşılığı) |
| **İzleme ve analiz** · Mizan · Muavin, kebir, yevmiye · **Mali tablolar** (bilanço, gelir tablosu; PR) · KDV icmali · Denetim izi | Defter ve beyan | Raporlar ve Analiz | Kebir ve mizan rapordur (v5 §5) |

### 4.9 `ED` e-Dönüşüm · `BL` Belgeler · `RP` Raporlar ve Analiz

| Öğe | İçerik | Neden burada |
|---|---|---|
| `ED` | Kutular (gelen, giden) · Bekleyenler (yanıt bekleyenler, hatalı gönderimler) · İzleme (entegratör durumu, e-Defter dönemleri) | v5 §4 aynen. Entegratör kurulumu Bağlantılarım'da (A6) |
| `BL` | Bütün ticari belgeler; türler görünüm; Taslaklar görünümü | Türünü bilmeden arama |
| `RP` | Tümü · Rolüm için · Sabitlediklerim · Görünümler ve teslim · **Grup raporu** (yalnız çok şirketli kurumda; ERP 01, T1) | Ortak **Raporlar ve Analiz** ekranını ERP'ye süzülü açar; ERP lisansına bağlı değildir (15 §2, M). v5 §4. Grup raporu salt okunurdur; işlem için ilgili şirkete geçilir (ERP 13) |

### 4.10 `TÜM` Tümü

| Bölüm | Satırlar | İhtiyaç | Neden burada |
|---|---|---|---|
| Keşfet | Bütün işlemler, kayıtlar, araçlar | Seyrek kullanılanı bulmak | v5 §4 |
| Çalışma düzenim | Profil (sade, standart, yoğun) · Ray düzeni · Kayıtlı pencere düzenleri | Menüyü kendime göre ayarlamak | Kişisel ama ERP'ye özgü (A2) · Ö |
| **ERP Ayarları** | Bölümler: Satış · Satın Alma · Cari (kur politikası dahil) · Ürünler · Stok ve Depo · Finans · Muhasebe (**masraf merkezleri** dahil, M; kırılımı raporlardadır) · **Kurallar ve hatırlatmalar** (01 A8) · Belge numaraları (Yapılandırma’ya kısayol) · e-Dönüşüm (yalnız belge tercihleri; entegratör Bağlantılarım’da) | Uygulama tanımları | A7: Tezgâh'ta ayarların yeri. Panel sonlarındaki ayar satırları buraya kısayoldur |
| Ortak araçlar | İçe aktar (Veri Entegrasyon Stüdyosu) · Çıktı şablonları (Çıktı Merkezi) · Otomasyonlar (Rebirth Otomasyon) | Toplu veri, çıktı, akış | Ortak yeteneklerin ERP içinden başlatılması; ekranı kendi sahibinde açılır (karar 6) |
| Yönetim bağlantıları | Kullanıcılar ve yetkiler · Ajan yetkileri · Bağlantılar | Kim neyi yapabilir; ajanın sınırı (ERP 12) | Bağlantıdır; ekranlar Yönetim Merkezi ve Bağlantılarım'da (A3, A6). Yalnız yetkiliye görünür (Y) |

**Tümü'den çıkanlar:** "Uygulamalar" bölümü (Hub'a; U2), ERP içinde yönetim ekranları (Yönetim Merkezi'ne).

## 5. Sağ panel

| Panel | Ne zaman | İçerik | Neden burada |
|---|---|---|---|
| **Kayıt yan paneli** (Ö) | Listede bir satır seçilince ya da kayıtta "Bağlam" açılınca | Özet, son hareketler, ilgili kayıtlar, İlgili uygulamalar (bölüm 10), dosyalar ("AI Files'ta aç", karar 3) | Pencere açmadan bakmak; sade profilde tek pencere ağırlıklı çalışmayı destekler |
| **AI Asistan paneli** | Erişim 3 ya da kayıttan "Sor" | Açık kaydın bağlamıyla soru ve işlem (bölüm 12) | DS 06; karar 1 |

İki panel aynı sağ alanı paylaşır, sekmeyle geçilir; ikisinin de durumu korunur. Teklifi incelerken AI Asistan'a soru sorulduğunda teklifin ayrıntısı kaybolmaz. AI Asistan gerekirse geniş çalışma alanına açılır (kurallar P8).

## 6. Açılır menüler

| Yer | Açılır | İçerik |
|---|---|---|
| Üst çubuk | Çalışma bağlamı | Şirket · şube · dönem; çok şirketli kurumda görüntüleme kapsamı ayrı satırda |
| Üst çubuk | Hub, bildirim, hesap | Ortak (kurallar E) |
| Ray | Alan paneli | Bölüm 4 (açılır panel, menü değil) |
| Pencere başlığı | Pencere menüsü | Yan yana diz · Ayrı ekrana taşı (yoğun) · Pencereyi düzene kaydet · Kapat. Tek pencere ağırlıklı sade profilde yalnız "Yan yana aç" ve "Kapat" (Ö) |
| Liste araç çubuğu | Görünüm | Hazır ve kayıtlı görünümler · Görünümü kaydet · Favoriye sabitle (G4) |
| Liste araç çubuğu | Toplu eylem (seçim varsa) | Türe göre: Faturala · Onaya gönder · **Çıktı al** (12 §6.1) · Dışa aktar. Toplu karar ekranına götürenler ayrıca işaretli |
| Liste araç çubuğu | **İçe aktar** (içe aktarılabilen listelerde: ürünler, cariler, açılış bakiyesi…) | Veri Entegrasyon Stüdyosu'nu hedefi seçili açar; bitince bu listeye döner (12 §5) |
| Kayıt eylem çubuğu | Daha fazla | Bölüm 8'deki ikincil eylemler |
| Kayıt eylem çubuğu | Yeni (bağlamlı) | Kayıttan doğan belgeler: cari kartta "Satış faturası", "Tahsilat", "Teklif" (cari dolu gelir; v5 §7) |

## 7. Sağ tık menüleri

| Nerede | Satırlar | Neden |
|---|---|---|
| Listede satır | Aç · Yeni pencerede aç (standart, yoğun) · Yan panelde önizle · Numarayı kopyala · Favoriye ekle · Satırın eylemleri (türe göre; onay, ret ve silme yok, kesinleştirme ve gönderme son kontrolü açar: P12) · Göreve dönüştür (WORK, edinildiyse) · AI Asistan'a sor | Liste yoğun kullanıcının ana yüzeyi; klavye ve fareyle aynı eylemler (Ö) |
| Belgede kalem satırı | Ürün kartını aç · Stok durumunu gör · Satırı kopyala · Satırı sil | ERP 02: teklif satırındayken ürün ve stoğa bakmak |
| Panel satırı | Panele sabitle / kaldır · Favori · Kişisel kısa kod ver | v5 §4, §8 |
| Ray düğmesi | Raydan gizle · Sırayı değiştir | v5 §4; gizlenen alan aramada kalır |
| İş rafında pencere | Öne getir · Kapat · Düzene ekle | Ö |

Sağ tık yalnız kısayoldur; burada olan her eylem eylem çubuğunda ya da "Daha fazla"da da vardır (Ö). Dokunmatik ekranda uzun basış aynı menüyü açar.

## 8. Kayıt üzerindeki eylemler

Eylem çubuğunun sırası her kayıtta aynıdır (Ö): **birincil eylem** · **dönüşümler** · **gönder ve çıktı** · **Daha fazla** · sağda **İlgili** (ilgili kayıtlar ve uygulamalar).

| Kayıt | Birincil | Dönüşümler | Gönder ve çıktı | Daha fazla |
|---|---|---|---|---|
| Teklif | Kaydet · Onaya gönder | Siparişe çevir · Yeni sürüm | Gönder (İletişim Merkezi) · **Çıktı al** | Kopyala · İptal · Geçmiş |
| Satış siparişi | Kesinleştir | Sevk et · Faturala | Sipariş teyidi gönder | Rezervasyonları gör · Kısmi kapat · İptal |
| Satış faturası | Kesinleştir | İade al · **İptal ya da düzeltme** (ülke paketinin izin verdiği yolla) · Kur farkı faturası (dövizliyse) · **Fiyat farkı faturası** · **Vade farkı faturası** (M; ayrı işlemlerdir, hesap ülke paketinden) | e-Belge gönder · **Çıktı al** | Tahsil et · **Ödeme bağlantısı gönder** ([17 §2](17-ortak-yetenekler.md#y2)) · **Tekrarla** (bir kez ya da tarihli taslak, M) · e-Belge geçmişi (sekme) |
| Alış siparişi | Kesinleştir | Mal kabul · Alış faturası | Tedarikçiye gönder (onaydan ayrı adım; gönderilmeyen sipariş beklenen stokta "sipariş gönderilmedi" notu taşır, M 26 Aralık) | Fark denetimi (ERP 07) |
| Satın alma talebi | Onaya gönder | **Teklif iste** · Siparişe çevir | Tedarikçiye gönder | Kaynağını gör |
| Tedarikçi teklifi | **Karşılaştır** (aynı talebin teklifleri yan yana) | Siparişe çevir | — | Reddet (nedenli) |
| Mal kabul · Alış faturası | Kesinleştir | **İade et** | Çıktı al | Kabulü düzelt (yanlış girişin düzeltmesidir, iade değildir) |
| Satış sözleşmesi | Kaydet | **Dönem faturası hazırla** | Gönder | Dönemler |
| Cari kart | Düzenle | Satış faturası · Tahsilat · Teklif | Ekstre gönder · Mutabakat gönder · **Ödeme hatırlat** | **Ödeme sözleri** (sekme) · Risk istisnası iste · Kod değiştir · Birleştir |
| Ürün kartı (ERP başlangıç görünümü, K1) | Düzenle | Fiyat değiştir · Yayına Hazırlık | Etiket bas | Varyant ekle · Arşivle |
| Tahsilat | Kaydet | Faturayla eşleştir | Makbuz | İptal |

**İlgili** bölümünün içeriği bölüm 10'dadır. Kaydın şirketi çalışma şirketinden farklıysa birincil eylem önce şirket farkını gösterir ve ayrıca teyit ister (ERP 13).

## 9. Klavye kısayolları

| Kısayol | İşlev | Kaynak |
|---|---|---|
| `Ctrl K` | Arama ve komut | Ortak (E1) |
| `G` sonra `H` | Rebirth Home; listede ve menüde `Ctrl K` · `ho` | E4 |
| `G` sonra `A` | ERP başlangıcı (`ANA`) | Ö |
| `G` sonra `W` | İşlerim (ERP süzgeci); `İ` gibi dile özgü harf ortak varsayılan olamaz (E5). Harf seçimi kullanıcı testiyle kesinleşir | Ö |
| `F2` | Ürün rehberi; seçim imleci aynı satırın miktarına döndürür | ERP 02 |
| `Ctrl S` | Kaydet (taslak) | Ö |
| `Ctrl Enter` | Birincil eylem (kesinleştir, gönder); teyit, gerekçe ya da bağımsız onay adımını atlamaz, açar (E5) | Ö |
| `Esc` | Açılır ya da paneli kapatır; veri kaybettirmez | E1 |
| `Alt` + `1`…`9` | İş rafındaki n'inci pencere | Ö |
| `Alt M` · `Alt P` | AI Asistan · Çıktı al | Ortak (06 §12, 12 §14) |
| `Alt N` | Odaktaki alanda "Yeni …" | Prototip; `Ctrl Alt N` yerine (E5). Sınanacak |

Kısa kodlar komut aramasındadır, kısayol değildir: `yc` Yeni cari · `ck` Cari kartı aç · `cil` Cariler · `sf` Yeni satış faturası · `is` İşlerim · `tum` Keşfet · `ra` Raporlar ve Analiz (v5 §8). Kısayollar metin girişi sırasında çalışmaz (harfli olanlar), kullanıcı değiştirebilir; `?` kısayol listesini açar (Ö).

## 10. İlgili uygulamalar (bağlamsal geçişler)

Kaydın **İlgili** bölümünde; yalnız kurumun edindiği ve kullanıcının erişebildiği uygulamalar (K3, U2).

| Nereden | Bağlantı | Gider | İhtiyaç |
|---|---|---|---|
| Cari kart | Fırsatlar · Görüşmeler | CRM | Süren satış ilişkisi |
| Cari kart | Talepler | Destek Masası | Açık destek talepleri |
| Cari kart | Kişiler | Kişi ve Kuruluş kartı (K4) | Muhatabı değiştirmek; eski teklif aynı caride kalır (ERP 14) |
| Ürün kartı | Web sitesindeki sayfa | CMS | Sitede nasıl göründüğü |
| Ürün kartı | Yayın Matrisi | Orbit | Hangi noktada yayında |
| Ürün kartı | Reçete | MRP | Üretim bilgisi (sahibi MRP; K2) |
| Satış siparişi | Üretim durumu | MRP | Siparişin üretim aşaması. Üretim planına bağlanmamış **miktar** varsa "20 adet planlanmadı" gibi yazar (siparişin tamamı üretilecek sayılmaz: stoktan ya da alımdan karşılanan düşülür) ve MRP'yi bu siparişle açar; iş emrini planlamacı açar, ERP'de "üretime gönder" düğmesi yoktur |
| Sevkiyat | Koliler | Lojistik | Koli nerede |
| Teklif | Fırsat | CRM | Teklifin bağlı olduğu fırsat |
| Herhangi bir kayıt | Görev · Proje | WORK | Kayıttan ekip işi |

## 11. Mobil gezinme (Cep)

ERP'nin telefonda tam Tezgâh'ı yoktur; Design Lab ERP için Cep yüzü tanımlamıyor (B). Telefon yüzü yalnız işletme sahibi ve yönetici için değildir: küçük işletmenin tek çalışanı aynı anda satışçı, tahsilatçı ve depo sorumlusudur (ChatGPT). Yoğun muhasebe ve karmaşık toplu işlemler masaüstünde kalır.

`Başlangıç | İşlerim | + | Cariler | Ara` (ChatGPT ile mutabık)

| Öğe | İhtiyaç | Neden alt çubukta |
|---|---|---|
| Başlangıç | Para özeti, iş hedefleri, satış durumu | Telefonda en sık soru "ne durumdayız" |
| İşlerim | Onay ve istisna kararları (iskonto, risk istisnası) | Karar beklemeye en uygun cihaz telefon |
| `+` | Teklif hazırla ve paylaş · Sipariş al · Hızlı satış faturası · Tahsilat kaydet · Gider belgesi fotoğrafla | Sahada yapılan işler (P2a) |
| Cariler | Müşteri bulmak, bakiyesine bakmak | Görüşme öncesi |
| Ara | Müşteri ve ürün bulmak; fiyat ve stok sorgulamak; arama alanında **kamerayla barkod okut** (Ö) | Cep kipinde arama alt çubuktadır |

**Sonraya bırakılanlar:** ek maliyet dağıtımı (hesap yöntemi belirlenmeden düğmesi konmaz) · şirket bütçesi · konsolidasyon ve toplama emri.

Alan panelleri telefonda Ara'nın altında "Bütün işlemler" listesiyle açılır (Ö).

## 12. AI Asistan üzerinden erişilen işlemler

**Kural:** ERP hesaplar, AI Asistan açıklar (ERP 12). Asistan kullanıcının talimatını aşamaz; ajan kendi önerisini onaylayamaz; insan onayı gereken kararı başka ajan veremez.

| Profil | AI Asistan'ın rolü | Örnek |
|---|---|---|
| Sade | Rehber, kurulum danışmanı, ilk destek (T2) | "Fatura kesmek istiyorum" → zorunluluğu (e-belge) açıklar, kurulumu adım adım yaptırır, sonra faturayı açar · "Cari ne demek?" |
| Standart | İşlem desteği | "Ekin Bayi'nin vadesi geçen faturalarını göster" · "S-100'de sevk edilmiş ama faturalanmamış satırları bul, yalnız taslak hazırla" (ERP 12) · "Bu stok ne zamandır bekliyor?" |
| Yoğun | Görev devri ve otomasyon | Akşam faturalaması: yetkili yöneticinin verdiği yetkiyle koşulları kontrol eden ajan; farklar İşlerim'de, risk aşımı bağımsız onayda (ERP 12) |

**Tahmin içeren yanıtlar** "Tahmin" etiketiyle gelir (ERP 12: kasa, teslim tarihi). Her yanıt kaynak kayda bağlantı verir. Asistanın başlattığı işlem, aynı komut kaydından açılan ekrandır (E2); kullanıcı onu menüden açsaydı göreceği ekranın aynısıdır.

## 13. Dört kullanıcıyla sınama (R1)

| Kullanıcı | Senaryo | Yol | Sonuç |
|---|---|---|---|
| İlk kez kullanan işletme sahibi | İlk teklifini hazırlamak | Başlangıç › İş hedefi "İlk teklifimi hazırla" → müşteri yoksa aynı akışta eklenir → teklif | Eğitimsiz tamamlanır; e-belge ve depo sorulmaz (T2). **Risk:** ilk faturada e-belge kurulumu bir engel; AI Asistan rehberliği şart |
| Deneyimli operasyon çalışanı | Gün içinde 40 teklif | `Ctrl K` `sf`/komut · `F2` ürün rehberi · `Ctrl Enter` · `Alt 1…9` pencereler | Klavyeyle tamamlanır. **Eksik:** kısayolların çoğu öneri (Ö); kullanıcı testi gerekli |
| Kurumsal yönetici | Grup şirketlerinde risk ve yetki | `RP` › Grup raporu · Tümü › Yönetim bağlantıları › Kullanıcılar ve yetkiler, Ajan yetkileri · çalışma bağlamı çipi | Ulaşılır; yönetim ekranları Yönetim Merkezi'nde açılır (A3) |
| Yapay zekâya iş devreden | "Faturalanmamış sevkleri faturala" | AI Asistan → taslak → onay ya da yetkiliyse ajan görevi | Menü bilmeden başlar; sınırlar ERP 12'deki gibi |

## 14. Kapanan sorular (ChatGPT, 21 Aralık)

| # | Soru | Karar |
|---|---|---|
| 1 | Sade profilde menü adları | Her profilde aynı; tam metin ray, açıklama, eşanlamlı (T5) |
| 2 | Finansal projeler | Ana giriş Finans, ikinci giriş Muhasebe, WORK'ten bağlamsal; tek kayıt |
| 3 | Sağ panel | Kayıt paneli ve AI Asistan aynı alanı paylaşır; durum korunur (P8) |
| 4 | Telefon yüzü | Bölüm 11'deki yapı; tek çalışanlı işletmenin işleri dahil |
| 5 | Profil önerisi | Sistem önerir, kullanıcı karar verir (T3a) |

**Açık:** "Cari"nin İngilizce karşılığı (T5); `G` sonrası harflerin kesinleşmesi (E5).

## 15. En sık işlemler (R2)

Hepsi **varsayım**; kullanım verisiyle doğrulanacak. V1 kullanım kayıtları varsa ilk kaynak odur.

| # | İşlem | En erişilebilir yeri |
|---|---|---|
| 1 | Satış faturası kesmek | Satış › Başlat · `sf` · siparişte "Faturala" · telefonda `+` |
| 2 | Teklif hazırlamak | Satış › Başlat · cari kartı "Yeni" · telefonda `+` |
| 3 | Tahsilat kaydetmek | Finans › Başlat · cari kartında "Tahsilat al" · telefonda `+` |
| 4 | Cari bakiyesine ve ekstresine bakmak | `ck` · Cari › Kayıtlar · telefonda Cariler |
| 5 | Ürün, fiyat ve stok sorgulamak | `F2` ürün rehberi · `Ctrl K` · telefonda Ara |
| 6 | Sipariş girmek | Satış › Başlat · teklifte "Siparişe çevir" |
| 7 | Alış ya da gider faturası girmek | Satın Alma › Başlat · gelen e-belgeden dönüştürme · telefonda gider fotoğrafı |
| 8 | Vadesi geçenleri takip etmek | Cari, Satış ve Finans › Bekleyenler (tek kuyruk) |
| 9 | Onay vermek | İşlerim › Onayımda · telefonda İşlerim |
| 10 | Banka hareketini eşleştirmek | Finans › Bekleyenler › Eşleşmemiş banka hareketleri |
