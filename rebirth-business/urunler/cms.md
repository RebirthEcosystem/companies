# Rebirth CMS

**Tasarım değişir. İçerik kalır. Kontrol sizde.**

23 Aralık 2026 · [Rebirth Business](../README.md) · [Tasarım paketi](#tasarim) · [Ürün vitrini](#vitrin) · [Formlar](#formlar) · [Yayın](#yayin) · [Site taşıma](#tasima)

Rebirth CMS ile şirketinizin markalarına ait web sitelerini tek yerden yönetirsiniz. Sade başlangıç temasıyla hemen içerik girebilir, markanıza özel tasarımı bir tasarımcıya veya dilediğiniz yapay zekâya hazırlatabilirsiniz. Tasarımı yıllar sonra yenilediğinizde ürünlerinizi, yazılarınızı ve çevirilerinizi yeniden girmeniz gerekmez. Ürün sergilemeyen bir site de Rebirth ortamında çalışır. [Tekil CMS paketi](../platform/lisans-sistemi.md) ile ayrıca ERP edisyonu veya Orbit almadan sitenizi açabilirsiniz.

*Örneklerdeki Kuzey Güç markası, ürünler, adresler ve kontrol sonuçları temsilidir.*

## İlk sayfayı tasarım bitmeden nasıl hazırlarım?

Kuzey Güç yeni jeneratör serisini tanıtacak. Site ağacında **Ürünler**, **Referanslar**, **Servis** ve **İletişim** sayfalarını açın. Başlangıç temasında ilk ürününüzü, teknik föyünü ve teklif formunu ziyaretçinin göreceği şekilde önizleyin. Tasarım hazır olduğunda aynı içerikleri yeni sayfa düzeninde kontrol edin.

<img src="gorseller/cms-editor.svg" width="920" alt="Kuzey Güç site ağacında ana sayfa seçili. Editör bölümleri sıralarken ziyaretçi önizlemesinde jeneratör ve teklif düğmesi görünüyor.">

Bir referans projesi için **proje adı, sektör, kurulu güç ve fotoğraflar** alanlarını bir kez tanımlarsınız. Editör yeni projelerde bu alanları doldurur. Sayfa tasarımının izin verdiği bölümleri ekler, sıralar veya gizler. Menüleri, blog yazılarını, arama motorları için sayfa başlıklarını ve açıklamalarını aynı yerde düzenlersiniz.

Bir kampanya için tanıtım alanını belirli tarihlerde gösterin. Yayınladığınız yazıların yorumlarını inceleyin, sosyal ağ bağlantılarını ve sözleşme metinlerinin sürümlerini yönetin. Üst bilgi, alt bilgi ve duyuru şeridi gibi **ortak bölümleri** bir kez düzenlersiniz; hangi sayfaların etkileneceğini yayımdan önce görürsünüz. Yazıları kategori ve etiketlerle gruplarsınız. Temel ziyaret istatistiklerini sitenizin ölçüm ve izin ayarlarına göre izleyin.

Her site bir [Satış ve Yayın Noktası](../platform/satis-ve-yayin-noktalari.md) olarak tek şirkete bağlıdır. Bir şirkete birden çok marka ve site ekleyebilirsiniz. [Yönetim Merkezi’nde](yonetim.md) bir editöre yalnızca Kuzey Güç sitesinde içerik düzenleme yetkisi verebilirsiniz. Bu yetki diğer markanın taslaklarını, form yanıtlarını veya yayın yetkisini açmaz.

<a id="tasarim"></a>

## Tasarımcıya veya yapay zekâya ne gönderirim?

**Tasarım paketi oluştur** ile logonuzu, renklerinizi, yazı tiplerinizi, iletişim dilinizi ve site haritanızı bir araya getirirsiniz. Paketteki tasarım sözleşmesi, sayfaların hangi verileri kullandığını ve editörün hangi alanları değiştirebilmesi gerektiğini açıklar.

[Rebirth AI](../platform/rebirth-ai.md) izin verdiğiniz şirket ve ürün bilgilerinden ilk site taslağını hazırlayabilir. Kaynağı eksik bir sertifika iddiası incelemeye ayrılır. Başka bir araçla çalışmak isterseniz hazırlanan talimatı kopyalayın veya paketi ZIP olarak tasarımcınıza verin. Paketi dışarı çıkarmadan önce seçtiğiniz marka varlıklarını ve örnek verileri görürsünüz. Müşteri kayıtları, şirket içi ticari veriler ve gizli anahtarlar pakete girmez.

<img src="gorseller/cms-paket.svg" width="920" alt="Marka bilgileri ve içerik alanlarından tasarım paketi hazırlanır. Gelen tasarımda sabit yazılmış servis telefonu bulunur ve düzeltme talimatı üretilir.">

Gelen tasarımda servis telefonu doğrudan sayfaya yazılmışsa CMS bu alanın yönetim ekranından değiştirilemeyeceğini gösterir. **Düzeltme talimatı oluştur** ile tasarımcıdan telefonun site ayarına bağlanmasını isteyin. Düzeltilen paketi aynı kontrollerden geçirip canlı siteyi etkilemeden önizleyin.

## Özel bir hesaplayıcıyı kim güncelleyecek?

Kuzey Güç’ün tasarımcısı bir jeneratör güç hesaplayıcısı hazırladı. Hesaplama mantığını ve etkileşimi tasarımcı belirler. Bileşenle birlikte gelen ayar şeması, CMS’in cihaz listesi, başlık ve önerilecek ürünler için düzenleme alanları oluşturmasını sağlar. Yeni bir cihaz eklerken kod değiştirmeniz gerekmez.

<img src="gorseller/cms-bilesen.svg" width="920" alt="Hesaplayıcının cihaz listesi ve ürün seçimi CMS’te düzenleniyor. Ziyaretçi yalnızca izin verilen seçenekleri görüyor.">

Bileşenin sürümünü, istediği veri alanlarını ve bağlantıları yayından önce incelersiniz. Bileşen, erişim için sizin izninizi bekler. Özel kod yalnızca yayın ortamında çalışır. Sadece onaylanmış bağlantıları ve kamuya açılmış alanları kullanabilir. Yönetim panelinde veya müşteri düğümünün iş uygulamalarında çalışmaz.

<a id="vitrin"></a>

## 180 ürüne tek tek sayfa açmam gerekir mi?

Bir ürün detay şablonu hazırlayın. Yayına aldığınız 180 modelin her biri kendi adresinde, kendi fotoğrafı, teknik özellikleri, belgeleri ve **Teklif iste** düğmesiyle görünür. Ziyaretçi KG-100 sayfasından form gönderdiğinde hangi modeli sorduğu başvuruda yer alır.

| Çalışma biçiminiz | Ürün ve site ilişkisini nereden yönetirsiniz? |
| --- | --- |
| Tekil CMS paketi | CMS içinden ortak ürün kartına ad, açıklama, fotoğraf ve isteğe bağlı fiyat girer, siteyi seçersiniz. Girdiğiniz fiyat Ticari Çekirdek’teki tek fiyat listesine yazılır ve onay eşiğinden geçer; siteye özel ikinci bir fiyat oluşmaz. Ürün tanımlama hakkı fatura kesme hakkı vermez. |
| [Rebirth ERP](erp.md#noktalar) ekranından | Yayına Hazırlık’ta seçtiğiniz ürünlerin ortak bilgileri ürün kartından gelir. Siteye özel tanıtımınızı korursunuz. |
| [Rebirth Orbit](orbit.md) bağlı | Yayın Matrisi aynı ürün–nokta kaydını kullanır. Orbit’in kategori sırasını gösterebilir veya ana sayfa için ayrı bir seçki yapabilirsiniz. |

<img src="gorseller/cms-vitrin.svg" width="920" alt="Üç modelin siteye atanma, Türkçe içerik hazırlığı ve yayın durumları ayrı. Yalnızca yayındaki model ana sayfada ziyaretçiye gösteriliyor.">

**Atama, hazırlık ve yayın ayrı adımlardır.** Bir ürünün siteye atanması onu ziyaretçilere açmaz. Hazırlık tamamlandığında yayın, tanımladığınız politikaya göre başlar. Ana sayfaya sekiz ürün seçmek ürünlerin site atamasını veya Orbit’teki kategori sırasını değiştirmez.

CMS ile fiyat gösterebilir ve teklif isteği toplayabilirsiniz. Teklif Ticari Çekirdek’te hazırlanır; tekil CMS paketiyle teklif hazırlanabilir. CMS satış yapmaz ve fatura kesmez; fatura için ERP edisyonu ya da harici ERP gerekir. Çevrimiçi satışa geçtiğinizde aynı siteye [E-Ticaret](e-ticaret.md) eklersiniz. Sayfa adresleri, içerik ve satış noktası kaydı korunur. M2 sayfasında “Teklif iste” yerine “Sepete ekle” gösterebilirsiniz. E-Ticaret sepeti ve ödemeyi yönetir, Ticari Çekirdek’ten rezervasyon ister. Sipariş, rezervasyon ve stok hareketleri Ticari Çekirdek’te kalır.

Tasarım paketi sepeti ve ödeme sayfalarını da kapsar. Tema zorunlu bilgileri veya güvenlik adımlarını kaldıramaz. Sözleşme sürümlerini CMS’te yönetirsiniz. [E-Ticaret](e-ticaret.md#fiyat) müşterinin onayladığı sürümü siparişe bağlar. CMS olmadan kurulan mağazada gereken site yönetimini E-Ticaret sağlar.

<a id="diller"></a>

## Türkçe metni değiştirince İngilizce sayfam ne olur?

Türkçe açıklamayı yenilediğinizde İngilizce açıklama **Kaynak değişti** durumuna geçer. Önceki İngilizce yayın açık kalır. Yalnızca değişen alanları süzüp kaynak metinle yan yana inceleyebilirsiniz. Yapay zekâ çevirileri siz kabul edene kadar öneri olarak kalır. Onayladığınız terimler çeviride korunur.

<img src="gorseller/cms-diller.svg" width="920" alt="KG-100 için Türkçe açıklama güncel, İngilizce kaynağı değişmiş ve Arapça çeviri öneri durumunda. Önceki İngilizce yayın korunuyor.">

Ürün adını, sayfa metnini, adresin son bölümünü, SEO açıklamasını ve görsel alternatif metnini alan bazında yönetirsiniz. Ticari Çekirdek’ten gelen temel çevirileri yeniden yazmazsınız; site için yazdığınız metin üst katman olarak saklanır. Her dil için hazırlık ve yayın zamanı ayrıdır. Türkçe, İngilizce ve sağdan sola okunan Arapça sayfalar aynı site içinde, dil yollarında veya ayrı alan adlarında sunulabilir.

<a id="formlar"></a>

## Bir ziyaretçi form gönderince kim ilgilenir?

**Form Yanıtları** içinde yalnızca yetkili olduğunuz başvuruları görür, filtreler ve yanıtlarsınız. Başvurunun durumunu CMS’te takip edebilirsiniz. Formun sitesinden şirket belli olduğu için ziyaretçiye yeniden şirket sorulmaz. Her yanıtın bir kişi kartı, görev veya satış fırsatı oluşturması gerekmez.

<img src="gorseller/cms-formlar.svg" width="920" alt="Kuzey Güç sitesinde genel soru CMS’te kalır, KG-100 teklif isteği satışa, servis arızası bağlı Destek Masası’na gider.">

- **Teklif iste** formunu satış ekibine yönlendirin. [CRM’de](crm.md#ilk-temas) ilgili ürün ve kaynak başvuruyla bir fırsat taslağı hazırlayabilirsiniz. Satış sorumlusu fırsatı kesinleştirir. Teklifi Ticari Çekirdek’te hazırlar.
- **Servis talebi** için [Destek Masası](destek-masasi.md) bağlıysa mevcut taleple eşleştirme veya yeni talep açma kuralını kullanın.
- **Genel iletişim** için yanıtı CMS’te tutup [Bildirim Merkezi](bildirim.md) üzerinden sorumluya haber verin. Birine işlem atandığında [İşlerim](../platform/islerim.md) aynı işe bağlantı verir.

E-bülten formunda kanal bazlı ticari ileti tercihlerini toplarsınız. [Kişi ve Kuruluş Hizmeti](../platform/kisi-ve-kurulus.md) bu tercihleri kaydeder. [Pazarlama ve Sadakat](pazarlama-sadakat.md#izin) ulaşılabilir kitleyi gösterir. Abonelik kaydı tek başına kampanya gönderimi başlatmaz.

Formu [ortak form yeteneğiyle](../platform/ortak-yetenekler.md#form) hazırlarsınız. Form bazında toplanacak alanları, bilgilendirme metnini, gerekli izinleri, saklama süresini ve yanıtları kimlerin görebileceğini belirleyin. [Harici sitelerin formları](entegrasyon.md#web-formlari) için şirket ve hedef uygulama bağlantı üzerinden tanımlanır.

<a id="yayin"></a>

## Fotoğrafı yenilediğimde canlı site değişir mi?

Fotoğrafın dördüncü sürümünü [ortak dosya hizmetine](../platform/dosya-hizmeti.md) eklediğinizde güncel sürümü izleyen taslak yeni görseli gösterir. Kırpımı, odak noktasını ve alternatif metni kontrol edersiniz. Ziyaretçi, yeni yayın devreye girene kadar üçüncü sürümü görür.

<img src="gorseller/cms-yayin.svg" width="920" alt="Taslak sürüm 4’ü kullanırken canlı sitede sürüm 3 kalır. Zamanlanmış yayın etkinleşince sürüm 4 gösterilir. Önceki paket korunur.">

**Yayınla** komutu, seçtiğiniz dildeki içeriği ve kullanılan medya sürümlerini bir yayın paketinde sabitler. Yetkiniz yeterliyse yayını kendiniz teyit edebilir veya şirket politikasına göre [bağımsız onaya](../platform/karar-ve-onay.md#teyit) gönderebilirsiniz. Onaylanan içeriği değiştirirseniz önceki onay yeni sürüme taşınmaz. Zamanlanmış yayında yetkiler ve koşullar yeniden kontrol edilir.

Yönetim ekranı ile ziyaretçinin gördüğü site ayrı ortamlarda çalışır. Seçtiğiniz yayın ortamına yalnızca ziyaretçiye açtığınız alanlar çıkar. Ürünün maliyeti, şirket içi notlar ve form yanıtları kamuya açık pakete girmez. Kısıtlı bağlantıda izin verilen dış yayın, internetten başvuru alma izni sağlamaz. Kapalı ağda yayın paketi dosyayla taşınır.

<a id="tasima"></a>

## Siteyi taşıdığımda eski bağlantılar ne olur?

Mevcut sitenizin sayfalarını, yazılarını, görsellerini ve adreslerini [Veri Entegrasyon Stüdyosu’nda](veri-entegrasyon-studyosu.md) eşleyin. Prova sırasında eksik görselleri, çakışan adresleri ve karşılığı bulunamayan alanları inceleyin. Aynı kalan adresleri koruyun. Kalıcı olarak değişenler için eski adresi yeni sayfaya bağlayan 301 yönlendirmelerini kontrol edin.

<img src="gorseller/cms-gecis.svg" width="920" alt="Tasarım değişikliği provasında ürünler ve yazılar eşleşiyor. Güç hesaplayıcısı uyarlama bekliyor. Eski ürün adresi yeni adrese yönlendiriliyor.">

Yıllar sonra tasarımınızı değiştirdiğinizde yeni şablonları mevcut kayıtlarınızla deneyin. Güç hesaplayıcısının yeni tasarımda karşılığı yoksa canlı site çalışmaya devam ederken bileşeni uyarlayabilirsiniz. Hazır olduğunuzda yeni tasarımı yayımlar, gerektiğinde önceki yayın paketine dönebilirsiniz.


<a id="edinim"></a>

**Nasıl edinilir?** Tekil paket olarak ya da ERP serisinin içinde edinilir; gereken Ticari Çekirdek yetenekleriyle gelir. [Edinim yolları](../platform/lisans-sistemi.md#edinim)

**Hak sona ererse.** CMS hakkı sona erdiğinde site düzenlenemez ve yeni yayın yapılamaz. Yayındaki sitenin ne kadar açık kalacağı sözleşmede belirlenir. İçerik ve sayfalar okunabilir ve dışa aktarılabilir. Genel kural [Lisans Denetimi](../platform/lisans-denetimi.md)’ndedir.

[Ürün haritası](../README.md) · [Rebirth Orbit](orbit.md) · [Rebirth AI Files](ai-files.md) · [Rebirth ERP](erp.md)
