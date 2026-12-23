# Katman 2 · Ortak hizmetler

**Teklifi ERP’de hazırlayın. Onayı, belgeyi ve teslim sonucunu aynı işin parçaları olarak izleyin.**

23 Aralık 2026 · [Rebirth Business](../README.md) · [Katman 1 · Sistem çekirdeği](cekirdek.md)

Mobilya A.Ş. satış ekibi bir otel için İngilizce teklif hazırlıyor. İstenen iskonto satış temsilcisinin sınırını aştığı için ERP onay istiyor. Satış müdürü [İşlerim](islerim.md) üzerinden teklifi inceliyor. Onay geldiğinde ERP kararı uyguluyor. Temsilci belgeyi önizliyor, alıcıyı doğruluyor ve gönderimi başlatıyor.

<img src="gorseller/hizmetler-haritasi.svg" width="760" alt="ERP iskonto kararını uygular. Otomasyon hizmeti onayı izler ve Bildirim Merkezi müdüre haber verir. Çıktı Merkezi ve Yerelleştirme teklifi hazırlar. Ortak dosya hizmeti dosyayı saklar, İletişim Merkezi yetkili gönderimi yapar. Denetim bu adımları ilişkilendirir.">

Ortak hizmetler [çekirdeğin](cekirdek.md) doğruladığı yetkileri uygular. İskonto sınırını ERP belirler. Destek Masası aynı onay altyapısını kendi kurallarıyla kullanabilir. Tekil Destek Masası paketi gereken Ticari Çekirdek yeteneklerini ve kendi hizmet faturasını içerir.

## Kim, hangi koşullarda işlem yapabilir?

**Yönetim** — Şirket yapısını, üyelikleri ve erişim kurallarını uygulamalara sunar. Yöneticiler bu hizmetleri [Yönetim Merkezi](../urunler/yonetim.md) üzerinden kullanır.

**[Lisans Denetimi](lisans-denetimi.md)** — İşlem anında ticari hakkı değerlendirir. Kullanıcı yetkisi ile lisans kapasitesini ayrı açıklar.

**[Yapılandırma](yapilandirma.md)** — Politika ve tercihlerin kaynağını gösterir. Tanımları ve numara serilerini yönetir, değişikliklerin etkisini yayımdan önce sınar.

Yapılandırma ve [Bağlantılarım](../urunler/baglantilarim.md) teknik bir değerin tanımlı olup olmadığını gösterir. Değeri [Gizli Anahtarlar](gizli-anahtarlar.md) korur. [AI Identity](../urunler/ai-identity.md) kasalarındaki kayıtlara bu ekranlardan erişilemez.

Ayar yönetimi, etkilenen iş kayıtlarını okuma yetkisi vermez. Bir teklifin numara serisini değiştirebilen kullanıcı, fiyatları ancak ilgili belgeye erişimi varsa görür.

## Onay ve teslim nasıl izlenir?

**Otomasyon hizmeti (kural ve onay altyapısı)** — Uygulamalar, insanlar ve ajanlar aynı onay altyapısını kullanır. Hizmet, sistemin oluşturduğu onay, inceleme ve devir görevlerinde atamayı, vekâleti, süreyi ve sonucu tek kayıtta izler. [İşlerim](islerim.md), Home ve kaynak kayıt aynı kararı gösterir. İskonto sınırını ERP belirler ve kararı teklife ERP uygular.

[Teyit ve bağımsız onay](karar-ve-onay.md#teyit) ayrı değerlendirilir. Ajanın bir kişi adına başlattığı talepte hizmet, o kişiyi talep sahibi olarak dikkate alır ve bağımsız onayı başka bir yetkiliye yönlendirir.

[Rebirth Otomasyon](../urunler/otomasyon.md) ile işletmenize özel kurallar ve akışlar tasarlarsınız. Uygulamaların standart onayları için bu ürünü ayrıca satın almanız gerekmez. [Çekirdekteki zamanlayıcı ve iş kuyruğu](olay-ve-isleme-altyapisi.md) hem uygulamaların hem de özel akışların arka plan işlerini yürütür.

**[Bildirim Merkezi](../urunler/bildirim.md)** — Kime, ne zaman ve hangi kanaldan haber verileceğini belirler. Teslim sonucuna ve olayın politikasına göre izinli yedek kanalı seçer.

**[İletişim Merkezi](../urunler/iletisim.md)** — Seçilen kanalda yetkili sağlayıcıyı kullanır, teslim sonucunu Bildirim Merkezi’ne iletir. Aynı kanalda yedek sağlayıcıya geçerken [işlemin tekrar politikasını](olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır) uygular.

**[Denetim](denetim.md)** — İşlem Zinciri ile öneriyi, onayı, işlemi ve sonucu izlersiniz. Geçmişe yeni kayıt eklenir. Bütünlük kontrolü geçmişteki değişiklikleri tespit eder.

Müdüre giden onay bildirimi ile müşteriye gönderilen teklif iki ayrı iletidir. Teklifin onaylanması müşteriye gönderildiği anlamına gelmez. Teslim sonucu doğrulanana kadar gönderim ayrı izlenir.

## Belge nasıl hazırlanır ve saklanır?

**[Yerelleştirme](yerellestirme.md)** — Ekran dili ve bölge tercihlerini, şirketin ülke paketini ve alıcının belge dilini ayrı yönetir.

**[Çıktı Merkezi](../urunler/cikti.md)** — Tüm uygulamalarda belge, rapor ve etiket tasarımını, önizlemeyi, baskıyı ve PDF üretimini bir araya getirir.

**[Ortak dosya hizmeti](dosya-hizmeti.md)** — Her kurulumda bulunur, ayrı bir ürün değildir. Uygulamalar dosyayı kopyalamadan kayda bağlar. Hizmet dosya kimliğini, sürümleri, erişimi ve kullanım defterini yönetir. Uygulama, kaydın hangi dayanağı istediğini ve ne zaman kesinleşeceğini belirler. Gerekli sürüm korunamıyorsa kesinleşme durur.

[Rebirth AI Files](../urunler/ai-files.md) kişisel ve kurumsal kitaplıkları açtığınız Rebirth uygulamasıdır. Dosya Kâhyası, Dosya Soy Ağacı ve Dosya Talep Odası bu uygulamada yer alır. Ayrıca satılmaz. Destek Masası’na ek yüklerken AI Files’a geçmeniz gerekmez; [ortak seçici](dosya-hizmeti.md#yuzeyler) talebin içinde açılır.

[Çıktı Merkezi’nde](../urunler/cikti.md) tasarımcı işletmeye özel teslim formunu hazırlar. Operatör ERP kaydından çıktıyı alır. Ortak dosya hizmeti kesinleşmiş dosyayı saklar, İletişim Merkezi alıcısına ulaştırır.

[Görsel tasarımcı](../urunler/gorseller/cikti-tasarim.svg) · [Operatör ekranı](../urunler/gorseller/cikti-operator.svg) · [Çıktı geçmişi](../urunler/gorseller/cikti-gecmis.svg)

<a id="imza"></a>

### İmza ve kayıtlı elektronik posta

| İş | Nerede? |
|---|---|
| Kayıtlı elektronik posta kanalı | [İletişim Merkezi](../urunler/iletisim.md) |
| İmza, kayıtlı posta ve zaman damgası sağlayıcısının bağlantısı | [Bağlantılarım](../urunler/baglantilarim.md) |
| Sağlayıcı anahtarları ve sırları | [Gizli Anahtarlar](gizli-anahtarlar.md) |
| Belge, sürüm ve imzalı belgenin korunması | Ortak dosya hizmeti |
| İmza talebi ve imza sırası | Kaynak uygulama ile [Karar ve Onay](karar-ve-onay.md) |
| İmza, doğrulama ve zaman damgası | Ortak dosya hizmetindeki ortak belge kesinleştirme yeteneği |
| Kanıt | [Denetim](denetim.md) |

## Kayıt ve bağlantılar nasıl paylaşılır?

**[Kişi ve Kuruluş Hizmeti](kisi-ve-kurulus.md)** — Teklifin alıcısını, satış fırsatındaki muhatabı ve destek talebini açan kişiyi kuruluş ve görev geçmişiyle bağlar. Uygulamalar temel kişi kaydını bağımsız kullanır. [AI Contacts](../urunler/ai-contacts.md) her ilişkinin geçmişini kendi izinleriyle cihazınızda bir araya getirir. Kurumsal kayıtlar şirketin veri alanında kalır.

**[Entegrasyon Merkezi](../urunler/entegrasyon.md)** — Şirketin dış sistemlerle veri alışverişini yönetir ve yetkili uygulamaların aynı bağlantıyı kullanmasını sağlar. Bağlantıyı ve izinleri [Bağlantılarım](../urunler/baglantilarim.md) ekranında kurarsınız.

**[Veri Entegrasyon Stüdyosu](../urunler/veri-entegrasyon-studyosu.md)** — Dosya alanlarını yapay zekâ desteğiyle eşleştirir. Geçiş Asistanı ile kayıtları değiştirmeden aktarım provası yaparsınız.

**[Satış ve Yayın Noktaları](satis-ve-yayin-noktalari.md)** — Mağaza, site, portal ve pazaryeri mağazalarını şirket bazında tanımlar. ERP, CMS ve [Rebirth Orbit](../urunler/orbit.md) aynı kaydı kullanır.

## Bilgiyi nasıl bulur ve yorumlarsınız?

**[Raporlar ve Analiz](raporlar-ve-analiz.md)** — Uygulamaların raporlarını tek ekranda toplar. Net satışı ticari kayıtlar, izin gününü HR tanımlar; aynı ölçü her raporda aynı çıkar. ERP edisyonu gerektirmez. [Çıktı Merkezi](../urunler/cikti.md) sonucu basar, hesaplamaz.

**[Arama ve Referans](arama-ve-referans.md)** — Yetkili kayıtları, belgeleri ve komutları bulur. İlişkiler Gezgini ile kayıttan kayda geçersiniz.

**[Rebirth AI · Ortak Yapay Zekâ Hizmetleri](rebirth-ai.md)** — Model seçimini, izinli kaynakları, ajanları ve kullanım bütçelerini uygulamalara sunar. Rebirth AI Asistan ekran içinde çalışır. [Rebirth Meridian](../urunler/meridian.md) Rebirth içinde bir bilgi ve çalışma alanıdır.

<a id="takvim"></a>

## Kimin ne zaman müsait olduğu nereden bilinir?

**Ortak takvim hizmeti** her kurulumda bulunur, ayrı bir ürün değildir. [Servis Yönetimi](../urunler/servis-yonetimi.md) randevuyu, [LMS](../urunler/lms.md) oturumu, [CRM](../urunler/crm.md) görüşmeyi, [Lojistik](../urunler/lojistik.md) seferi kendi kaydında tutar ve zamanını bu hizmete bildirir. [HR](../urunler/hr.md#izin) izin ve vardiyadan yalnız müsaitliği iletir. Böylece servis planlamacısı, eğitimde olan teknisyene randevu vermez; neden dolu olduğunu ise görmez.

Bütün gününüzü [Rebirth AI Calendar](../urunler/ai-calendar.md) içinde görürsünüz. AI Files’ın ortak dosya hizmetinin uygulaması olması gibi, AI Calendar da bu hizmetin uygulamasıdır.

## Form, ödeme ve araç kaydı kimin?

Her uygulamada karşınıza çıkan işler bir kez kurulur: formlar, ödeme alma, araç ve ekipman, adres ve harita, müşteri alanı, yorumlar, ek alan ve etiket. Ayrı uygulama değildirler ve ayrıca satılmazlar. **[Ortak yetenekler](ortak-yetenekler.md)** sayfası her birinin sınırını anlatır.

<a id="zamanlanmis"></a>

## Zamanlanmış işler hangi ürünle çalışır?

| İş | Ne gerekir? |
|---|---|
| Uygulamanın kendi zamanlanmış işi: Meridian’da tekrarlanan inceleme, Pazarlama’nın hazır akışları, ayrılışta akış devri, hazır tahsilat taraması | Ortak Otomasyon hizmeti; ayrı ürün gerekmez |
| Standart onay, yönlendirme ve hatırlatma | Ortak Otomasyon hizmeti |
| Şirkete özel, birden çok uygulamayı bağlayan akış | [Rebirth Otomasyon](../urunler/otomasyon.md) |

## Sistemin bakımını kim yürütür?

**Sistem Yönetimi Hizmeti** — Yedekleme, güncelleme ve bakım işlerini yürütür. [Sistem Sağlığı](sistem-sagligi.md) sonucu izler. Düğüm yöneticisi [Rebirth Sistem Yönetim Paneli (Node Admin)](node-admin.md) üzerinden [müdahale eder](sistem-sagligi.md#kim-müdahale-eder).

[Bildirim](../urunler/bildirim.md) · [İletişim](../urunler/iletisim.md) · [Otomasyon](../urunler/otomasyon.md) · [Meridian](../urunler/meridian.md)

[Ürün haritası](../README.md)
