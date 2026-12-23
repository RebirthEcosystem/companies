# Farklı sektörlerde Rebirth

23 Aralık 2026 · [Rebirth Business](README.md) · [Örnek veri](ornek-veri.md) · [Sözlük](sozluk.md)

**Aynı ürünler farklı işlerde nasıl bir araya gelir?** Katalogdaki ürün sayfaları tek bir örnek üzerinden anlatılır: sandalye ve masa üreten Mobilya A.Ş. Bu sayfa dört farklı sektörde aynı ürünlerin hangi sırayla ve hangi sınırlarla kullanıldığını kısa senaryolarla gösterir. Ayrıntı için her satırdan ilgili ürün sayfasına geçersiniz.

*Şirketler, ürünler, kişiler ve tutarlar kurgusaldır. Ticari taahhüt değildir. Tanımları [örnek veri kartındadır](ornek-veri.md#farklı-sektörler).*

## Enerji ve teknik ekipman · Kuzey Güç Enerji A.Ş.

Kuzey Güç jeneratör ve elektrikli araç şarj ünitesi üretir. Üniteleri kurulumcu bayileri aracılığıyla otoparklara ve sitelere satar, kurulumdan sonra yıllarca servis verir.

**Üretimden sahaya.** ŞU-22 şarj ünitesi [MRP](urunler/mrp.md)’de sürümlü reçeteyle üretilir. Kart ve kasa malzemesi gecikince MRP hangi bayi siparişinin teslim tarihinin kaydığını gösterir. Üretim girişinde her üniteye seri numarası atanır.

**Bayiden siparişe.** Kurulumcu bayi Volt Kurulum, [B2B](urunler/b2b.md) portalında kendi fiyatıyla 12 ünite sipariş eder. Sipariş Ticari Çekirdek’te oluşur. Sevkte ERP her seri numarasını **kurulu cihaz** kaydına bağlar; garanti teslimle başlar.

**Arızadan servise.** Bir site yöneticisi ünitenin şarj başlatmadığını yazar. [Destek Masası](urunler/destek-masasi.md)’nda #5120 talebi açılır; temsilci seri numarasından cihazı, kurulum tarihini ve garantiyi görür. Talepten açılan SE-512 [servis iş emri](urunler/servis-yonetimi.md) yetkili servis olan Volt Kurulum’un teknisyenine gider. Değişen parça garanti kapsamındadır, müşteriye ücret yansımaz. Servis iş emrinin tamamlanması talebi kapatmaz; kapatma kararı Destek Masası’ndadır.

| İhtiyaç | Ürün |
|---|---|
| Sürümlü reçete, malzeme gecikmesinin siparişe etkisi | [MRP](urunler/mrp.md) |
| Seri numarası, kurulu cihaz, garanti başlangıcı | [ERP](urunler/erp.md#kurulu-cihaz) |
| Bayinin kendi fiyatıyla siparişi | [B2B](urunler/b2b.md) |
| Arıza talebi ve kapanış kararı | [Destek Masası](urunler/destek-masasi.md) |
| Yetkili servis ağı ve saha işi | [Servis Yönetimi](urunler/servis-yonetimi.md) |

## Gıda ve hızlı tüketim dağıtımı · Bereket Gıda Dağıtım A.Ş.

Bereket Gıda kooperatiflerden ve üreticilerden aldığı zeytinyağı, kuru meyve ve bakliyatı paketleyip iki yoldan satar: bakkal ve restoranlara toptan, kendi 14 mağazasına perakende. İzmir ve Bursa’da iki deposu vardır.

**Toptan sipariş, kısmi sevk.** Bir restoran zinciri 400 koli ister. İzmir deposunda 250 koli hazırdır, kalanı Bursa’dan gelecektir. Sipariş Ticari Çekirdek’te tek kayıttır; ERP iki depodan iki ayrı sevkiyat açar, her sevkin faturası ayrı kesilir. Lot numarası her sevkte izlenir; bir üretici partisiyle ilgili soru gelirse hangi müşteriye gittiği bulunur.

**Ödeme sözü ve tahsilat.** Restoran zincirinin muhasebecisi e-postayla “Ayın 20’sinde ödüyoruz” yazar. AI Mail bu sözü fark eder ve cari karta aday olarak önerir; söz yetkili kişi onaylayınca carideki tek kayıt olur. Ödeme yarım gelirse sözün kalanı açık kalır. Hazır tahsilat taraması yalnız bu kaydı okur.

**Mağazalar ve çevrimiçi satış.** On dört mağazada [POS](urunler/pos.md) çalışır; her mağaza [Satış ve Yayın Noktaları](platform/satis-ve-yayin-noktalari.md)’nda tek bir noktadır. [Orbit](urunler/orbit.md) kendi sitesine ve iki pazaryeri mağazasına ne kadar ürün açılacağını depodan tahsis eder. Bir mağazanın bağlantısı kesilirse kasa nakit ve kart satışına devam eder; belge yolu olmayan satış türü kapanır.

| İhtiyaç | Ürün |
|---|---|
| Çok depo, kısmi sevk, lot izleme | [ERP](urunler/erp.md) |
| Bakkal ve restoranlara toptan sipariş | [B2B](urunler/b2b.md) |
| Ödeme sözünün yazışmadan cariye gelmesi | [AI Mail](urunler/ai-mail.md), [ERP](urunler/erp.md#08--bayi-ödeme-yaptığını-söylüyor-para-geldi-mi) |
| Mağaza kasası ve kesinti davranışı | [POS](urunler/pos.md) |
| Site ve pazaryerlerine stok tahsisi, mutabakat | [Orbit](urunler/orbit.md) |

## İthalat, dağıtım ve çok noktalı e-ticaret · Liman Dış Ticaret A.Ş.

Liman Dış Ticaret Uzak Doğu’dan küçük ev aletleri ithal eder, kendi markasıyla sitede ve pazaryerlerinde satar. Muhasebesini ve faturasını yıllardır kullandığı başka bir ERP’de tutar; Rebirth’e satış noktalarını ve ekibin günlük işini taşır.

**Harici ERP ile.** [Bağlantılarım](urunler/baglantilarim.md)’da bağlantıyı kurar, [Entegrasyon Merkezi](urunler/entegrasyon.md)’nde varsayılan kaynak sistem ayarını kabul eder: sipariş ve satış noktası kaydı Rebirth’te, fatura, e-belge ve stok düşümü kendi ERP’sinde. Ürün kodları ve fiyatlar eşlenir; iki sistem çelişirse yetkili kişi farkı inceler. Rebirth uygulamaları harici ERP’nin veri yapısını bilmez.

**Tedarikçi takibi.** Tedarikçi proforma faturayı ve yükleme tarihini e-postayla gönderir. [AI Mail](urunler/ai-mail.md)’de yükleme belgesi için bir beklenti tanımlanır; belge tarihinde gelmezse hatırlatma düşer. Döviz cinsinden fiyat listesi eki [Veri Entegrasyon Stüdyosu](urunler/veri-entegrasyon-studyosu.md)’nda para birimiyle birlikte eşlenir. Ürünlerin dolar fiyatı korunur; Türk lirası satışta belge kuru ve kur politikası [ERP](urunler/erp.md#doviz)’de anlatıldığı gibi uygulanır.

**Satış noktaları ve kota.** 600 adetlik blender stoğunun 200’ü kendi sitesine, 300’ü iki pazaryeri mağazasına, 100’ü yedeğe ayrılır. Sitedeki satış kotası yayın ortamında durur: sepetteki rezervasyon kotadan anında düşer, düğüm siparişi çektikçe Ticari Çekirdek’teki rezervasyona dönüşür. Vitrin [CMS](urunler/cms.md)’te Türkçe ve İngilizce hazırlanır; ürünün temel çevirisi Ticari Çekirdek’teki ürün kartındadır, CMS yalnız sitedeki metni ekler.

| İhtiyaç | Ürün |
|---|---|
| Harici ERP ile belge türü bazında kaynak sistem | [Entegrasyon Merkezi](urunler/entegrasyon.md) |
| Dövizli fiyat listesinin eşlenmesi | [Veri Entegrasyon Stüdyosu](urunler/veri-entegrasyon-studyosu.md) |
| Tedarikçiden beklenen belge | [AI Mail](urunler/ai-mail.md#beklediğiniz-ileti-gelmediğinde) |
| Site ve pazaryeri kotası, mutabakat | [Orbit](urunler/orbit.md), [E-Ticaret](urunler/e-ticaret.md#stok) |
| Çok dilli vitrin | [CMS](urunler/cms.md) |

## İnşaat, taahhüt ve mühendislik · Doruk Mühendislik ve Taahhüt A.Ş.

Doruk Mühendislik bir hastane ek binasının mekanik ve elektrik işlerini üstlenmiştir. İşi üç ekip yürütür: tasarım, mekanik montaj, elektrik montaj.

**Üç operasyonel proje, bir finansal proje.** Her ekip kendi [WORK](urunler/work.md) projesinde görevleri, toplantı sözlerini ve teslimleri izler. Üçünün geliri, maliyeti ve bütçesi ERP’de tek bir **finansal projede** toplanır. Ekip içi koordinasyon toplantısı gibi finansal karşılığı olmayan bir WORK projesi de açılabilir. Rebirth ayrı bir hakediş hesabı tutmaz; müşteriye kesilecek faturayı ERP düzenler.

**Tedarik ve onay.** Mekanik ekip 18 klima santrali için ST-3104 satın alma talebi açar. Talep şirketin onay eşiğini aştığı için [Karar ve Onay](platform/karar-ve-onay.md)’da proje müdürüne gider; talebi açan kişi kendi talebini onaylayamaz. Tedarikçi fiyatı değiştirirse eski onay yeni sürüme taşınmaz. Onaylanan talepten SA-3104 satın alma siparişi oluşur.

**Dış katılımcılar ve belgeler.** Mimarlık ofisinin çalışanı [dış taraf erişimiyle](urunler/yonetim.md#dis-taraf) yalnız kendisine açılan görevleri ve çizimleri görür. Revize çizim [ortak dosya hizmetinde](platform/dosya-hizmeti.md) sürümlenir; göreve bağlı eski sürüm korunur ve WORK görevi “dayanağı değişti” uyarısı verir.

**Kararın izi.** Santral markasını değiştirme kararı [Meridian](urunler/meridian.md)’da alınır: maliyet, teslim süresi ve enerji tüketimi seçenekleri uzman ajanlarla karşılaştırılır, karar gerekçesiyle saklanır ve WORK görevine aktarılır. Üç ay sonra gerçekleşen maliyet aynı karar sayfasına geri bağlanır.

| İhtiyaç | Ürün |
|---|---|
| Ekip projeleri, görevler, toplantı sözleri | [WORK](urunler/work.md) |
| Gelir, maliyet ve bütçenin tek finansal projede toplanması | [ERP](urunler/erp.md#proje) |
| Satın alma talebi, onay eşiği, sürüme bağlı onay | [Karar ve Onay](platform/karar-ve-onay.md) |
| Mimar ve alt yüklenicinin sınırlı erişimi | [Yönetim Merkezi](urunler/yonetim.md#dis-taraf) |
| Çizim sürümleri | [Ortak dosya hizmeti](platform/dosya-hizmeti.md) |
| Kararın gerekçesi ve sonucu | [Meridian](urunler/meridian.md) |

[Ürün haritası](README.md#ürün-haritası) · [Örnek veri](ornek-veri.md)
