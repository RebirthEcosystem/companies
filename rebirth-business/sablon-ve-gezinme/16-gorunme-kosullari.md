# Görünme koşulları · Taslak 1

23 Aralık 2026 · Hangi menü satırı, hangi profilde ve hangi koşulda görünür? Prototip brief'inin **zorunlu ekidir**. Çalışma belgesi; bu klasör dışına aktarılmaz.

**Nasıl okunur?**

- **Profil** satırın hazır geldiği en sade profildir. Profil yetki, lisans ya da güvenlik **değildir**: gizli satır aramada yine çıkar (01 T3).
- **Koşul** sağlanmazsa satır hiçbir profilde çizilmez. Koşul bir yetenek, yetki, kapsam, bağlantı profili ya da kullanımdır.
- "Kullanınca" yazan satır ilk kullanımda belirir ve bir kez bildirilir.
- Burada olmayan satır her kullanım profilinde görünür; yeteneğin edinilmiş, **bağlantı profilinin uygun** ve yetkinin var olması yine şarttır (Y, 01 K8a).
- Profil, ürün belgesindeki Sade, Standart ve Yoğun listelerinden gelir; belgede yazmayan satırın profili **Ö**'dür.
- Ürün belgesiyle çelişirse **bu tablo geçerlidir**; fark teslim notuna yazılır.

## Ortak

| Satır | Profil | Koşul |
|---|---|---|
| Favoriler grubu | Sade | En az bir favori |
| Ortak kayıtlar grubu | Sade | 01 K8'in üç koşulu; Varlıklar için aşağıdaki satır geçerlidir |
| Raporlar | Standart | O ürünün hazır raporu ve rapor yetkisi |
| Görüntüleme kapsamı, şirket süzgeci | Sade | Birden çok şirket |
| Hub › Raporlar ve Analiz | Sade | En az bir rapora yetki |
| Hub › Entegrasyon, Çıktı, İletişim merkezleri | Sade | Yetenek, yetki ve bağlantı profili (12 §2.2) |
| Hub › Store satırı | Sade | Store'u görebilen kişi (07 §4.1); kapalı ağda çizilmez. Edinilebilir adlar ticari yetkiyle |
| AI Asistan düğmesi | Sade | Kullanılabilir ve izinli model (kapalı ağda yerel model); 13 §5'teki yüzlerde hiç yoktur |
| İşlerim › Vekâlet, Üzerime al | Sade | Vekâlet · birden çok kişiye düşen iş |
| Hesap › Müşteri değiştir | Sade | İki kurumsal müşteride üyelik |
| AI Calendar › Ekip | Standart | Yönetici ya da planlamacı yetkisi |
| Ortak kayıtlar › Varlıklar | Standart | HR, Lojistik, Servis, takvimde kaynak ayırma ya da ERP demirbaş kullanımı. ERP'de Demirbaşlar ekranının bulunması bu listeyi kaldırmaz: o yalnız mali görünümdür |
| Yapılandırma › Formlar · Ek alanlar · Etiketler | Standart | Tanımlama yetkisi |
| Ödeme bağlantısı gönder | Sade | Ödeme hesabı bağlı ve Bağlı profil |
| Müşteri alanı ayarları | Standart | Müşteriye açılan en az bir uygulama ve Bağlı profil |

## ERP

| Satır | Profil | Koşul |
|---|---|---|
| `DP` Stok ve Depo | Sade | Stoklu ürün ya da stok takibi açık |
| `MH` Muhasebe | Standart | Muhasebe yeteneği (Palladium ve üstü); sadede kullanınca. Yoksa çizilmez |
| `ED` e-Dönüşüm | Standart | Ülke paketi gerektiriyor |
| Satış › Vadesi geçen tahsilatlar | Standart | Sadede yalnız Cari'ye giremeyen kişide |
| Dönem faturası gelenler | Standart | Satış sözleşmesi var |
| Tekrarlayan taslaklar | Sade | Tarihli tekrar kurulmuş |
| Eşleşmeyen grup içi belgeler · Grup raporu | Standart | Çok şirketli kurum |
| Tedarik masası | Standart | Stok takibi, üretim ya da otomasyon önerisi |
| Fatura farkları | Standart | Sipariş ya da mal kabul kullanılıyor |
| Kur farkları | Standart | Dövizli işlem |
| Satış ve yayın noktaları | Standart | Birden çok nokta |
| Seri numaraları · Lotlar | Standart | Seri ya da lot izleme |
| Gün sonu | Standart | — |
| Finansal projeler | Standart | Kullanınca |
| Demirbaşlar | Standart | Kullanınca |
| Hesap belirleme kuralları · Sınıflama denetimi · Alt defter mutabakatı | Yoğun | Muhasebe yeteneği |
| Mali tablolar | Standart | Muhasebe yeteneği |
| Satış kârlılığı, marj | Standart | Maliyet yetkisi |

## CRM ve CMS

| Satır | Profil | Koşul |
|---|---|---|
| CRM · Sonuçlar | Standart | — |
| CRM · Tahmin | Yoğun | Ekip ve hedef |
| CRM · Ekibim, Dağıtılacak taslaklar | Standart | Ekip |
| CRM · Bayi tescilleri | Yoğun | B2B bağlı |
| CRM · Grup görünümü | Yoğun | Çok şirket ve açık yetki |
| CMS · Yazılar | Standart | Blog kullanılıyor |
| CMS · İçerikler | Standart | En az bir içerik türü |
| CMS · Ürün vitrini | Standart | Site ürün sergiliyor |
| CMS · Diller | Standart | Birden çok dil |
| CMS · Medya | Standart | — |
| CMS · İstatistikler | Yoğun | Ölçüm açık |
| CMS · Taşıma ve yönlendirmeler | Yoğun | — |

## Ticari aile

| Satır | Profil | Koşul |
|---|---|---|
| Orbit · Tahsis ve eşitleme, Vitrin sıralaması, Mutabakat | Standart | Eşitleme ve mutabakat için pazaryeri ve Bağlı profil |
| Orbit · Kârlılık | Yoğun | Finans yetkisi |
| POS müdürü · Hazırlanacak siparişler | Sade | Mağazadan teslim var |
| POS kasa · seri no | Sade | Ürün seri izleniyor |
| POS müdürü · Fiyat ve etiketler | Standart | — |
| B2B · Teklif istekleri, İtirazlar ve dekontlar | Standart | Bağlı profil |
| B2B · Gruplar | Standart | Birden çok bayi grubu |
| B2B · Dosyadan al | Sade | Kısıtlı profil |
| E-Ticaret · Müşteriler | Standart | Sadede hesap siparişten açılır. Site yöneticisine çizilmez |
| E-Ticaret · Ödemeler, Bırakılan sepetler, Yorumlar | Standart | Bağlı profil. Sonuç belirsiz ödeme sadede Başlangıç'ta görünür |
| E-Ticaret · alan adı, adres yönlendirme | Sade | CMS bağlı değil |
| Lojistik · Seferler | Sade | Kendi aracıyla dağıtım |
| Lojistik · Taşıyıcı hesabı | Standart | — (dökümü dosyadan da alınır) |
| Lojistik · Teslimat performansı | Standart | — |
| Pazarlama · Kitleler, Hazır akışlar, Kuponlar, Sonuçlar | Standart | Sadede kampanyanın içinden |

## Operasyon

| Satır | Profil | Koşul |
|---|---|---|
| Destek · Açık talepler (tek görünüm) | Sade | Tek temsilci; ikincisi gelince Bana atanan ve Atanmamış |
| Destek · Masalarım | Standart | Birden çok masa |
| Destek · Ön kabul | Sade | Şirketi belirsiz mesaj var |
| Destek · Hizmet kalitesi | Standart | Yönetici yetkisi |
| Servis · Takvim, Atölye, Teknisyenler | Standart | Sadede ikinci teknisyen ya da cihaz kabulü gelince |
| Servis · Harita | Standart | Bağlı profil |
| Servis · Plan öner | Standart | Sıralanacak birden çok ziyaret |
| Servis · Dönüş bekleyen parça | Standart | Parça dönüşü izleniyor |
| Servis · Servis ağı, Dış serviste | Standart | Yetkili servis var |
| Servis · Bakım sözleşmeleri | Standart | Sözleşme var |
| Servis · Arıza analizi | Standart | Lot ya da seri **şart değil** |
| MRP · `PL`, `AT` | Standart | Sadede iş merkezi ya da kapasite kullanınca |
| MRP · `FS` Fason | Standart | Kullanınca |
| MRP · `ML` Maliyet | Yoğun | Maliyet yetkisi |
| MRP · Seçenek kuralları · Kullanılan lotlar | Standart | Seçenekli ürün · lot izleme |
| C2C · İşlemler, Uyuşmazlıklar, Mutabakat | Sade | Ödemeli pazar ve Bağlı profil |

## Çalışan ve bilgi

| Satır | Profil | Koşul |
|---|---|---|
| HR · İzin takvimi, Devam ve puantaj, Süreler, Özlük belgeleri | Standart | — |
| HR · Vardiyalar | Standart | Vardiyalı düzen |
| HR · Hedefler ve değerlendirmeler | Standart | Ayrı yetki |
| HR · Kural değişikliği | Standart | Yeni kural sürümü geldi |
| WORK · Toplantılar | Standart | — |
| WORK · Ekip yükü · Efor | Standart | Yetki · efor kullanılıyor |
| LMS · Yükümlülükler, Değişiklik etkisi | Standart | — |
| LMS · Değerlendirme | Standart | Sınav yetkisi |
| LMS · Akademi, Kuruluşlar | Standart | Dışa açık eğitim |
| Meridian · Değerlendirmeler, Bağlamlar, Benimle paylaşılanlar | Standart | Kullanınca |
| Meridian · Yorumlar | Sade | Kurumsal ya da paylaşılan sayfa |

## Yönetim ve platform

| Satır | Profil | Koşul |
|---|---|---|
| Yönetim · Organizasyon, Lisanslar ve Abonelikler, Yapay zekâ ve Ajanlar | Standart | — |
| Yönetim · Yapılandırma, Denetim | Yoğun | — |
| Yönetim · Kurumsal giriş | Yoğun | Kurum kullanıyor |
| Store · Faturalar ve ödeme | Sade | Faturayı görme yetkisi |
| Store · Deneme iste | Sade | Ürüne deneme veriliyor |
| Lisans Merkezi · Tahsisi değiştir | — | Birden çok düğüm ve ayrı yetki |
| Lisans Merkezi · Çevrimdışı belge, Güncelleme paketi | — | Kapalı ağ düğümü |
| Entegrasyon · Kaynak sistemler | — | Harici sistem bağlı |
| Çıktı · Belge türleri, Atamalar, Marka profilleri | Standart | — |
| Noktalar · Şube alanı | — | Birden çok şube varsa seçilir; tekte yalnız yazar |
| Node Admin · Eski sürüme dön | — | Doğrulanmış kurtarma planı |
