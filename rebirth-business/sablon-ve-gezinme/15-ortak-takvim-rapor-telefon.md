# Ortak takvim, raporlar, kişi listesi ve telefon · Taslak 1

23 Aralık 2026 · Mustafa'nın onayladığı ortak kararlar. Müşteriye dönük karşılığı `ai-calendar.md`, `raporlar-ve-analiz.md`, `deneyim.md` ve `kisi-ve-kurulus.md` sayfalarındadır. [Ortak kurallar](01-ortak-gezinme-kurallari.md) Sürüm 1.7'ye ve [ortak ekranlara](06-ortak-ekranlar.md) dayanır.

**Kapsam:** [Rebirth AI Calendar](#takvim) · [Raporlar ve Analiz](#rapor) · [Kişi ve kuruluşlar](#kisi) · [Telefonda tek Rebirth uygulaması](#telefon).

**İşaretler:** **K** kaynakta yazılı · **M** Mustafa onayladı (23 Aralık) · **Ö** öneri, yerleşim · **B** belirsiz. İşaretsiz satır **Ö**'dür.

**Ortak mantık:** AI Files nasıl ortak dosya hizmetinin uygulamasıysa, takvim ve raporlar da öyledir. Her iş kaydının tek sahibi, her ortak yeteneğin tek hizmeti vardır; ürünler kendi takvimini ve rapor motorunu yazmaz, aynı ekranı kendi kayıtlarına süzülü açar.

---

<a id="takvim"></a>

## 1. Rebirth AI Calendar

**Soru:** Bugün neredeyim; bu iş için kim, ne zaman boş?

Ayrıca satılmaz (M). Kişisel alan Rebirth Hesabı ile, şirket alanı kurulumla gelir. Kip: tek yüzey, telefonda Cep. Hub'da **Uygulamalarım**'dadır. Kısa kod `tkm`.

### 1.1 Kim neyin sahibi?

| Kayıt | Sahibi | Takvimde |
|---|---|---|
| Basit etkinlik; toplantının zamanı, katılımcıları, yeri ya da bağlantısı, daveti, tekrarı | **AI Calendar** | Burada açılır ve değişir |
| Toplantının gündemi, notları, kararları, üstlenilen işleri | **WORK** | "WORK'te aç" |
| İzin, vardiya | HR | Yalnız müsaitlik; **izin olduğu ve nedeni yazmaz** |
| Servis randevusu · eğitim oturumu · müşteri görüşmesi · sefer | Servis · LMS · CRM · Lojistik | Kendi kaydını açar |

WORK sonradan kurulunca toplantı **kopyalanmaz**; gündem ve not aynı etkinliğe eklenir. WORK kaldırılırsa etkinlik kalır, WORK içeriği kendi şirket ve yetki kuralıyla saklanır, takvim kullanıcılarına açılmaz.

### 1.2 Zamanı kim kapatır?

| Seviye | Örnek |
|---|---|
| **Taşınamaz** | Onaylı izin, kesinleşmiş servis randevusu, zorunlu oturum |
| **Esnek** | Kabul edilmiş toplantı, planlanan görüşme |
| **Geçici** | Henüz kabul edilmemiş davet |
| **Yalnız bilgi** (kimseyi meşgul etmez) | Görevin son tarihi, fatura vadesi, kampanya ve yayın tarihi, bakım penceresi |

Zemin çalışma saatidir: vardiya varsa HR'dan, yoksa şirketin çalışma saatlerinden (07 §3.2). Yol ve hazırlık payını randevunun sahibi ürün ekler. Kapsam insan, araç, oda ve ekipmandır (varlık kartı, [17 §3](17-ortak-yetenekler.md#y3)); makine kapasitesi MRP'dedir.

### 1.3 Gezinme

| Yer | İçerik | Neden |
|---|---|---|
| Üst araç çubuğu | Bugün · ‹ › · **Gün · Hafta** · **Yeni etkinlik** | Açılış kendi günümdür |
| Sol | Küçük ay · **Takvimlerim**: Kişisel · şirket şirket · **katmanlar** (Toplantı, Randevu, Eğitim, Görüşme, Sefer, Bilgi), aç ve kapat | Kaynak karışmasın |
| Sol, yalnız yetkiyle | **Ekip** (yönetici, planlamacı) | Çalışana kimin izinli olduğu gösterilmez (10 §2.3) |
| Orta | Gün ya da hafta; çakışma şeridi | — |
| Sağ (P8) | Seçili kaydın özeti · **Kaydı aç** · AI Asistan | Kayıt kendi ürününde kalır |
| Ayarlar | Dış takvim (Bağlantılarım'ı açar) · dışarıya ne gitsin · çalışma saatim · hatırlatma | A7 |

**Yeni etkinlik:** ad · saat · kişiler · yer ya da görüşme bağlantısı · **Kişisel mi, hangi şirket mi** (belirsizse kişisel) · tekrar. Kişi seçilince yalnız davet edilenlerin **nedensiz** müsaitliği görünür. WORK varsa "Gündem ekle".

| Kayıt | Birincil | Daha fazla |
|---|---|---|
| Benim etkinliğim | Düzenle | Bu tekrarı · bütün tekrarları değiştir · İptal et (davetlilere haber gider) |
| Davet | **Kabul et** · Belki · Reddet | Yeni saat öner |
| Başka ürünün kaydı | **Kaydı aç** | Taşımak isterse sürükler: bu bir **öneridir**, sahibi ürün kabul eder ya da nedenini yazar |

**Sağ tık:** Aç · Bağlantıyı kopyala. **Kısayol:** `Alt N` yeni etkinlik; `← →` gün. **AI Asistan:** "Perşembe Deniz ile yarım saat bul" taslak davet hazırlar; göndermek insandadır. AI Mail'in toplantı önerisi de taslaktır, takvimin ikinci kaydı olmaz.
**Telefon:** `Gün | Hafta | + | Ara`.

### 1.4 Ürünlerin içinde

Servis › Takvim · HR › İzin takvimi ve Vardiyalar · LMS › Oturumlar · WORK › Toplantılar · CRM › Bugün **aynı bileşeni** kendi kayıtlarına süzülü açar. Başlık ürünündür; **Takvimde aç** bütün katmanlarla AI Calendar'a geçer, dönüş U4'e uyar. Home'un **Bugün** kartı da buradan okur.

### 1.5 Sınırlar

- Şirket, kişinin izin verdiği takvimde kişisel etkinliğin yalnız "Meşgul" olduğunu görür; kapalı ağdaki kurum kişisel takvime ulaşmaz. Bir şirketin toplantısı, kişinin öteki şirketinde görünmez.
- **Dış takvim** (Bağlantılarım; kişisel ve kurumsal hesap ayrı): düğüm yazar, dışarıya varsayılan olarak saat ve "Meşgul" gider. Müşteri adı, tutar ve izin gitmez. Daveti Rebirth gönderir, çift davet oluşmaz.
- Dışarıdaki değişiklik **hiçbir kaydı kendiliğinden değiştirmez**: fark gösterilir, sahibine sorulur. Dış kopyayı silmek ret sayılmaz.
- Eşitlemede tekrarın tek örneği, saat dilimi ve yaz saati, iptal ve çift kayıt korunur. Bağlantı kesilince son eşitleme saati yazar. Kısıtlı ve kapalı ağda dış takvim yoktur (K).

**Prototipin ilk turu:** gün ve hafta · katmanlar · çakışma uyarısı · basit etkinlik · Servis'te süzülü açılış. Dış eşitleme ve ürün kaydını sürükleyerek taşıma onayı yalnız Yol 21 kadar çizilir.
**Sonraya bırakılanlar:** görüntülü görüşme altyapısı · internetten randevu.

---

<a id="rapor"></a>

## 2. Raporlar ve Analiz

**Soru:** İşim nasıl gidiyor?

Ortak hizmettir, ayrıca satılmaz ve **ERP lisansı gerektirmez** (M). ERP'deki kabul edilmiş rapor ekranının kabuğu buraya çıkar, yenisi çizilmez.

| Giriş | Ne açar |
|---|---|
| Hub › **Raporlar ve Analiz** (`ra`) | Yetkili olduğum bütün ürünlerin raporları |
| Üründeki **Raporlar** satırı · ERP'de `RP` | Aynı ekran, o ürüne süzülü; süzgeç görünür ve kaldırılabilir |
| Çok şirketli kurumda **Grup raporu** | Salt okunur; ayrı yetki |

**Sekmeler (menü v5):** Tümü · Rolüm için · Sabitlediklerim · Görünümler ve teslim. Kullanıcı **Rolüm için** ile başlar. Hazır olmayan rapor listede görünmez.

**Rapor ekranı:** süzgeç · görünümü kaydet · **Home'a ekle** · dışa aktar (ayrı yetki) · **Çıktı al** (Çıktı Merkezi basar, hesaplamaz). Başında **nasıl hesaplandı** satırı durur: esas tarih, para birimi ve kur, iade ve indirim, kesinleşmemiş kayıt, veri saati, tanımın sürümü.

| Ürün | İlk hazır raporlar | Zaten kendi ekranı olan (rapor sayılmaz) |
|---|---|---|
| ERP | Menü v5'teki katalog | — |
| CRM | Huni dönüşümü · görüşme sayısı · kaynağın getirisi | Tahmin, Sonuçlar |
| Orbit · E-Ticaret · B2B · POS | Nokta satışları · iade · portal kullanımı · mağaza özeti | Mutabakat, Gün sonu |
| Servis · Destek Masası | Çözüm süresi · tekrar ziyaret · talep hacmi | Arıza analizi, Hizmet kalitesi |
| Lojistik · Pazarlama · MRP | — | Teslimat performansı, Sonuçlar, Plan–gerçekleşen |
| C2C | Pazar hacmi · uyuşmazlık oranı | Mutabakat |
| HR | Kadro · giriş ve çıkış · izin yükü · fazla çalışma | — |
| WORK · LMS | Gecikme ve tamamlanma · uyum dökümü | Ekip yükü, Efor |
| İletişim Merkezi | Teslim raporu | — |

**Kurallar**

1. **Raporu sorunun sahibi hazırlar, sayıyı sahibi tanımlar.** Net satışın tek tanımı vardır; fırsat tutarı, sipariş, satış ve tahsilat ayrı ölçülerdir.
2. Rapor yetki üretmez. Göremediğim sütun kapalı gelir, nedeni yazar; `0` yazılmaz.
3. **Gizli sayı dolaylı yoldan da çıkarılamaz** (K `rebirth-ai.md`): iki raporun farkı, kayıtlı görünüm ve dışa aktarma dahil. Çıkarılabiliyorsa sonuç bütünüyle kapanır; korumayı hassas ölçünün sahibi tanımlar.
4. Bakiye ve yaşlandırma canlı kayıttan okunur; eğilim özetinin güncelleme saati yazar.
5. Kampanyada **ek satış · brüt kâr · gider düşülmüş katkı** üç ayrı ölçüdür. Mali kaynak yoksa kârlılık gösterilmez.
6. Veri düğümünde kalır; ham kayıt düğümler arasında ya da KontrolSoft'ta toplanmaz. Kişisel AI uygulamalarının verisi rapora girmez.
7. Üzerinden karar ya da kayıt açılan ekran ürününde kalır.

**Sıfırdan pano tasarlama yoktur.** **Telefon:** rapor okunur, dışa aktarma ve görünüm kaydetme masaüstündedir. **AI Asistan** sayıyı açıklar, hesaplamaz.

---

<a id="kisi"></a>

## 3. Kişi ve kuruluşlar

Kişi ve Kuruluş kartının listesidir (M). Hub'da kutucuğu yoktur (K6); CRM dışında Destek Masası, B2B ve Servis'in **Ortak kayıtlar** grubundan ve komuttan (`kis`) açılır.

| Yer | İçerik |
|---|---|
| Liste | Ad · tür (kişi, kuruluş) · bağlı kuruluş · ilişkiler (müşteri, tedarikçi, bayi, çalışan; yalnız görebildiğim) |
| Görünüm | Kişiler · Kuruluşlar · Olası mükerrer · **Veri talepleri** (yalnız veri talebi yetkilisinde) |
| Yeni | Kişi · Kuruluş. **Cari açmaz** |
| Kart | Ortak kart (K4): iletişim, izin ve ret, İlgili |

**Üç şeyle karıştırılmaz:** AI Contacts kişisel ilişki hafızasıdır, cari liste ticari hesaptır, Yönetim Merkezi kullanıcı ve yetkidir. Liste yetki vermez: maaşı, bakiyeyi, kişisel notu ve başka şirketle ilişkiyi göstermez.

---

<a id="telefon"></a>

## 4. Telefonda tek Rebirth uygulaması

Masaüstü ekranı küçültülmez. İş ürünleri **tek uygulamadadır** (M); teknisyen, şoför ve plasiyer doğrudan kendi ekranına girer. AI Identity, AI Mail, AI Contacts, AI Files ve AI Calendar ayrı uygulamalardır. Kasa, istasyon ve el terminali telefon uygulaması değildir.

| # | Kural |
|---|---|
| 1 | **Ortak kabuk:** giriş · Home · İşlerim · Bildirimler · Ara · AI Asistan (06 §2). Üstüne ürünün kendi alt çubuğu gelir |
| 2 | **Yetkili olduğum kayıt okunur; tek elle ve kısa sürede biten iş yapılır.** Kurum politikası ya da kaydın gizliliği telefonu kapsam dışı bırakabilir |
| 3 | Masaüstü işine rastlanırsa boş ekran çıkmaz: özet ve **Masaüstünde devam et**. Taslak orada yarım iş olarak bekler |
| 4 | **Söyleyerek açma:** "Deniz Otelcilik'i aç", "geçen ayki faturasını göster". Asistan açar ve taslak hazırlar, kesinleştiren insandır. Model yoksa aynı iş Ara ile yürür. Önce yazı, ses sonra |
| 5 | **Ekranlar uygulamanın içindedir,** güncelleme mağazadan gelir. Sunucudan rol, menü, izin ve veri gelir; telefona yalnız kişinin verisi iner |
| 6 | **Desteklenen sürüm sınırı iki taraflıdır.** Eski uygulama önce uyarı alır, sonra güncellenmeden açılmaz; eski düğüm de sınırın gerisinde kalamaz. Düğümün desteklemediği iş görünmez. Süresi ticari karar, prototipte örnek tarih |
| 7 | Saha işi internetsiz yürür: P9 aynen geçerlidir |
| 8 | Etkisi büyük işte ek doğrulama istenir, iş masaüstüne gönderilmez. Bağımsız ikinci onay kuralı sürer. Geri yükleme gibi düğüm işleri bu uygulamada yoktur |

---

## 5. Dört kullanıcıyla sınama (R1)

Kâğıt üzerinde yürütüldü.

| Kullanıcı | Senaryo | Sonuç |
|---|---|---|
| İlk kez kullanan işletme sahibi | Yalnız CRM'i var, "bu ay ne kadar teklif verdim?" | Hub › Raporlar ve Analiz (sade profilde ürün menüsünde Raporlar yoktur); ERP istenmez |
| Deneyimli operasyon çalışanı | Servis takviminde randevu kaydırmak | Servis › Takvim'de taslak taşır, kesinleştirir; teknisyenin öteki işi çakışırsa nedensiz görünür |
| Kurumsal yönetici | Ekibin haftasını görmek | Ekip katmanı yetkiyle; izin nedeni yazmaz |
| Yapay zekâya iş devreden | "Yarın öğleden sonra ekiple toplantı ayarla" | Taslak davet; gönderim insanda |

## 6. Katalog sayfalarına sonra işlenecekler

**İşlendi (23 Aralık).** Bu listedeki maddeler katalog sayfalarına aktarıldı.

- Yeni sayfa: `ai-calendar.md`; dört AI uygulamasını sayan bütün sayfalar **beş** olur (README, `readme_for_agents.md`, `kisa-tanitim.md`, `sozluk.md`).
- Yeni ortak hizmetler: takvim ve raporlama (`hizmetler.md`). `erp.md#analiz`: rapor merkezi ortak hizmettedir.
- `work.md`, `servis-yonetimi.md`, `hr.md`, `lms.md`, `crm.md`: ortak takvim. `deneyim.md`: tek telefon uygulaması.
- `kisi-ve-kurulus.md`: liste ekranı.
