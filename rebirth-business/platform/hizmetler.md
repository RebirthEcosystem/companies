# Merkezi hizmetler

20 Aralık 2026 · [Rebirth Business](../README.md)

Ortak hizmetler [çekirdeğin](cekirdek.md) doğruladığı yetkileri uygular. Uygulama kendi iş kuralını belirler. Örneğin ERP iskonto sınırını tanımlar, ortak onay altyapısı kararı izler, sonucu teklife ERP uygular.

**[Drive](../urunler/ai-drive.md)** — Rebirth uygulamalarının dosyaları referansla bağlamak, sürümleri ve erişimi yönetmek için kullandığı ortak hizmettir.

**[Çıktı Merkezi](../urunler/cikti.md)** — Tüm uygulamalarda belge, rapor ve etiket tasarımını, önizlemeyi, baskıyı ve PDF üretimini bir araya getirir.

**Yönetim** — Şirket yapısını, üyelikleri ve erişim kurallarını uygulamalara sunar. Yöneticiler bu hizmetleri [Yönetim Merkezi](../urunler/yonetim.md) üzerinden kullanır.

**[Yapılandırma](yapilandirma.md)** — Politika ve tercihlerin kaynağını gösterir. Tanımları ve numara serilerini yönetir, değişikliklerin etkisini yayımdan önce sınar.

Yapılandırma ve [Bağlantılarım](../urunler/baglantilarim.md) teknik bir değerin tanımlı olup olmadığını gösterir. Değeri [Gizli Anahtarlar](gizli-anahtarlar.md) korur. [AI Identity](../urunler/ai-identity.md) kasalarındaki kayıtlara bu ekranlardan erişilemez.

**Otomasyon hizmeti (kural ve onay altyapısı)** — Uygulamalar, insanlar ve ajanlar aynı onay altyapısını kullanır. Hizmet, sistemin oluşturduğu onay, inceleme ve devir görevlerinde atamayı, vekâleti, süreyi ve sonucu tek kayıtta izler. [İşlerim](deneyim.md#size-atanan-işler), Home ve Tezgâh aynı kararı gösterir. İskonto sınırını ERP belirler ve kararı teklife ERP uygular.

[Rebirth Otomasyon](../urunler/otomasyon.md) ile işletmenize özel kurallar ve akışlar tasarlarsınız. Uygulamaların standart onayları için bu ürünü ayrıca satın almanız gerekmez. [Çekirdekteki zamanlayıcı ve iş kuyruğu](olay-ve-isleme-altyapisi.md) hem uygulamaların hem de özel akışların arka plan işlerini yürütür.

**[Bildirim Merkezi](../urunler/bildirim.md)** — Kime, ne zaman ve hangi kanaldan haber verileceğini belirler. Teslim sonucuna ve olayın politikasına göre izinli yedek kanalı seçer.

**[İletişim Merkezi](../urunler/iletisim.md)** — Seçilen kanalda yetkili sağlayıcıyı kullanır, teslim sonucunu Bildirim Merkezi’ne iletir. Aynı kanalda yedek sağlayıcıya geçerken [işlemin tekrar politikasını](olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır) uygular.

**[Entegrasyon Merkezi](../urunler/entegrasyon.md)** — Dış sistemlerle şirket bazında bağlantı kurar ve yetkili uygulamaların aynı bağlantıyı kullanmasını sağlar. İzinleri [Bağlantılarım](../urunler/baglantilarim.md) ekranından yönetirsiniz.

**[Veri Entegrasyon Stüdyosu](../urunler/veri-entegrasyon-studyosu.md)** — Dosya alanlarını yapay zekâ desteğiyle eşleştirir. Geçiş Asistanı ile kayıtları değiştirmeden aktarım provası yaparsınız.

**[Ticari Kanal Kayıtları](ticari-kanal-kayitlari.md)** — Her mağaza, site ve pazaryerini bir şirkete bağlar. CMS ve [Rebirth Kanallar](../urunler/kanallar.md) aynı kaydı kullanır.

**[Arama ve Referans](arama-ve-referans.md)** — Yetkili kayıtları, belgeleri ve komutları bulur. İlişkiler Gezgini ile kayıttan kayda geçersiniz.

**[Yerelleştirme](yerellestirme.md)** — Ekran dili ve bölge tercihlerini, şirketin ülke paketini ve alıcının belge dilini ayrı yönetir.

**[Rebirth AI · Ortak Yapay Zekâ Hizmetleri](rebirth-ai.md)** — Model seçimini, izinli kaynakları, ajanları ve kullanım bütçelerini uygulamalara sunar. Rebirth AI Asistan ekran içinde çalışır. [Rebirth Meridian](../urunler/meridian.md) bağımsız bir bilgi ve çalışma alanıdır.

**[Denetim](denetim.md)** — İşlem Zinciri ile öneriyi, onayı, işlemi ve sonucu izlersiniz. Geçmişe yeni kayıt eklenir. Bütünlük kontrolü geçmişteki değişiklikleri tespit eder.

**Sistem Yönetimi Hizmeti** — Yedekleme, güncelleme ve bakım işlerini yürütür. [Sistem Sağlığı](sistem-sagligi.md) sonucu izler. Düğüm yöneticisi [Rebirth Sistem Yönetim Paneli (Node Admin)](node-admin.md) üzerinden [müdahale eder](sistem-sagligi.md#kim-müdahale-eder).

**[Lisans Denetimi](lisans-denetimi.md)** — İşlem anında ticari hakkı değerlendirir. Kullanıcı yetkisi ile lisans kapasitesini ayrı açıklar.

[Ürün haritası](../README.md)

## Bir kez tasarlayın, binlerce kez kullanın

[Çıktı Merkezi’nde](../urunler/cikti.md) tasarımcı işletmeye özel teslim formunu hazırlar. Operatör ERP kaydından çıktıyı alır. Drive kesinleşmiş dosyayı saklar, İletişim Merkezi alıcısına ulaştırır.

[Görsel tasarımcı](../urunler/gorseller/cikti-tasarim.svg) · [Operatör ekranı](../urunler/gorseller/cikti-operator.svg) · [Çıktı geçmişi](../urunler/gorseller/cikti-gecmis.svg)

[Bildirim](../urunler/bildirim.md) · [İletişim](../urunler/iletisim.md) · [Otomasyon](../urunler/otomasyon.md) · [Meridian](../urunler/meridian.md)
