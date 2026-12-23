# Ortak yetenekler · Taslak 1

23 Aralık 2026 · Mustafa'nın onayladığı ilke: bir yetenek bir kez yazılır (01 K8a). Müşteriye dönük anlatım: [ortak-yetenekler.md](../platform/ortak-yetenekler.md). Buradaki yeni davranışların tamamı **M**'dir.

**Ortak kural:** Hiçbiri Hub'da kutucuk değildir (K6). Tanım tek yerdedir, kullanım her ürünün kendi ekranındadır. Çalışan tanım ekranına gitmeden işini bitirir.

| # | Yetenek | Tanım yeri | Kullanıldığı yer | Sınır |
|---|---|---|---|---|
| 1 | Formlar | Yapılandırma › Formlar; ürün ayarından **Formu düzenle** aynı ekranı açar | CMS, B2B başvurusu, Servis kontrol listesi, WORK iş isteme, HR ve LMS anketi, Destek memnuniyet sorusu | Yanıt iş kaydı açmaz, ürün açar. Sınav LMS'te, baskı düzeni Çıktı Merkezi'nde |
| 2 | Ödeme alma | Hesap: Bağlantılarım. Kural: ürün ayarı | Faturada ve servis kapanışında **Ödeme bağlantısı gönder**; sitede ve portalda ödeme adımı | Kart cihazı POS'un kendi bağlantısıdır. Kapatma ve muhasebe ERP'de ya da harici ERP'de |
| 3 | Araç ve ekipman | **Ortak kayıtlar › Varlıklar** | HR zimmet, Lojistik sefer, Servis araç deposu, takvimde kaynak ayırma, ERP demirbaş | Müşterideki cihaz "kurulu cihaz"dır. Makine kapasitesi MRP'de |
| 4 | Adres ve harita | Kişi ve Kuruluş kartı › Adresler | Sipariş, sevkiyat, servis randevusu, CRM ziyareti | Durak sırasına ürün karar verir. Sürekli konum izleme yok |
| 5 | Müşteri alanı | Satış ve Yayın Noktaları › Müşteri alanı | E-Ticaret, Destek Masası, Servis, LMS; bayide B2B portalının içinde | Yalnız Bağlı profil. C2C üyeliği ayrı. Tek şirketin müşterisi |
| 6 | Yorumlar | — | Yorum taşıyan her kayıt; **İç not** varsayılan, **Yanıtla** ayrı düğme | İç not müşteriye çevrilemez. Bahsetme yetki vermez. Sohbet değildir |
| 7 | Ek alan ve etiket | Yapılandırma › Ek alanlar · Etiketler | Kayıt formu, liste süzgeci, arama, içe aktarma, rapor, çıktı | Hesap, stok, vergi ve muhasebeyi etkilemez |

## Ekranlar

- **Formlar:** solda liste (kullanıldığı yer yazar), ortada sorular, sağda önizleme. Düzenlenen form yeni sürüm olur; "3 yerde kullanılıyor" uyarısı yayımdan önce çıkar.
- **Varlık kartı:** Özet · Zimmet · Uygunluk (takvim) · Bakım ve muayene · Belgeler · Geçmiş. Birincil eylem duruma göre **Zimmet ver** ya da **Ayır**. Muhasebe bölümü yalnız ERP yetkisi olana çizilir.
- **Ödeme durumu:** Bekliyor · Onaylandı · Sonuç belirsiz · Başarısız · İade edildi. Bütün ürünlerde aynı sözcük ve renk.
- **Müşteri alanı:** Siparişlerim · Taleplerim · Servislerim · Eğitimlerim · Belgelerim · Bilgilerim. Boş bölüm çizilmez. Telefonda alt alta kart olur.
- **Zaman çizgisi:** kaydın altında yorum, durum değişikliği ve gönderim birlikte; süzgeç: Tümü · Yorumlar · Gönderimler.

## Aranan yer

| Kullanıcı ne arar? | Nereye gider? |
|---|---|
| "Araç 04 kimde?" | Arama → varlık kartı |
| "Bayi başvurusuna soru ekle" | B2B › Ayarlar › Formu düzenle |
| "Müşteri kartla ödesin" | Fatura › Ödeme bağlantısı gönder |
| "Cari karta bayi sınıfı ekle" | Cari kartta **Alan ekle** (yetkiyle) → Yapılandırma |
