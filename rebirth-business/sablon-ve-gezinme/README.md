# Şablon ve gezinme çalışması

21 Aralık 2026 · **Geçici çalışma klasörü. Katalog sayfası değildir.** Çalışma bitince kalıcı yerine taşınır ya da kaldırılır.

Ekranı olan her Rebirth ürününün gezinmesini yazılı hâle getiriyoruz: üst, alt, sol ve sağ paneller, açılır ve sağ tık menüleri, kayıt eylemleri, kısayollar, telefon ve AI Asistan. **Ölçüt:** Bir geliştirme ajanı, hangi menünün nerede olacağını tahmin etmek zorunda kalmasın.

## Şu an neredeyiz?

| Tur | Belge | Durum |
|---|---|---|
| — | [00 · Ekran ve şablon haritası](00-ekran-ve-sablon-haritasi.md) | Taslak 2.1 |
| — | [01 · Ortak gezinme kuralları](01-ortak-gezinme-kurallari.md) | **Sürüm 1.1, mutabık** (P5a Mustafa'nın onayını bekliyor) |
| — | [02 · İlk deneme](02-deneme-erp-crm-cms.md) | Tarihsel; okumak gerekmez |
| — | [03 · ERP](03-erp.md) | Taslak 2 |
| — | [04 · CRM](04-crm.md) | Taslak 2.1; kapanış ve erteleme kararları onaylı |
| — | [05 · CMS](05-cms.md) | Taslak 2 |
| 1 | [06 · Ortak ekranlar](06-ortak-ekranlar.md) | Taslak 2; ChatGPT değerlendirmesi işlendi. Açılış ekranı (§2.1) onay bekliyor |
| 2 | [07 · Yönetim ailesi](07-yonetim.md): Yönetim Merkezi · Store · Bağlantılarım · Lisans Merkezi (müşteri yetkilisi) | **Taslak 1; değerlendirme bekleniyor** |
| 3 | Orbit · POS · B2B · E-Ticaret · Lojistik · Pazarlama ve Sadakat | Sırada |
| 4 | MRP · Servis Yönetimi · Destek Masası · C2C | |
| 5 | HR · WORK · LMS · Meridian | |
| 6 | AI Mail · AI Contacts · AI Drive · AI Identity | Mevcut arayüzleri de incelenecek |
| 7 | Otomasyon · Entegrasyon Merkezi · Veri Entegrasyon Stüdyosu · Çıktı Merkezi · İletişim Merkezi · Satış ve Yayın Noktaları · Sistem Sağlığı · Node Admin · Merkez Paneli · Login · Rebirth Status | |
| 8 | Çapraz denetim ve prototip brief'i | Her şey yazıldıktan sonra |

Sıra Mustafa tarafından onaylandı (21 Aralık).

## Değerlendiren: şimdi ne okunacak?

**ChatGPT**

1. [07 · Yönetim ailesi](07-yonetim.md): bölüm 0 (altı soru, altı sahip), bölüm 1 (çelişkiler), **bölüm 12** (altı soru).
2. [06 · Ortak ekranlar](06-ortak-ekranlar.md): yalnız **§2.1** (açılış ekranı; Claude iki kural ekledi) ve **§15** (işlenen sonuçlar).
3. [01 · Kurallar](01-ortak-gezinme-kurallari.md): yalnız **(1.1)** işaretli yerler.

**Gemini (dış göz, ilk okuma)**

1. Bu sayfa → [01 · Kurallar](01-ortak-gezinme-kurallari.md) → [06 · Ortak ekranlar](06-ortak-ekranlar.md) → [07 · Yönetim ailesi](07-yonetim.md). Ürün örneği için [04 · CRM](04-crm.md).
2. Aranan: birbirini tutmayan yerler, ilk kez kullananın takılacağı adımlar, gereksiz karmaşıklık. Rebirth ürün işletmez, ürün sağlar; değerlendirme buna göre yapılır.

Yanıtta belge ve bölüm numarası ver ("06 §9.1"). Metnin tamamını yeniden yazma; yalnız itirazını, gerekçesini ve önerini yaz. Klasöre kimin yazacağını Mustafa belirler.

## Claude: tur başında ne okunacak?

1. Bu sayfa ve 01.
2. Yalnız o turun ürünlerinin Companies sayfaları.
3. 06, ortak ekranlarla kesişen yerlerde.

Son okunan kaynak sürümleri: Companies `c954ae0`, Design Lab `dbb7025`. Kaynak o günden beri değişmediyse yeniden okunmaz; değiştiyse yalnız farkı okunur.

## Çalışma kuralları

- **Tek kaynak bu klasördür.** Atlas, Engineering, Design Lab ve Companies'in katalog sayfalarına bu çalışmadan bir şey yazılmaz.
- Claude yazar ve buraya işler → ChatGPT buradan okur (Gemini, depo açıkken dış göz olarak) → Mustafa yanıtı getirir. Yeni ürün davranışı Mustafa'nın onayını ister.
- Depo özeldir, zaman zaman geçici olarak herkese açılabilir. Bu yüzden gerçek müşteri adı, ticari oran, gelir bilgisi ve pazar planı yazılmaz.
- Prototip en sondadır; bütün belgeler bitince Claude Fable'a tek brief verilir.
- Her satır üç soruyu yanıtlar: ihtiyaç, diğer yollar, neden burada. **K** kaynakta yazılı, **Ö** öneri, **B** belirsiz.
- Ürün belgesinin kalıbı 03, 04 ve 05'tedir. POS kasası, üretim istasyonu, servis teknisyeni ve AI Mail kalıba zorlanmaz.

## Bekleyen kararlar

1. **İlk açılış ekranı** (Mustafa; 06 §2.1). ChatGPT de destekliyor: tek uygulaması olan o uygulamada, birden çok uygulaması olan Home'da başlar; sayım kişiye göredir.
1. **Store'da fiyatı kim görür?** (Mustafa; 07 §4.1). Öneri: yalnız satın alma yetkilisi.
1. **Müşteri yetkilisi düğümler arasında hak taşıyabilir mi?** (Mustafa; 07 §6). Kaynak yalnız "izler" diyor.
1. "Cari"nin İngilizce karşılığı.
1. `G` sonrası kısayol harfleri (kullanıcı testi) ve Tezgâh'taki sınırı (06 S3).

## Katalog sayfalarına sonra işlenecekler

- `crm.md`: "ERP’de teklif hazırla" → "Teklif hazırla". `#sonuc`: üç kapanış sonucu, iki başarı oranı, ertelenen fırsat.
- Bekleyenler tanımı (06 S1): `sozluk.md`, `tezgah.md`, `islerim.md`, `deneyim.md`, README, `readme_for_agents.md`, `kisa-tanitim.md`.
- `bildirim.md`: "İşlemler" sekmesi → "Onaylar".
- Tur 2'nin notları: 07 §13.
- `ai-contacts.md`: kişisel söz İşlerim'de yalnız WORK görevine bağlıysa görünür.
