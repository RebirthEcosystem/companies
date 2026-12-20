# Merkezi hizmetler

20 Aralık 2026 · Kısa tanıtımdan

**[Drive](../urunler/ai-drive.md)** — Rebirth uygulamalarının dosyaları referansla bağlamak, sürümleri ve erişimi yönetmek için kullandığı ortak hizmettir.

**[Çıktı Merkezi](../urunler/cikti.md)** — Tüm uygulamalarda belge, rapor ve etiket tasarımını, önizlemeyi, baskıyı ve PDF üretimini bir araya getirir.

**Yönetim** — Şirket yapısını, üyelikleri ve erişim kurallarını uygulamalara sunar. Yöneticiler bu hizmetleri [Yönetim Merkezi](../urunler/yonetim.md) üzerinden kullanır.

**Yapılandırma** — Numara serileri, tanım tabloları, parametreler ve politikaları tutar.

Yapılandırma ve [Bağlantılarım](../urunler/baglantilarim.md) teknik bir değerin tanımlı olup olmadığını gösterir. Değeri [Gizli Anahtarlar](gizli-anahtarlar.md) korur. [AI Identity](../urunler/ai-identity.md) kasalarındaki kayıtlara bu ekranlardan erişilemez.

**Otomasyon hizmeti (kural ve onay altyapısı)** — Uygulamalar, insanlar ve ajanlar aynı onay altyapısını kullanır. Hizmet, sistemin oluşturduğu onay, inceleme ve devir görevlerinde atamayı, vekâleti, süreyi ve sonucu tek kayıtta izler. [İşlerim](deneyim.md#size-atanan-işler), Home ve Tezgâh aynı kararı gösterir. İskonto sınırını ERP belirler ve kararı teklife ERP uygular.

[Rebirth Otomasyon](../urunler/otomasyon.md) ile işletmenize özel kurallar ve akışlar tasarlarsınız. Uygulamaların standart onayları için bu ürünü ayrıca satın almanız gerekmez. [Çekirdekteki zamanlayıcı ve iş kuyruğu](olay-ve-isleme-altyapisi.md) hem uygulamaların hem de özel akışların arka plan işlerini yürütür.

**[Bildirim Merkezi](../urunler/bildirim.md)** — Kime, ne zaman ve hangi kanaldan haber verileceğini belirler. Teslim sonucuna ve olayın politikasına göre izinli yedek kanalı seçer.

**[İletişim Merkezi](../urunler/iletisim.md)** — Seçilen kanalda yetkili sağlayıcıyı kullanır, teslim sonucunu Bildirim Merkezi’ne iletir. Aynı kanalda yedek sağlayıcıya geçerken [işlemin tekrar politikasını](olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır) uygular.

**[Entegrasyon Merkezi](../urunler/entegrasyon.md)** — Dış sistemlerle şirket bazında bağlantı kurar ve yetkili uygulamaların aynı bağlantıyı kullanmasını sağlar. İzinleri [Bağlantılarım](../urunler/baglantilarim.md) ekranından yönetirsiniz.

**[Veri Entegrasyon Stüdyosu](../urunler/veri-entegrasyon-studyosu.md)** — Dosya alanlarını yapay zekâ desteğiyle eşleştirir. Geçiş Asistanı ile kayıtları değiştirmeden aktarım provası yaparsınız.

**Kanal kayıtları** — Hangi şirkete ait hangi mağaza, site, portal ve pazaryeri olduğunu tutan, Kanallar uygulamasının ve CMS gibi diğer uygulamaların ortak kullandığı listedir.

**Arama ve referans** — Yetki kapsamında bütün kayıtlarda arama ve kayıtlar arası bağlantıyı sağlar.

**Yerelleştirme** — Dil çevirisi ile tarih, para ve birim biçimlerini yönetir.

**Rebirth Meridian (yapay zekâ katmanı)** — Uygulamalardaki insanları, belgeleri, iletişimleri, ticari kayıtları ve kararları birbirine bağlayarak anlamlandıran ortak yapay zekâ katmanıdır. Kullanıcının yetkileri ve çalışma bağlamı içinde farklı uygulamalardan bilgi toplar, sonucun kaynaklarını gösterir, analiz ve öneri üretir. Uzman ajanlar aracılığıyla, kullanıcının tanımladığı yetkiler ve özerklik sınırları içinde işlem yapar; insan onayı gerektiren işlemleri yapmadan önce kullanıcıya sunar. Rebirth'ün kendi yapay zekâsı ile ChatGPT ve Claude gibi dış yapay zekâlar bu katmanda kontrollü ve çift yönlü çalışır. Örnek: "Satışlar arttığı halde neden nakit sıkıntısı yaşıyoruz?" sorusuna satış, tahsilat, vade, satın alma, stok ve ilgili yazışmalardan cevap verir. Ardından "Geciken tahsilatları riske göre sırala, temsilcilere görev aç, müşterilere e-posta taslağı hazırla, göndermeden bana göster" isteğini yerine getirir. Ayrı bir ürün değildir; ERP ile paralel geliştirilir.

**Denetim** — Kimin neyi ne zaman yaptığını değiştirilemez biçimde kaydeder.

**Sistem Yönetimi Hizmeti** — Yedekleme, güncelleme ve bakım işlerini yürütür. [Sistem Sağlığı](sistem-sagligi.md) sonucu izler. Düğüm yöneticisi [Rebirth Sistem Yönetim Paneli (Node Admin)](node-admin.md) üzerinden [müdahale eder](sistem-sagligi.md#kim-müdahale-eder).

**Lisans denetimi** — Uygulama çalışırken kullanıcının o işlem için hakkı olup olmadığını kontrol eder.

[Ürün haritası](../README.md)

## Bir kez tasarlayın, binlerce kez kullanın

[Çıktı Merkezi’nde](../urunler/cikti.md) tasarımcı işletmeye özel teslim formunu hazırlar. Operatör ERP kaydından çıktıyı alır. Drive kesinleşmiş dosyayı saklar, İletişim Merkezi alıcısına ulaştırır.

[Görsel tasarımcı](../urunler/gorseller/cikti-tasarim.svg) · [Operatör ekranı](../urunler/gorseller/cikti-operator.svg) · [Çıktı geçmişi](../urunler/gorseller/cikti-gecmis.svg)

[Bildirim](../urunler/bildirim.md) · [İletişim](../urunler/iletisim.md) · [Otomasyon](../urunler/otomasyon.md) · [Meridian](../urunler/meridian.md)
