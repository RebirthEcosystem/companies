# Rebirth Business kataloğunda çalışan ajanlar için rehber

21 Aralık 2026 · [Katalog dizini](README.md) · [Ürün tanıtımından brief’e](rehber.md) · [Sözlük](sozluk.md) · [Örnek veri](ornek-veri.md)

**Companies, Rebirth’ün ne olduğunu ve ürünlerini nasıl tasarladığımızı hatırlamak ve anlatmak için var. Atlas’ın yerini almaz.** Burada önceliğimiz her gün en son geliştirmeyi yansıtmak değil, Rebirth’ü doğru tarif etmektir.

## Bu depoyu neden açtık?

Bir ürünü aylarca konuşup adını, amacını, diğer ürünlerle ilişkisini ve en değerli kullanım örneklerini birlikte geliştiriyoruz. Zaman geçince bu kararlar farklı sohbetlere, görsellere ve teknik belgelere dağılıyor. Yeni bir asistanın belleğinde kalan tek bir örnek, ürünün tamamı sanılabiliyor.

Aylar sonra “Meridian’ı nasıl düşünmüştük?” diye sorduğumuzda eski sohbetleri baştan taramak zorunda kalmayalım. [Meridian sayfasını](urunler/meridian.md) açıp ürünü bir başkasına anlatabilelim. Aynı sayfayı bir araştırmacıya verdiğimizde de hangi kullanıcı deneyimini araştırmasını istediğimizi anlayabilsin.

Bu nedenle geçmiş konuşmalar araştırma kaynağımızdır. Kataloğa fikrin nasıl doğduğunun hikâyesini değil, birlikte olgunlaştırdığımız ve ürün sahibinin onayladığı son hâlini yazarız.

## Hangi soru için nereye bakılır?

| Soru | Başlangıç noktası |
|---|---|
| Rebirth nedir? Bu ürün kimin hangi işini çözer? Diğer ürünlerle nasıl çalışır? | Companies’teki [genel tanıtım](README.md), [ürünler](urunler/) ve [platform](platform/) sayfaları |
| Bu deneyimi neden böyle tasarladık? Sonradan hangi fikri değiştirdik? | Ürün sahibinin açıklamaları, eski sohbetler, paylaşılan Markdown dosyaları ve karar kayıtları |
| Bugün ne geliştirildi, ne doğrulandı, hangi karar hâlâ açık? | Atlas’taki ilgili kayıtlar ve dayandıkları Engineering, Design Lab, uygulama ve kabul kanıtları |
| Bu fikirden nasıl geliştirme işi çıkarılır? | Companies’teki ürün tanımını girdi olarak al, güncel Atlas ve Engineering kayıtlarıyla karşılaştır, [brief rehberini](rehber.md) kullan. |

**Katalogda ürün çalışıyormuş gibi anlatılır.** Bu yazım tercihi hedeflenen deneyimi somutlaştırır. Bir cümlenin geniş zamanda yazılması özelliğin bugün üretimde olduğunu, testten geçtiğini, satışa açıldığını veya belirli bir lisans paketine dahil olduğunu kanıtlamaz. Güncel teslim durumu sorulduğunda ilgili kanıtları kontrol et.

## Şimdi nasıl çalışıyoruz?

İlk turda Rebirth Business’ı her ürünü ve platform konusunu ayrı ayrı ele alarak toparlıyoruz. Yeni bir sohbete geçtiğinde aşağıdaki sırayı izle.

1. **Önce mevcut sayfayı ve komşu ürünleri oku.** Ürünün ekosistemdeki yerini, daha önce onaylanmış ayrımları ve kullanılan örnekleri anla. Son istekte hangi aşamada kalındığını kontrol et.
2. **Fikrin izini sür.** Erişebildiğin belleği, ilgili sohbet geçmişlerini ve proje kayıtlarını tara. İlk fikri bulunca durma. İlgili konuşmayı baştan sona incele, sonraki düzeltmeleri ve vazgeçilen seçenekleri ayır. Eksikleri paylaşılan MD dosyaları, özetler, notlar ve görsel kaynaklarıyla tamamla. Erişemediğin kaynağı okumuş gibi davranma.
3. **Son olarak güncel Atlas’la karşılaştır.** Ürün orada gelişmiş de olabilir, ilk amacından uzaklaşmış da olabilir. Eski bir örneği, yeni bir prototipi veya bir asistanın önerisini tek başına kesin karar sayma. Claude, GPT ve diğer asistanların değerlendirmelerini aynı ölçütlerle incele. İtirazı kaynakla doğrula, haklıysa al, katılmıyorsan nedenini açıkla.
4. **Yazmadan önce tek paragrafta mutabakat sağla.** Ürünün özünü, bulduğun sapmaları ve sonucu değiştirecek soruları ürün sahibine anlat. Netleşmeyen noktaları açıkça **belirsiz** diye işaretle. Ürün sahibi “Evet, doğru şeyi bulmuşuz” anlamında açık onay vermeden katalog metnini hazırlama ve GitHub’a yazma. Aynı kapsam için verilmiş açık onayı tekrar isteme.
5. **Onaydan sonra Companies’e işle.** Metni ve SVG’leri birlikte hazırla. İlgili sayfaları, bağlantıları ve görselleri tutarlılık açısından kontrol et. Görselleri görüntüle, bağlantıları denetle ve yayımlanan değişiklikleri doğrula. Tamamlananlarla açık kalanları ayrı bildir.

Bu turda Atlas’ı karşılaştırma için oku. **Companies için verilen düzenleme onayı Atlas’ı, Engineering’i, Design Lab’i veya uygulama kodunu değiştirme yetkisi vermez.**

## Karşılaştırırken hangi sınırları koruyoruz?

- **Ürün ve altyapı.** Kurumsal Rebirth ortamı olmadan, yalnız Rebirth Hesabı ile kullanılabilen bireysel uygulamalar AI Identity, AI Mail, AI Contacts ve AI Files’tır. AI Files’ın kişisel alanı bulut kotasıyla sınırlıdır, ekip kitaplıkları kurumsal ortam ister ve AI Files ekosistemin dosya uygulaması olmayı sürdürür. Ayrı ekran, ayrı satın alma ve bağımsız çalışma farklı kararlardır. Her kurumsal kurulumda sistem çekirdeği ve **Rebirth Ticari Çekirdek** bulunur. Ticari Çekirdek ayrı satın alınan bir ürün değildir; ERP edisyonları ve iş uygulamaları onun üzerinde çalışır. Tekil paketler (Destek Masası, CMS, Servis Yönetimi, C2C Pazaryeri) gereken çekirdek yeteneklerini içerir. Destek Masası, Servis Yönetimi ve C2C Pazaryeri yalnız kendi işlerinin faturasını ortak faturalama yeteneğiyle keser; CMS satış yapmaz, fatura kesmez. Sipariş kaydı her zaman Ticari Çekirdek’tedir; sayfalarda “sipariş ERP’de oluşur” yazma. Genel satış faturası, muhasebe ve e-belge ERP edisyonundadır. Tekil paket için Oxygen şartı koyma.
- **Ortak kayıt.** Kişi ve Kuruluş Hizmeti muhatabı, Ticari Çekirdek cari hesabı, ürünü, stoku, fiyatı, stok tahsisini ve rezervasyonu yönetir. Orbit stok dağıtımının yönetim arayüzlerinden biridir; Orbit olmadan da satış noktaları temel tahsis ve rezervasyon yapar. Kurumsal ödeme sözünün tek kaydı ERP carisindedir; AI Mail, AI Contacts, Destek Masası ve B2B yalnız aday söz önerir. Talep açana otomatik cari oluşturma. Uygulamaya özel kopya kart üretme. Dış ticari veriyi entegrasyon üzerinden ortak modele eşle. Alanın yetkili kaynağını koru, çakışmaları incelemeye bırak.
- **[Lisans Merkezi](platform/lisans-sistemi.md).** Ürün, paket, sözleşme, lisans, hak defteri, düğüm tahsisi ve kişiye atamayı ayır. Edisyon, yetenek ve kapasite bileşimini sürümler. Ürün, yetenek, kapasite ve tüketim haklarını ayır. Standart seri özel paketlere ve yeni serilere engel olmaz. Özel destek seviyesi sözleşmede kalır. Belgeye veya düğüme taşıma. Çatı anlatımında fiyat, kapasite ve süre değeri verme. Eski işletme sınırlarını veya eklenti basamaklarını doğrulanmış karar olmadan taşıma.
- **[Lisans denetimi](platform/lisans-denetimi.md).** İşlem hakkını sunucuda ekran, API, ajan ve arka plan işleri için aynı kuralla denetle. Kapasiteyi ilgili kaynak artırıldığında, tüketimi kullanım sırasında değerlendir. Görülebilir engelleri birlikte açıkla. Paket daralınca yetkili kişilerin mevcut kayıtları okuma ve dışa aktarma hakkını koru. Rebirth iş ortağının (bayi) talebi onaylanınca hak doğar. Hak değişikliğinde ajan yalnız taslak hazırlar. Bağımsız onay gereken işlemde hazırlayan onaylayamaz. Bağlantı kesintisi toleransı bitince düğüm **Lisans süreklilik modu**na geçer; ödeme gecikmesinin kuralı ayrıdır.
- **Katmanlar.** Çekirdeğin uyguladığı kuralı, ortak hizmeti, kullanıcının o hizmete ulaştığı ekranı ve iş uygulamasını ayır. Örneğin Hub uygulamaları açar. Çalışma şirketi üst çubuktan veya hesap menüsünden seçilir. Kullanıcı ve rol düzenlemeleri Yönetim Merkezi’nde yürütülür.
- **Şirket ve yetki sınırları.** Çok şirketli görüntüleme, tek şirketli işlem. Ortak kutuda birkaç şirketin talepleri görülebilir. Bir talebe yalnızca ilgili şirketin yetkili hesabından yanıt verilir. Görmek, işlem yapma yetkisi vermez. Aynı ilke ajanlar ve arka plan işleri için de geçerlidir.
- **[Çalışma şirketi ve kayıt bağlamı](platform/sirket-yapisi-ve-calisma-baglami.md).** Çalışma şirketi yalnızca kullanıcının bilinçli seçimiyle değişir. Kullanıcının veya oturumda onun adına çalışan ajanın sıfırdan başlattığı işlem çalışma şirketinde başlar. Mevcut kayıt kendi şirketinde kalır. Çalışma şirketinden farklı bir şirket adına yeni belge üretmeden veya mali sonuç doğuran bir işlem yapmadan önce kullanıcı işlem şirketini teyit eder. Görüntüleme ve rutin yanıt için şirket farkı tek başına teyit gerektirmez.
- **[Gizli Anahtarlar](platform/gizli-anahtarlar.md) ve [AI Identity](urunler/ai-identity.md).** Ayrımı kullanım amacına göre yap. Teknik bağlantı bilgisini çalıştığı ortamda çekirdek korur. Entegrasyon referans tutar. Kişisel ve kurumsal kasa kayıtları ile izole oturumlar AI Identity’de kalır. Ortak teknoloji seçimi ve kurtarma mekanizması kesinleşmeden katalogda bunları vaat etme.
- **[Otomasyon ve yetki](urunler/otomasyon.md).** Oluşturan, sorumlu ve çalıştıran kimliği ayır. Kişi adına çalışan iş güncel kişisel yetkiye, şirket adına çalışan iş açıkça yetkilendirilmiş hizmet kimliğine dayanır. Zamanlanmış veya olayla başlayan işin şirketini kullanıcının son ekranı belirlemez. İşin şirketi korunur, yetki yeniden doğrulanır. Özerklik yetki doğurmaz.
- **Gönderim ve onay.** Kesin kurallara dayalı, önceden yetkilendirilmiş şablon gönderimi otomatik olabilir. Ajan alıcıları yorumlayarak seçiyor veya dış ileti yazıyorsa insan onayı gerekir. Toplu onay yalnızca önizlenen seçim için geçerlidir. Kritik bilgiler değiştiğinde eski onay kullanılamaz. Süre dolması onay sayılmaz.
- **İşlerim ve toplu karar.** Katman 1’deki teknik iş kuyruğu arka plan işlemlerini yürütür. Katman 2’deki Otomasyon hizmeti tek ortak kural ve onay altyapısıdır. Sistemin ürettiği onay, inceleme ve devir görevlerini izler. Standart iş kurallarını kaynak uygulama belirler. Rebirth Otomasyon müşteriye özel akışların ürünüdür. Ekip ve proje işleri WORK’te yönetilir. Katman 3’te İşlerim, Home’daki Bekleyen işlerim ve Tezgâh’taki Bekleyenler aynı atamanın farklı görünümleridir. Açık ve yarım işler kullanıcının kaldığı yeri gösterir. Toplu karar ekranı Katman 3’te ortaktır. İş kuralları ilgili uygulamada kalır. Standart onaylar için Rebirth Otomasyon, Meridian veya WORK satın almayı ön koşul yapma.
- **Teyit ve bağımsız onay.** [Ortak karar kuralını](platform/karar-ve-onay.md#teyit) koru. Talep, adına açıldığı kişiye aittir. Kendi işlemini teyit eden kişi kendi talebine bağımsız onay veremez. Ajan kendi önerisini onaylayamaz ve insan onayının yerini alamaz. Önceden yetkilendirilen iş, yürütme anında koşulları sağlıyorsa ve ek onay gerekmiyorsa doğrudan tamamlanabilir.
- **Yapay zekâ rolleri.** AI Asistan kullanıcıyla etkileşir, açıklar ve yönlendirir. Kâhyalar bir alanda analiz ve öneri üretir. Yapay zekâ ajanları yetkilendirilmiş hedef ve işlemleri yürütür. Otomasyon tanımlı kuralları uygular. Meridian bağlamı, değerlendirmeyi, kararı ve sonuç takibini bir araya getirir. Kâhyanın önerisini yetkilendirilmiş bir ajan uygulayabilir; bu, ilkeleri gevşetmez: ajan kendi önerisini onaylayamaz, önceden tanımlı yetki ve onay sınırı içinde kalır, zorunlu insan onayını hiçbir ajan veremez. Özerklikte yetki, kazanılmış güven ve sürüm yeterliliğini ayır. Yetkilendirilmiş ajanların işi yürütmesi ve işin yapılışını iyileştirmesi ekosistemin varlık sebeplerindendir; ajanları yalnız öneri veren asistanlara indirgeme.
- **[Olay ve İşleme Altyapısı](platform/olay-ve-isleme-altyapisi.md).** Şirket verisine dokunan işler şirketini korur. Kişisel ve sistem olaylarına şirket şartı koyma. Geçmişi yeniden işleme izni işlem bazındadır. Her işlem kendi tekrar politikasını taşır. Kesin hatayı belirsiz sonuçtan ayır. Mümkünse önce mevcut isteğin durumunu sorgula. Sonuç belirsiz kalırsa ödeme ve e-belgeyi otomatik tekrarlama, yetkili incelemesine bırak. Kritik uyarı ve bilgilendirmede izinli sınırlı denemeyi koru. Aynı ileti kimliği tek teslim garantisi vermez. Yedek kanalı Bildirim, aynı kanalda yedek sağlayıcıyı İletişim seçer. Dizin yenileme sürerken satış ve mal kabulü devam eder. Teknik zamanlamalar Node Admin’de, ticari akışların zamanlamaları Rebirth Otomasyon’dadır.
- **[Ortak dosya hizmeti](platform/dosya-hizmeti.md) ve AI Files.** Dosya seçici, kayda bağlama, sürüm, koruma, saklama, imha, tarama ve belge kesinleştirme her kurulumda bulunan ortak dosya hizmetindedir. Bu düz bir tanımdır, ürün adı gibi yazma. Kâhya, soy ağacı, zaman çizgisi ve Talep Odası AI Files’ındır. AI Files ayrıca satılmaz ve genel bir bulut diski gibi anlatılmaz. Eski adı AI Drive’dır; “Drive” yazma.
- **Adlar.** Marka ve ürün adları hiçbir dilde çevrilmez: Rebirth AI Files Türkçede de AI Files’tır. Ekran metinleri yerelleştirilir.
- **Kısıtlı profil ve veri yeri.** Kısıtlı profilin tek listesi ve “Hangi veri nerede durur?” tablosu [README](README.md#veri-yeri)’dedir. Ürün tablolarını ona bağla; “profil ve kurum izin veriyorsa” gibi açık uçlu kalıp kullanma.
- **[Kısa tanıtım](kisa-tanitim.md).** Depolara erişimi olmayan okuyucu ve yapay zekâ için tek sayfalık dış sürümdür. Bağlantı içermez, tek başına okunur, geliştirme durumu yazmaz. Bir ürün kararı değiştiğinde bu sayfa da aynı gün güncellenir.
- **[Farklı sektörlerde Rebirth](sektorler.md).** Mobilya A.Ş. dışındaki sektör örnekleri yalnız bu sayfadadır; şirketleri önce örnek veri kartına girer. Ürün sayfalarına başka sektör şirketi taşıma.
- **Arşiv.** [`arsiv/`](arsiv/README.md) güncel kaynak değildir. Oradaki PDF ve görsellere yeni sayfadan bağlantı verme.
- **Ürünün özü.** Bir uygulamanın en iyi örneği bile bütün kapsamını tarif etmeyebilir. Örneğin destek talebini yönlendirmek Otomasyon’un kullanım alanlarından biridir. Talebin hizmet süresini ve çözümünü Destek Masası yönetir.

## Sayfa nasıl okunmalı?

İlk paragrafı okuyan biri ürünü başkasına tarif edebilmeli. Örneklerde [örnek veri kartındaki](ornek-veri.md) şirketleri, kişileri, kayıtları ve fiyat türlerini kullan; terimlerde [sözlüğe](sozluk.md) uy. Devamında gerçekçi bir örnek üzerinden ne yapacağını, ne göreceğini ve işin nasıl sonuçlanacağını anlamalı. Kullanıcıya hitap et, geniş zaman kullan, bilgi tarihini yaz. Teknik bir ayrıntıyı ancak deneyimi veya önemli bir sınırı açıklıyorsa ekle.

> **Örnek anlatım**  
> Dört şirketin taleplerini aynı kutuda görürsünüz. Mobilya A.Ş.’ye gelen talebi açtığınızda yanıtın hangi hattan gideceğini görür, müşteriye o şirket adına dönersiniz.

Sohbet dökümlerini, asistan tartışmalarını, geliştirme takvimini ve açık karar listesini ürün anlatımına taşıma. Örnek fiyatları, miktarları ve paketleri kesin ticari taahhüt gibi sunma.

Görseli ilgili açıklamanın yanına yerleştir. Mevcut kaynakları kontrol et, onaylanan deneyimi anlatan SVG’yi yeniden üret ve Markdown’a göm. Tarzı göstermek için gönderilen ekran görüntülerini doğrudan kullanma. Aynı içeriği PDF olarak tekrar üretmek gerekmez. PDF yalnızca ayrıca istendiğinde hazırlanır.

## İlk tur bitince ve sonrasında

**Önce katalog tamamlanacak.** Ardından ürün sahibiyle ayrı bir Atlas incelemesine geçeceğiz. Onaylanan ürün tanımlarını Atlas’taki kararlar ve dayanaklarıyla karşılaştıracağız. Eksik, hatalı veya ürünün amacından sapmış kayıtları belirleyip doğruladığımız hataları Atlas’ın kendi çalışma düzeni içinde düzelteceğiz. Gerçek bir ürün değişikliğini eski vizyona döndürmeden önce farkın nedenini araştıracağız.

**Sonrasında bakım manuel olacak.** Atlas üzerinden geliştirme sürerken iş yoğunluğuna göre 3–5 günde bir veya haftada bir son incelemeden bu yana değişen konulara bakacağız. Ürünün amacı, kapsamı, kullanım biçimi ya da başka ürünlerle ilişkisi değiştiyse ilgili Companies metinlerini ve SVG’lerini birlikte güncelleyeceğiz. Yalnızca teknik uygulama değiştiyse katalog tarihini yenilemek gerekmez. Bu aralık bir çalışma alışkanlığıdır. Otomatik eşitleme veya zamanlanmış görev kurulması talimatı değildir.

**Başarı ölçütümüz** aylar sonra yeni bir insanın ya da asistanın bu depoyu açıp Rebirth’ü doğru anlatabilmesi ve bir sonraki ürün çalışmasına kaldığımız yerden devam edebilmesidir.
