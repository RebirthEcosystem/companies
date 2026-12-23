# Ekran ve gezinme şablon haritası · Taslak 4

Taslak 4 (23 Aralık): Raporlar ve Analiz, Kişi ve kuruluşlar ve Rebirth AI Calendar eklendi (15).

22 Aralık 2026 · Taslak 3: Tur 8'de bölüm 3 ve 6, ürün belgelerindeki kesin kararlarla eşitlendi. **Ayrıntıda ürün belgesi (03–12) geçerlidir.** Taslak 1'in üzerine ChatGPT ile Claude'un mutabakatı ve Mustafa'nın yönü işlendi. 2.1: ChatGPT'nin taslak değerlendirmesi (Home, Tezgâh, Meridian, ortak kart, Kişi ve Kuruluş kartı). Proje belgesidir.

**Kaynaklar:** Companies `379fb1d`; Atlas `db69929`; Design Lab `dbb7025` (tasarım sistemi 1.2, `docs/Rebirth_V2_Menu_Mimarisi_v5.md`, prototip `src/`).

**İşaretler:** **K** kaynakta yazılı (yanında kaynak); **Ö** bu çalışmanın önerisi, kaynakta yok; **B** belirsiz. Varsayım yapılmadı; kaynakta olmayan her hücre Ö ya da B'dir.

Bu belgeyle birlikte okunacaklar: `01-ortak-gezinme-kurallari.md`, `02-deneme-erp-crm-cms.md`.

## 0. Belgelerin kalıcı yeri (Mustafa ve ChatGPT, 21 Aralık)

| Depo | Sorumluluğu |
|---|---|
| **Engineering** | Gezinme mimarisinin ana kaynağı: ekran envanteri, menü ağaçları, erişim kuralları, açılış ve dönüş davranışları. Geliştirme şartnamesinin parçası |
| **Companies** | Ürünün kullanıcıya sunduğu deneyim ve genel gezinme mantığı (tek bir "Gezinme" sayfası olabilir) |
| **Design Lab** | Görsel yerleşim, bileşenler, etkileşimler ve çalışan prototipler; Engineering'deki kararları somutlaştırır |
| **Atlas** | Ürün bilgisi ve ilgili kaynaklara referanslar |

**Mustafa, 21 Aralık:** Companies çalışması bitene kadar Atlas, Engineering, Design Lab ve diğer depolara hiçbir aktarım yapılmaz. Companies bittikten sonra o depolar temizlenip yeni bilgilerle eşleştirilecek; bu belgeler o işin girdisidir. Yukarıdaki tablo hedef dağılımdır, aktarım planı değildir.

## 1. Yaklaşım

| Konu | Karar |
|---|---|
| Tasarım dili, görsel kimlik, ortak bileşenler | Korunur (Design Lab 1.2, 17 Aralık kabulü) |
| Sekiz ortak erişim noktası | İşlevleri güncellenerek korunur (bölüm 2) |
| Tezgâh, tek yüzey, cep kipleri; yoğunluk kademeleri; klavye ve dokunma | Korunur |
| Ürünlerin ekran sınırları | Companies'e göre yeniden değerlendirilir |
| Üst, alt, yan ve açılır menüler; ürünler arası geçişler | Baştan değerlendirilir |
| Menü v5 | Referans; bağlayıcı değil |
| Mevcut prototip | Yararlı deneyim korunur; bağlayıcı değil |

Her eski karar yeniden doğrulanır; doğru olan aynen kullanılır. Menü ağacı özellik envanterine dönüştürülmez: her öğe üç soruya yanıt verir (kurallar belgesi, kural G1).

## 2. Sekiz çelişki için kararlar

| # | Konu | Karar | Değişen kaynak (aktarılacak) |
|---|---|---|---|
| 1 | Meridian ve AI Asistan | Ortak çubuğun üçüncü erişimi **AI Asistan**. Design Lab'deki ipucu, panel ve geniş çalışma alanı deneyimi AI Asistan'ındır; tam ekran için Meridian gerekmez. **Meridian** kendi çalışma alanı, sayfaları ve hafızası olan üründür. AI Asistan'da başlayan iş **Meridian'da devam et** komutuyla kalıcı çalışmaya dönüşebilir | Design Lab 1.2 `02-ortak-erisim`, `06-meridian`, `10-acik-kararlar` 4; karşılaştırma listesi 43 |
| 2 | ERP içindeki "Opsiyonel uygulamalar" | ERP'nin ana menü ağacından kaldırılır. Üç erişim biçimi: **uygulamaya geçiş** (Hub), **bağlamsal geçiş** (ERP cari kartından CRM fırsatları), **ortak yetenek kullanımı** (CMS'ten Ticari Çekirdek ürün kartı). ERP içinde gerekirse "İlgili uygulamalar" bağlantıları olur; ana giriş kapısı olmaz. Tezgâh'ta ERP, CRM ve MRP pencerelerinin birlikte açık olması sahiplik anlamına gelmez | Menü v5 §4 (ray), §6; Atlas `navigation.paths` (crm, pos, mrp, cms, channels, marketing, service) |
| 3 | AI Files ve dosyalar | Dört yüzey (22 Aralık): **ortak seçici ve yükleme**, **uygulama içi dosyalar** (kaydın dosyaları; ERP'deki Dosyalar deneyimi korunabilir, **AI Files'ta aç** komutuyla tam uygulamaya geçilir), **dış teslim ekranı** (davetli yalnız istenen dosyayı yükler), **AI Files** (kendi adresi ve gezinmesi olan uygulama). İlk üçü ortak dosya hizmetine dayanır; hizmetin kendi giriş kapısı yoktur (kurallar K6) | Atlas `drive` menü yolu; Design Lab `dm` çalışma alanı |
| 4 | Yönetim Merkezi | Kendi adresi ve Hub erişimi olan merkezi yönetim uygulaması; Tezgâh'ta pencere olarak da açılabilir. Ayarların yeri: kişisel tercih → **Hesap**; uygulamaya özgü tercih → **Uygulama ayarları**; kurumsal yetki, kullanıcı, politika → **Yönetim Merkezi**; lisansın ticari yönetimi → **Lisans Merkezi**; teknik düğüm yönetimi → **Sistem Yönetim Paneli (Node Admin)** | Design Lab 1.2 `03` "Organizasyon ve kullanıcı yönetimi" satırı |
| 5 | İşlerim | Dört kavram ayrılır: **İşlerim** (yapmam, değerlendirmem, takip etmem gereken işler), **iş rafı** (açık pencerelerim ve süren çalışmalarım), **Bildirimler** (bilmem gereken gelişmeler), **WORK** (ekip işleri ve projeler). Açık pencere ile bekleyen görev aynı kavram değildir. Sekizinci erişim ikiye ayrılır: İşlerim ve açık çalışmalar | Design Lab 1.2 `02` erişim 8 |
| 6 | Design Lab'de satırı olmayanlar | Satış ve Yayın Noktaları: ortak yönetim ekranı ve uygulama içinden bağlamsal erişim. Veri Entegrasyon Stüdyosu: kendi çalışma alanı, tam ekran, uygulama içinden başlatma. Rebirth Status: herkese açık bağımsız sayfa, ortak çubuk yok. Sistem Sağlığı: yetkiye göre operasyonel ve teknik görünüm, Home'da özet. Her ekran ayrı uygulama kutucuğu olmak zorunda değildir | Design Lab 1.2 `03` |
| 7 | Servis Yönetimi ve C2C | Geliştirme önceliği ile hedef deneyim ayrıdır; profiller şimdi tanımlanır (bölüm 3) | Design Lab 1.2 `03` ("atanmadı") |
| 8 | Ayrı geliştirilen uygulamalar | **(21–22 Aralık, Mustafa)** AI Mail, AI Contacts ve AI Identity'den şablon değişikliği istenmez, yalnız ekleme istenir; bağımsız AI Files için tasarım notu yazıldı (kurallar P11, belge 11). AI Identity, AI Mail ve Lisans Merkezi'nin mevcut arayüzleri incelenir; farklı geliştirilmiş olmaları ortak tasarım sistemini değiştirmek için tek başına gerekçe değildir. Lisans Merkezi'nde KontrolSoft personeli, iş ortağı ve müşteri yetkilisi deneyimleri ayrı değerlendirilir | — (inceleme işi) |

## 3. Ekran envanteri

Sütunlar (ChatGPT A listesi):
- **Sahip:** ekranın sahibi olan uygulama ya da hizmet.
- **Adres:** kendi doğrudan adresi var mı.
- **Hub:** Hub'da uygulama olarak görünür mü.
- **Başka yerden:** başka uygulamadan nasıl açılır.
- **Biçim:** pencere (T), yüzey (Y), tam ekran / sayfa, panel.
- **Bağlam:** açıldığı yerin şirket ve kayıt bağlamını devralır mı.
- **Dönüş:** kapanınca kullanıcı nereye döner.
- **Profiller:** bir ürünün birden çok kullanıcı profili ve şablonu olabilir (ChatGPT B).

Kendi uygulama giriş kapısı olmayan bileşenler (Kişi ve Kuruluş, ortak dosya hizmeti, Otomasyon hizmeti, Gizli Anahtarlar, Olay altyapısı, Lisans Denetimi, Rebirth AI, Platform SDK, Tasarım sistemi) tabloda yoktur; görünümleri ilgili ekranın satırındadır. Bunlardan bazılarının başka uygulamalardan açılan **ortak kayıt ekranları** vardır: Kişi ve Kuruluş kartı bölüm 5'tedir (kurallar K6). Taslak 1'deki kaynak dökümü geçerlidir.

### Çatı

| Ekran | Sahip | Adres | Hub | Başka yerden | Biçim | Bağlam | Dönüş | Profiller |
|---|---|---|---|---|---|---|---|---|
| Merkez Paneli | Çatı | Evet (K, Companies) | Hayır; müşteri Hub'ında görünmez (K) | Lisans Merkezi'nden kurum kartı (12 §11) | Tek yüzey, bağımsız | Kurum ve rol | — | KontrolSoft personeli; Rebirth iş ortağı |
| Lisans Merkezi | Çatı | Evet; canlı, ayrı uygulama | Hayır | Store ve Yönetim Merkezi'nden "Hakkın kaynağını gör" (07 §6) | Tek yüzey; canlı şablon korunur (12 §11.2) | Müşteri yetkilisinde kendi kurumu (K) | Açıldığı ekran | KontrolSoft personeli; iş ortağı; müşteri yetkilisi |
| Rebirth Status | Çatı | Evet, herkese açık (K) | Hayır | Login ve hata ekranlarından bağlantı (Ö) | Sayfa | Yok | — | Herkes; ortak çubuk yok (karar 6) |
| Sistem Yönetim Paneli (Node Admin) | Müşteri düğümü | Evet, ayrı oturum (K) | Yalnız düğüm yöneticisine, dış bağlantı | Kesinti raporundan "Teknik durumu aç" (12 §9) | Tek yüzey, bağımsız; ortak çubuk yok | Düğüm; şirket değil (K) | — | Sahip; operatör; denetçi |

### Katman 1

| Ekran | Sahip | Adres | Hub | Başka yerden | Biçim | Bağlam | Dönüş | Profiller |
|---|---|---|---|---|---|---|---|---|
| Rebirth Login | Katman 1 | Evet (K) | Hayır | Her uygulamadan oturum gerekince (K, Companies `login.md`) | Tek kart, kabuk zemininde (K, DS 04) | Gidilecek kaydı korur (K) | Açılmak istenen kayıt (K) | Herkes; ortak çubuk yok |
| Rebirth Hesabı | Katman 1 | Evet (K) | Hesap menüsünden; uygulama kutucuğu değil (Ö) | Her ekrandan hesap menüsü (K, DS 02) | Hesap menüsü + hesap sayfası (K) | Kişi; şirket değil | Açıldığı ekran (Ö) | Herkes |
| Sistem Sağlığı | Katman 1 | Hayır; ayrı uygulama değil (12 §9) | Hayır | İş yüzü: Home kartı, bildirim, etkilenen kayıt. Teknik yüz: Node Admin › Durum | Kesinti raporu tek sayfa | Yetkiye göre | Açıldığı ekran | İş kullanıcısı; düğüm yöneticisi |

### Katman 2

| Ekran | Sahip | Adres | Hub | Başka yerden | Biçim | Bağlam | Dönüş | Profiller |
|---|---|---|---|---|---|---|---|---|
| Yapılandırma | Katman 2 | Hayır | Hayır | Yönetim Merkezi › Yapılandırma (07 §3.2); uygulama ayarlarından bağlantı | Yönetim Merkezi'nin bölümü | Evet | Açıldığı uygulama | Uygulama yöneticisi |
| Satış ve Yayın Noktaları | Katman 2 | Kaydın adresi | Hayır (K6) | POS, ERP, Orbit, CMS, B2B, LMS; komut `nok` (12 §8) | Ortak liste ve kart | Şirket (K) | Açıldığı uygulama | Kanal, mağaza ya da site sorumlusu |
| Çıktı Merkezi | Katman 2 | Evet | Kurum'da, yetkiliye (12 §2.2) | Kaydın **Çıktı al** eylemi merkezi açmaz; "Bu şablonu düzenle" açar | Tek yüzey; operatör penceresi kaydın içinde | Evet | Kayıt | Tasarımcı; operatör |
| Bildirim Merkezi | Katman 2 | Hayır (Ö) | Hayır | Üst çubuk erişim 4 (K, DS 02) | Açılır katman + ayar sayfası (K, DS 03) | Bildirimin kaydına götürür, çalışma şirketini değiştirmez (K, Companies `deneyim.md`) | Açıldığı ekran | Herkes; kural yöneticisi |
| İletişim Merkezi | Katman 2 | Evet | Kurum'da, yetkiliye | Kaydın gönderim durumundan | Tek yüzey | Şirket | Kayıt | İletişim sorumlusu |
| Entegrasyon Merkezi | Katman 2 | Evet | Kurum'da, yetkiliye | Kayıttaki bağlantı uyarısı; Bağlantılarım kartı | Tek yüzey | Şirket | Açıldığı ekran | BT yöneticisi |
| Veri Entegrasyon Stüdyosu | Katman 2 | Evet (karar 6) | Hayır | Listedeki **İçe aktar**; komut `ice`; Tezgâh'ta Tümü | Tam ekran, adımlı | Hedef şirket (K) | Açıldığı liste | Geçiş ya da veri sorumlusu |
| Rebirth Otomasyon | Ürün (Katman 2 listesinde) | Evet (Ö) | Evet (Ö) | Uygulamadan "Akış kur" (Ö) | Y · St; akış kurucu özgü (K, DS 03) | Şirket | — | Süreç sahibi |
| Raporlar ve Analiz | Katman 2, ortak rapor hizmeti | Evet | Rapor görmeye yetkili kişide | Üründeki **Raporlar** satırı; ERP `RP`; komut `ra` (15 §2) | Tek yüzey; Tezgâh'ta pencere | Süzgeç açan üründen gelir | Açıldığı ürün | Yönetici, ürün uzmanı |
| Kişi ve kuruluşlar | Kişi ve Kuruluş Hizmeti | Kaydın adresi | Hayır (K6) | Destek Masası, B2B, Servis; komut `kis` (15 §3) | Ortak liste ve kart | Görüntüleme kapsamı | Açıldığı uygulama | Temsilci, satış ve servis |

### Katman 3

| Ekran | Sahip | Adres | Hub | Başka yerden | Biçim | Bağlam | Dönüş | Profiller |
|---|---|---|---|---|---|---|---|---|
| Home | Katman 3 | Evet (Ö) | Evet; Hub'ın ilk satırı (ChatGPT) | Ürün kimliği Home'a değil, ürünün başlangıcına götürür (kurallar E, P5) | day · Y · Rh (K, DS 03); widget kartları (K, Companies) | Görüntüleme kapsamı (K) | — | Herkes; isteğe bağlı (K) |
| Hub | Katman 3 | Hayır | — | Üst çubuk erişim 5 (K) | Açılır katman (K, DS) | Çalışma şirketini değiştirmez (K) | Açıldığı ekran | Herkes |
| Store | Katman 3 | Evet (Ö) | Evet; kendi satırında (06 §7) | Lisans engelinden "Edin" (Ö) | day · Y · St (K) | Kurum | — | Şirket sahibi, BT yöneticisi |
| Tezgâh | Katman 3; çalışma ortamı, uygulama değil (kurallar P6) | Evet (Ö) | Hayır; Hub'da "Çalışma alanına dön" (ChatGPT) | ERP açılınca; içinde başka uygulamaların pencereleri (U5) | T (K) | Çalışma şirketi (K) | — | Yoğun veri girişi yapan kullanıcı |
| Yönetim Merkezi | Katman 3 | Evet (karar 4) | Evet (karar 4) | Tezgâh'ta pencere (karar 4); Erişim Gezgini bağlantıları (K, Companies) | Y; Tezgâh'ta T (Ö) | Şirket | Açıldığı ekran | BT yöneticisi, şirket yöneticisi |
| Bağlantılarım | Katman 3 | Evet; iki kapı (07 §5) | Hayır | Kişisel bölüm Hesap'tan, şirket bölümü Yönetim Merkezi'nden (K) | Tek yüzey, liste ve ayrıntı | Kişi / şirket | Açıldığı ekran | Kullanıcı; BT yöneticisi |
| İşlerim | Katman 3 | Evet (Ö) | Hayır; erişim 8 (karar 5) | Üst çubuk; Home "Bekleyen işlerim"; ERP rayında `İŞ`; bildirim | Y; telefonda C (Ö) | Görüntüleme kapsamı (K) | Kaynak kayıttaki karardan sonra İşlerim (Ö) | Herkes |
| Toplu karar ekranı | Katman 3 | Hayır | Hayır | İşlerim, Home kartı, uygulama kuyruğu (K, Companies) | Y (Ö) | Tek şirket (K) | Açıldığı liste | Onaycı |
| AI Asistan | Katman 3 | Hayır | Hayır; erişim 3 (karar 1) | Ortak çubuğu taşıyan ekranlar (istisnalar 13 §5) | İpucu, panel, geniş çalışma alanı (K, DS 06; karar 1) | Ekranın kaydı ve yetkisi (K) | Açıldığı ekran; "Meridian'da devam et" (karar 1) | Herkes |

### Katman 4a

| Ekran | Sahip | Adres | Hub | Başka yerden | Biçim | Bağlam | Dönüş | Profiller |
|---|---|---|---|---|---|---|---|---|
| AI Identity | Ürün | Evet (K) | Evet | Ajan izni isteyen uygulamadan (K, Companies) | Y; telefonda C (K, DS) | Kişi / kasa | — | Profesyonel; aile / proje kasası |
| AI Mail | Ürün | Evet (K) | Evet | Kayıttan "yazışmalar" (Ö) | Y; telefonda C (K, DS) | Hesap / kutu (K, DS) | — | İşletme sahibi; kurumsal kutu kullanıcısı |
| AI Contacts | Ürün | Evet (K) | Evet | Kayıttan kişi kartı (K, Companies) | C; masaüstünde Y (K, DS) | Alan (kişisel / kurum) | — | Saha satışçısı |
| AI Files | Uygulama (ayrıca satılmaz) | Evet (karar 3) | Evet | Uygulama içi dosyalardan "AI Files'ta aç" (karar 3) | Y · St (K, DS) | Kitaplık | Açıldığı kayıt (Ö) | Belge sorumlusu; kişisel kullanıcı |
| AI Calendar | Uygulama, ortak takvim hizmetinin üzerinde (ayrıca satılmaz) | Evet | Evet | Servis, HR, LMS, WORK ve CRM'in takvim ekranları; Home'un Bugün kartı; komut `tkm` (15 §1) | Y; telefonda C | Kişisel / şirket | Açıldığı ekran | Herkes; ekip görünümü yetkiyle |

### Katman 4b

| Ekran | Sahip | Adres | Hub | Başka yerden | Biçim | Bağlam | Dönüş | Profiller |
|---|---|---|---|---|---|---|---|---|
| ERP | Ürün | Evet | Evet | — | T · Yğ (K) | Çalışma şirketi | — | Satış, satın alma, finans, muhasebe, depo |
| MRP | Ürün | Evet (karar 2) | Evet | ERP siparişinden "Üretim durumu" (Ö) | Planlama T · Yğ; atölye istasyonu Y · Dk (K, DS) | Şirket, tesis | — | Planlamacı; atölye ustası (istasyon, ortak çubuk zorunlu değil) |
| CRM | Ürün | Evet (karar 2) | Evet | Cari karttan "Fırsatlar" (karar 2) | Y; telefonda C (K, DS (v)); başlangıç **Bugün** | Şirket | Açıldığı kayıt (Ö) | Satış lideri; temsilci (telefon) |
| HR | Ürün | Evet | Evet | — | İK Y; çalışan C (K, DS (v)) | Şirket | — | İK; çalışan self servis |
| WORK | Ürün | Evet | Evet | Kayıttan "Göreve dönüştür" (Ö) | Y (K, DS (v)) | Proje (tek şirket, K) | Açıldığı kayıt (Ö) | Proje lideri; ekip; dış katılımcı (yayın ortamı) |
| LMS | Ürün | Evet | Evet | İşlerim'den zorunlu eğitim (K) | Koordinatör Y; öğrenen C (K, DS (v)) | Kurum | — | Koordinatör; öğrenen; dış öğrenen (akademi, ortak çubuk yok) |
| CMS | Ürün | Evet (karar 2) | Evet | — | Y · St (K, DS) | Site, şirket (K) | — | Editör; tasarımcı. Yayımlanan site ortak çubuk taşımaz |
| Destek Masası | Ürün | Evet | Evet | Kayıttan "Talepler" (Ö) | Y · St (K, DS) | Ortak kutu çok şirket, yanıt tek şirket (K) | — | Temsilci; ekip yöneticisi |
| Orbit | Ürün | Evet (karar 2) | Evet | ERP ürün kartından "Yayın Matrisi" (K) | Tek yüzey, yoğun (08 §1.3) | Şirket, nokta | Açıldığı kayıt | Kanal sorumlusu |
| POS | Ürün | Evet (karar 2) | Evet (müdür) | — | Kasa kendi düzeni, dokunmatik; müdür tek yüzey, telefonda Cep (08 §3) | Mağaza, kasa, vardiya (K) | — | Kasiyer; mağaza müdürü |
| B2B | Ürün | Evet | Evet (yönetim) | — | Yönetim Y · St (K) | Şirket, portal | — | Satıcı yönetimi; bayi portalı (dış, ortak çubuk yok) |
| E-Ticaret | Ürün | Evet | Evet (yönetim) | — | Yönetim Y · St (K) | Şirket, site | — | Yönetim; vitrin (dış, ortak çubuk yok) |
| Lojistik | Ürün | Evet | Evet | ERP sevkiyatından "Koliler" | Ofis tek yüzey, yoğun; şoför Cep, çevrimdışı (08 §6) | Şirket, depo | Açıldığı sevkiyat | Sevkiyat sorumlusu; şoför |
| Pazarlama ve Sadakat | Ürün | Evet (karar 2) | Evet | — | Y · St (K, DS (v)) | Şirket | — | Pazarlama yöneticisi |
| Servis Yönetimi | Ürün | Evet | Evet | Destek talebinden "Servis iş emri aç" (K) | Planlama tek yüzey; atölye istasyon; saha Cep, çevrimdışı (09 §3) | Şirket | Talep | Planlamacı; atölye ve saha teknisyeni; yetkili servis (dış) |
| C2C Pazaryeri | Ürün | Evet | Evet (operatör) | — | Operatör Y; moderasyon Y, karşılaştırmalı inceleme (karar 7) | Pazar | — | Operatör; moderatör; alıcı ve satıcı (operatör markalı dış deneyim) |
| Meridian | Ürün | Evet (karar 1) | Evet | AI Asistan'dan "Meridian'da devam et" (karar 1) | İlk öneri (ChatGPT): masaüstünde Y; solda çalışma alanları ve sayfa ağacı, ortada içerik, sağda isteğe bağlı kaynaklar, ilişkiler ve AI Asistan; telefonda C. Ayrıntı Meridian'ın kendi turunda | Kişisel / kurumsal sayfa (K, Companies) | — | Karar veren yönetici; bilgi çalışanı |

## 4. Ortak çubuğun zorunlu olmadığı ortamlar (ChatGPT C)

Sekiz ortak erişim bir deneyim standardıdır; her ekranda sekiz görünür düğme anlamına gelmez (Design Lab 1.2 `02`: "her işlevin her üründe sürekli görünmesi gerekmez"; kasa ve özel ortamda en az ürün kimliği, kapsam, hesap).

| Ortam | Ortak çubuk | Kalan en az erişim |
|---|---|---|
| POS kasası | Sadeleşmiş | Kasa adı, mağaza ve kasa kapsamı, kasiyer ve vardiya (K, DS 02) |
| Üretim istasyonu, atölye | Sadeleşmiş | İstasyon adı, kapsam, giriş yapan kişi (K, DS 02) |
| Self servis kiosk | Sadeleşmiş (Ö) | Ö |
| B2B bayi portalı, E-Ticaret vitrini, C2C pazarı, LMS dış akademi, yayımlanan site | Yok; işletmenin kimliği (K, DS 03) | Portalın kendi oturumu |
| Dış teknisyen ve dış katılımcı ekranı | Yok (Ö) | Kendi atamaları (karar 5 ile) |
| Giriş ve hesap kurtarma | Yok (K, DS 04) | — |
| Rebirth Status | Yok (karar 6) | — |

## 5. Ticari Çekirdek kayıt ekranları (ChatGPT D)

Haritanın en kritik konusu. **Tek kayıt, ortak bileşen, bağlama göre görünüm:** açan uygulama başlangıç görünümünü seçer, yetkili kullanıcı öteki bölümlere sekmeyle geçer. Üç sınır: başlangıç görünümü yetki mekanizması değildir; yetkisiz alan yüklenmez; uygulamaya özgü verinin sahipliği o uygulamada kalır (kurallar K1–K2).

**Ürün kartının başlangıç görünümleri** (ChatGPT):

| Açan uygulama | Başlangıç görünümü |
|---|---|
| ERP | Ürün bilgileri ve ticari özellikler |
| CMS | Web sunumu, açıklama, görseller |
| Orbit | Yayın noktaları ve eşitleme |
| MRP | Üretim bilgileri ve reçeteler (reçetenin sahibi MRP) |
| POS | Satış bilgileri ve barkod; kasada hızlı özet |
| B2B | Bayi görünürlüğü ve ticari sunum |

| Ortak kayıt | Kanonik ekran (sahip) | Açan uygulamalar | Açılışta görünen | İlke |
|---|---|---|---|---|
| Ürün kartı | Ticari Çekirdek ürün kartı | ERP, CMS, Orbit, POS, B2B, E-Ticaret, MRP | Yukarıdaki tablo | CMS kullanıcısı ERP menülerini görmez (ChatGPT D) |
| Cari hesap | Ticari Çekirdek cari kartı | ERP, CRM, Destek Masası, B2B, POS (alıcı) | ERP'de risk ve açık kalem; CRM'de fırsatlar; Destek'te talepler | Talep açmak cari oluşturmaz (K) |
| Fiyat listesi | Ticari Çekirdek | ERP, Orbit, B2B, CMS | Açanın noktasına süzülmüş satırlar | Fiyat yalnız fiyat listesi ve onay eşiğinden geçer (K) |
| Stok ve tahsis | Ticari Çekirdek | ERP, Orbit, POS, E-Ticaret, MRP | Açanın noktasının kullanılabilir miktarı ve tahsisi | Stok tahsisi çekirdekte, Orbit arayüz (K) |
| Teklif | Ticari Çekirdek | ERP, CRM, CMS (teklif isteği) | CRM'de fırsat bağı | Teklif belgesi tek; CRM bağlar (K) |
| Sipariş | Ticari Çekirdek | ERP, B2B, E-Ticaret, POS, Orbit, Lojistik, MRP | Açanın aşaması: Lojistik'te koliler, MRP'de üretim durumu | Siparişin tek kaydı çekirdekte (K) |
| **Kişi ve Kuruluş kartı** | Kişi ve Kuruluş (sahipliği Ticari Çekirdek'ten ayrı, K) | CRM, Destek Masası, AI Contacts, HR, B2B, Servis Yönetimi | CRM'de karar masasındaki rol; Destek'te talepler; HR'de çalışan bağı (yetkiye göre) | Karttan ticari hesaba (cari) geçiş ayrıca gösterilir; her kişi cari değildir (K, ChatGPT) |

Kartın üst çubuğu açan uygulamanınkidir; "Bu kaydı ERP'de aç" yalnız ERP yetkisi olana görünür (Ö). ERP'si olmayan kullanıcı aynı kaydı ortak ekranda açar (kurallar K8).

## 6. Açık kalanlar

Bu belgenin açık soruları kapandı: canlı Lisans Merkezi okundu (12 §11.2) · AI Identity ve AI Mail incelendi (11) · POS müdürü tek yüzey, telefonda Cep (08 §3.2) · Tezgâh Hub'da kutucuk değil (P6) · ERP her profilde Tezgâh (T3) · Arapça ikinci aşama (T4). Telefonda tek Rebirth uygulaması kararlaştı (15 §4). Kalan **B** hücreleri donanım kararını bekler; toplu liste [13 §7](13-capraz-denetim.md)'dedir.
