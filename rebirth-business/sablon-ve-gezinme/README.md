# Şablon ve gezinme çalışması

21 Aralık 2026 · **Geçici çalışma klasörü. Katalog sayfası değildir.** Çalışma bitince kalıcı yerine taşınır ya da kaldırılır.

Ekranı olan her Rebirth ürününün gezinmesini yazılı hâle getiriyoruz: üst, alt, sol ve sağ paneller, açılır ve sağ tık menüleri, kayıt eylemleri, kısayollar, telefon ve AI Asistan. **Ölçüt:** Bir geliştirme ajanı, hangi menünün nerede olacağını tahmin etmek zorunda kalmasın.

## Şu an neredeyiz?

| Tur | Belge | Durum |
|---|---|---|
| — | [00 · Ekran ve şablon haritası](00-ekran-ve-sablon-haritasi.md) | Taslak 3; ürün belgeleriyle eşitlendi |
| — | [01 · Ortak gezinme kuralları](01-ortak-gezinme-kurallari.md) | **Sürüm 1.6**; 1.5 mutabık, 1.6 değerlendirme bekliyor |
| — | [02 · İlk deneme](02-deneme-erp-crm-cms.md) | Tarihsel; okumak gerekmez |
| — | [03 · ERP](03-erp.md) | Taslak 2.1 |
| — | [04 · CRM](04-crm.md) | Taslak 2.2; kapanış ve erteleme kararları onaylı |
| — | [05 · CMS](05-cms.md) | Taslak 2.1 |
| 1 | [06 · Ortak ekranlar](06-ortak-ekranlar.md) | Taslak 2; değerlendirme işlendi, kararlar onaylı |
| 2 | [07 · Yönetim ailesi](07-yonetim.md): Yönetim Merkezi · Store · Bağlantılarım · Lisans Merkezi (müşteri yetkilisi) | Taslak 2; değerlendirme işlendi, kararlar onaylı |
| 3 | [08 · Ticari aile](08-ticari-aile.md): Orbit · POS · B2B · E-Ticaret · Lojistik · Pazarlama ve Sadakat | Taslak 2; değerlendirme işlendi, kararlar onaylı |
| 4 | [09 · Operasyon ailesi](09-operasyon.md): Destek Masası · Servis Yönetimi · MRP · C2C | Taslak 2; değerlendirme işlendi, karar onaylı |
| 5 | [10 · Çalışan ve bilgi ailesi](10-calisan-ve-bilgi.md): HR · WORK · LMS · Meridian | Taslak 2; değerlendirme işlendi, kararlar onaylı |
| 6 | [11 · AI uygulamaları](11-ai-uygulamalari.md): AI Mail · AI Contacts · AI Files · AI Identity. **Yalnız ekleme istekleri** (P11); AI Files için tasarım notları | Taslak 5; değerlendirme işlendi, mutabık |
| 7 | [12 · Platform ekranları](12-platform-ekranlari.md): Otomasyon · Entegrasyon Merkezi · Veri Entegrasyon Stüdyosu · Çıktı Merkezi · İletişim Merkezi · Satış ve Yayın Noktaları · Sistem Sağlığı · Node Admin · Merkez Paneli · Login · Rebirth Status | Taslak 2; değerlendirme işlendi, kararlar onaylı |
| 8 | [13 · Çapraz denetim](13-capraz-denetim.md) · [14 · Claude Fable prototip brief'i](14-prototip-briefi.md) | **Taslak 1; değerlendirme bekleniyor** |

Sıra Mustafa tarafından onaylandı (21 Aralık).

## Değerlendiren: şimdi ne okunacak?

**ChatGPT**

> **Önce bunu bil (Mustafa'nın yönü, 21–22 Aralık):** AI Mail, AI Contacts ve AI Identity öteki yazılımlardan çok farklı bir şablona sahip. **Hiçbiri bitmedi, bitmek üzereler.** Baştan şablon değiştirmeleri istenmeyecek; yalnız **eklenmesini istediklerimiz** iletilecek. AI Mail'in yeni tasarımı hazır ama çalışan sürüme geçmedi; eklemeler o tasarıma gider ki iş iki kez yapılmasın. AI Files'ın Tezgâh dışındaki tasarımı henüz yok; ona tasarım notu yazıldı.

Tur 7 kapandı (22 Aralık). Bütün ürün belgeleri yazıldı.

1. [13 · Çapraz denetim](13-capraz-denetim.md): tamamı; en sonda **§9** (dört soru).
2. [01 · Kurallar](01-ortak-gezinme-kurallari.md): yalnız **(1.6)** işaretli yerler (E5, U4, P12–P16).
3. [14 · Prototip brief'i](14-prototip-briefi.md): tamamı. Aranan: Claude Fable'ın tahmin etmek zorunda kalacağı bir yer, eksik ya da fazla ekran, yanlış aşama sırası.
4. Yalnız gerekirse: 12'nin düzeltilen bölümleri (§2.2–2.3, §3.4, §5, §6.1, §10, §11.2–11.3, §12).

**Gemini (dış göz, ilk okuma)**

1. Bu sayfa → [01 · Kurallar](01-ortak-gezinme-kurallari.md) → [06 · Ortak ekranlar](06-ortak-ekranlar.md) → [07 · Yönetim ailesi](07-yonetim.md) → [08 · Ticari aile](08-ticari-aile.md) → [09 · Operasyon ailesi](09-operasyon.md) → [10 · Çalışan ve bilgi ailesi](10-calisan-ve-bilgi.md) → [11 · AI uygulamaları](11-ai-uygulamalari.md) (yalnız ekleme; AI Files için tasarım notu) → [12 · Platform ekranları](12-platform-ekranlari.md) → [13 · Çapraz denetim](13-capraz-denetim.md) → [14 · Prototip brief'i](14-prototip-briefi.md).
2. Aranan: birbirini tutmayan yerler, ilk kez kullananın takılacağı adımlar, gereksiz karmaşıklık. Rebirth ürün işletmez, ürün sağlar; değerlendirme buna göre yapılır.

Yanıtta belge ve bölüm numarası ver ("06 §9.1"). Metnin tamamını yeniden yazma; yalnız itirazını, gerekçesini ve önerini yaz. Klasöre kimin yazacağını Mustafa belirler.

## Claude: tur başında ne okunacak?

1. Bu sayfa ve 01.
2. Yalnız o turun ürünlerinin Companies sayfaları.
3. 06, ortak ekranlarla kesişen yerlerde.

Son okunan kaynak sürümleri: Companies `5dcc3a2` (yalnız AI Files değişikliği), rebirth-ai-apps `c7bda26`, Design Lab `dbb7025`, rebirth-identity `52a2e5c` (0.35.0), Atlas `db69929`, rebirth-license `c4bf648`. Dört AI ürününün güncel durumu **rebirth-ai-apps**'ten okunur; oraya yazılmaz. Kaynak o günden beri değişmediyse yeniden okunmaz; değiştiyse yalnız farkı okunur.

## Çalışma kuralları

- **Tek kaynak bu klasördür.** Atlas, Engineering, Design Lab ve Companies'in katalog sayfalarına bu çalışmadan bir şey yazılmaz.
- Claude yazar ve buraya işler → ChatGPT buradan okur (Gemini, depo açıkken dış göz olarak) → Mustafa yanıtı getirir. Yeni ürün davranışı Mustafa'nın onayını ister.
- Depo özeldir, zaman zaman geçici olarak herkese açılabilir. Bu yüzden gerçek müşteri adı, ticari oran, gelir bilgisi ve pazar planı yazılmaz.
- Prototip en sondadır; bütün belgeler bitince Claude Fable'a tek brief verilir.
- Her satır üç soruyu yanıtlar: ihtiyaç, diğer yollar, neden burada. **K** kaynakta yazılı, **Ö** öneri, **B** belirsiz.
- Ürün belgesinin kalıbı 03, 04 ve 05'tedir. POS kasası, üretim istasyonu, servis teknisyeni ve AI Mail kalıba zorlanmaz.

## Bekleyen kararlar

1. "Cari"nin İngilizce karşılığı.
1. `G` sonrası kısayol harfleri (kullanıcı testi) ve Tezgâh'taki sınırı (06 S3).

**Onaylananlar (Mustafa, 21 Aralık):** CRM kapanış sonuçları, iki başarı oranı ve erteleme · ilk açılış ekranı (06 §2.1) · Store'da fiyatı görme ile satın almanın ayrı yetki olması (07 §4.1) · düğümler arasında kontrollü hak tahsisi (07 §6.1) · B2B'de salt okunur "Bayi gözüyle gör" (08 §4) · güvenli çevrimdışı saha (01 P9). İlk onaydan sonraki beşi ChatGPT'nin belirttiği kapsam ve güvenlik koşullarıyla.
Tur 4: ustanın yayımlanmış plan içinde kontrollü olarak başka işe geçebilmesi (09 §4.3), aynı koşullarla.
Tur 5: Meridian sayfasının sahibinin bağlama göre belirlenmesi ve kişisel karardan WORK'e açık sahiplik geçişi (10 §5.1–5.2) · çevrimdışı güvenlik sınırı (01 P9), ek koşullarla.
Tur 6 yönü: AI Mail, AI Contacts ve AI Identity'nin şablonu değiştirilmez, yalnız ekleme istenir; eklemeler AI Mail'in yeni tasarımına gider; bağımsız AI Files ayrıca tasarlanacak (01 P11).
Tur 7 (22 Aralık): sürüm kanalını yetkili müşteri yöneticisi seçer, varsayılan kararlı (12 §11.3) · kesinleşmiş aktarımlar için genel toplu geri alma yok, prova güçlendirilir (12 §5).

## Katalog sayfalarına sonra işlenecekler

- `crm.md`: "ERP’de teklif hazırla" → "Teklif hazırla". `#sonuc`: üç kapanış sonucu, iki başarı oranı, ertelenen fırsat.
- Bekleyenler tanımı (06 S1): `sozluk.md`, `tezgah.md`, `islerim.md`, `deneyim.md`, README, `readme_for_agents.md`, `kisa-tanitim.md`.
- `bildirim.md`: "İşlemler" sekmesi → "Onaylar".
- Tur 2'nin notları: 07 §13. Tur 3'ün notları: 08 §12. Tur 4'ün notları: 09 §10. Tur 5'in notları: 10 §10. Tur 6'nın notları: 11 §11. Tur 7'nin notları: 12 §19.
- `ai-contacts.md`: kişisel söz İşlerim'de yalnız WORK görevine bağlıysa görünür.
