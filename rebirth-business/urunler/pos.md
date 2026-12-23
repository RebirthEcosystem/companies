# Rebirth POS

**“Sandalyeleri şimdi alalım. Masayı 24 Aralık’ta getirebilir misiniz?”**

Antalya mağazasında müşteri dört ceviz sandalye seçiyor. Masanın istediği modeli mağazada yok, dağıtım merkezinde var. Kasiyer aynı sepette sandalyeleri teslim ediyor, masa için sipariş açıp kaporayı alıyor. Müşteri kapıdan çıktığında hangi ürünü yanında götürdüğü, hangisini beklediği ve ne kadar ödediği belli.

<img src="gorseller/pos-kasa.svg" width="800" alt="Antalya mağazasında Kasa 02. M2 ceviz satırında dört sandalye için 40.000 TL ara toplam görünüyor. Dokunmatik ürünler ve barkod alanı aynı ekranda.">

Rebirth POS, [Rebirth Ticari Çekirdek](erp.md) üzerinde çalışan mağaza uygulamasıdır. Kasiyer tek ekranda barkod okutur, sepeti düzenler, ödemeyi alır ve iadeyi özgün satışa bağlar. Mağaza müdürü vardiyaları, onay bekleyen işlemleri ve gün sonu farklarını aynı uygulamada izler.

23 Aralık 2026 · [Rebirth Business](../README.md) · [Satış](#satis) · [Ödeme ve belge](#odeme) · [İade](#iade) · [Vardiya](#vardiya) · [Gün sonu](#gun-sonu) · [Bağlantı](#baglanti)

*Mobilya A.Ş., satışlar, tutarlar, oranlar ve onay sınırları örnektir.*

<a id="satis"></a>

## Sabah · Kasa 02 açılıyor

Zeynep [kendi hesabıyla](login.md) giriş yapıyor. Antalya mağazasını, terminali ve vardiyayı kontrol edip açılış nakdini onaylıyor. Aynı terminali gün içinde başka kasiyerler de kullanabilir. Her biri kendi hesabıyla çalışır. Ortak kasa şifresi kullanılmaz. Vardiya kasanın kimde olduğunu gösterir. Kasayı devreden çalışan sayıma devam edebilir. Kasa kapanışı [HR puantajına](hr.md#puantaj) mesai bitiş saati olarak yazılmaz.

### Barkodu okuttum. Neden renk sormadı?

M2’nin ceviz ve yeşil modelleri yan yana duruyor. Ceviz modelinin barkodunu okuttuğunuzda **M2 · Ceviz** satırı açılır. Adet kısayoluyla miktarı dörde çıkarabilirsiniz. Dörtlü ambalajın barkodunu okuttuğunuzda ise birim ve miktar birlikte gelir.

<img src="gorseller/pos-barkod.svg" width="800" alt="Tek ürün barkodu bir adet M2 ceviz, ambalaj barkodu dört adet içeren bir koli getiriyor. İki farklı okuma örneği.">

Barkod alanı bir sonraki ürün için hazır kalır. Ürünü dokunarak da seçebilir, müşteri başka bir modele bakmaya döndüğünde sepeti bekletip sıradaki satışa geçebilirsiniz. Ürün, varyant, barkod ve fiyat bilgileri Ticari Çekirdek’ten gelir.

### Dört sandalye şimdi, masa sonra

**Şimdi teslim** seçilen sandalyeler mağaza deposundan çıkar. **Sonra teslim** seçilen masa için Ticari Çekirdek’te sipariş açılır ve stok ayrılır. Müşteriden aldığınız 2.000 TL kaporayı S-184 siparişine bağlarsınız.

<img src="gorseller/pos-teslim.svg" width="800" alt="Aynı sepette dört M2 sandalye müşteriye veriliyor. T4 masa S-184 satış siparişine dönüştü. 2.000 TL kapora bu siparişe bağlı. 24 Aralık tahmini teslim tarihi.">

24 Aralık’ın yanındaki **Tahmin** etiketi müşteriye henüz söz vermediğinizi gösterir. Teslim sözünü ve sevkiyatı siparişte, paketleri ve teslim kanıtını [Lojistik’te](lojistik.md) izlersiniz.

### Müdür %8 indirimi neye verdi?

Zeynep’in indirim sınırı %5. Müşteri dört sandalye için %8 istiyor. Müdür [Karar ve Onay](../platform/karar-ve-onay.md#teyit) ekranında satırı, adedi ve indirimin toplamı nasıl değiştireceğini görür.

<img src="gorseller/pos-onay.svg" width="800" alt="Kasiyer sınırı yüzde 5, talep yüzde 8. Müdür dört M2 ceviz için 3.200 TL indirimi onaylarsa sandalye toplamı 36.800 TL olur.">

Onay yalnızca gösterilen dört sandalye ve o oran için geçerlidir. Masaya uygulanmaz. Müşteri bir sandalye daha isterse değişen satır yeniden onaya gider. Kasiyer kendi indirimini onaylayamaz.

İndirim ve kampanya fiyatını [Ticari Çekirdek’in fiyat kuralları](erp.md#fiyat) hesaplar. Kuponu, kademeyi, kazanılan puanı ve harcanabilir bakiyeyi [Pazarlama ve Sadakat](pazarlama-sadakat.md#puan) yönetir. Kasiyer bu bilgileri satış ekranında görür. Müşteri üye değilse adı ve telefonuyla kasada üye olabilir. Pazarlama izni ayrı sorulur, kutu boş gelir.

**Sepetin tamamına indirim** istendiğinde aynı onay kuralı işler. İndirim uygun ürünlere tutarlarıyla orantılı dağılır, böylece sonraki iade doğru fiyattan yapılır.

### “Rafta daha düşük bir fiyat yazıyordu”

Başka bir satışta müşteri kum rengi M2’nin etiketini gösteriyor. Etikette 9.400 TL, ekranda liste fiyatı 10.000 TL yazıyor. Kasiyer düşük etiket fiyatını bu satışa uygulayabilir. Aradaki 600 TL merkezin fiyat farkı raporuna girer.

<img src="gorseller/pos-etiket.svg" width="800" alt="Satış 196’da kum rengi sandalyenin raf etiketi ve geçerli fiyatı yan yana. Kasiyer etiket fiyatını uygulayabilir.">

Mağaza müdürü yeni fiyatlar yürürlüğe girmeden önce [Çıktı Merkezi’nde](cikti.md) yeniden basılması gereken raf etiketlerini açabilir. Böylece hangi mağazada hangi etiketin değişeceğini takip eder.

<a id="odeme"></a>

## 11.42 · Kart cihazından yanıt gelmedi

Dört sandalyenin liste tutarı 40.000 TL, indirimli tutarı 36.800 TL. Masanın 2.000 TL kaporasıyla birlikte müşteri bugün **38.800 TL** ödüyor. Kartını okuttu, ancak cihazdan yanıt gelmedi. Müşteri “Bir daha okutayım mı?” diye soruyor.

<img src="gorseller/pos-belirsiz.svg" width="800" alt="Satış 184’te 38.800 TL ödemenin sonucu belirsiz. POS ilk isteğin durumunu sorguluyor. İkinci çekim başlamadı.">

**POS ikinci çekimi başlatmaz.** Zeynep ödeme düğmesine iki kez dokunsa da tek istek gider. Ekranda **Sonuç belirsiz** yazar ve POS ilk işlemin sonucunu cihazdan sorgular. Bu satışta sorgu onayı doğruluyor. Zeynep aynı ödemeyle devam ediyor.

Sonuç alınamazsa kayıt müdürün ve Finans’ın [İşlerim](../platform/islerim.md) listesine düşer. Şirket politikasına göre müdür kanıtı inceleyerek karar verir veya müşteri başka yöntemle ödeme yapar. İlk işlemin belirsizliği korunur ve ertesi gün banka mutabakatında çözülür.

Müşteri ödemeyi nakit, kart, puan ve mağaza kredisi arasında bölebilir. Mağaza kredisi cari hesapta izlenen müşteri bakiyesidir. Ürün grubuna uygun taksit seçenekleri ülke paketinden gelir.

### Kart onayı geldi. Satış tamamlandı mı?

POS, tutarı ve alıcı türünü kullanarak hangi belgenin gerektiğini ülke paketinden öğrenir. Sepeti desteklenen mali cihaza iletir. Bu satışta cihazın düzenlediği B-0184 numaralı belge ve R-21 rapor bilgisi satışa bağlanır.

<img src="gorseller/pos-belge.svg" width="800" alt="Satış 184 için alıcı türü ve tutara göre belge kuralı seçiliyor. Mali cihazdan dönen belge numarası ve rapor bilgisi satışa bağlanıyor.">

Belgeyi işlem türüne göre mali cihaz veya e-Belge hizmeti düzenler. **Mali belge kesinleşmeden POS satışı tamamlanmış göstermez.** Yanıt belirsizse belgeyi yeniden göndermeden durumunu sorgular. Sonuç yine alınamazsa inceleme açılır.

Kartın tam bilgileri kart cihazı ile banka arasında kalır. POS kartla ilgili yalnızca onay kodunu ve maskeli kart bilgisini saklar. Faturalı satışta alıcının kimlik numarası ekranda maskelenir.

Müşterinin belgeyi almak için verdiği e-posta adresi kampanya izni sağlamaz. Ticari ileti tercihi ayrıca sorulur ve kutu önceden işaretlenmez. Tercih [Kişi ve Kuruluş Hizmeti’ne](../platform/kisi-ve-kurulus.md) kaydedilir.

<a id="teslim"></a>

### İnternetten ödedi, mağazadan alacak

Müşteri [E-Ticaret’te](e-ticaret.md#iade) mağazadan teslimi seçti. Mağaza deposu siparişteki ceviz M2’yi hazırlar. Müşteri geldiğinde POS’ta siparişi numarasıyla bulur ve ürünü verdiğiniz anda teslimi kaydedersiniz. Ödenmiş sipariş için yeniden satış açmaz veya para almazsınız.

<a id="iade"></a>

## Öğleden sonra · İnternetten alınan sandalye mağazaya geldi

Müşteri web sitesinden aldığı dört yeşil sandalyenin birini iade ediyor. Zeynep [E-Ticaret](e-ticaret.md) siparişinin ikinci satırını açıyor. Siparişin satırında daha önce kaç adet iade edildiğini ve bugün kaç adet kabul edilebileceğini görüyor.

<img src="gorseller/pos-iade.svg" width="800" alt="S-763 siparişinden bir yeşil sandalye iade edildi. 9.500 TL özgün karta döndü, bir sandalye Antalya mağazası deposuna girdi. Üç adet daha iade edilebilir.">

İade aynı satış satırına bağlanır. Ürün mağaza deposuna kabul edilir. Para özgün ödeme yöntemine, o yöntemle ödenen tutarı aşmadan döner. Satışta indirim veya kupon kullanıldıysa iade tutarı satırlara orantılı dağıtılmış indirimle hesaplanır. Taksitli ödemenin iadesi ödeme sağlayıcısında yürür.

**Başka mağazadan alınan ürün.** Ürün iadeyi alan mağazanın deposuna girer. Nakit iade o mağazanın açık vardiyasından ödenir. Kart iadesi kart cihazı destekliyorsa özgün karta yapılır. Desteklemiyorsa mağaza kredisi kendiliğinden önerilmez: iade yöntemi müşterinin tercihine, şirket politikasına ve ülke paketine göre seçilir; sonuçlanamayan iade finans incelemesine gider. Satış Noktası Performansı iadeyi asıl satış noktasına yazar. Farklı şirketin mağazasında yalnız o şirketin satışı iade alınır. Satışın bir bölümü puanla ödendiyse puan hareketini [Pazarlama ve Sadakat’in iade kuralı](pazarlama-sadakat.md#puan) düzenler.

### “Yeşilini iade etmeyeyim, cevizle değiştirelim”

Zeynep iadede **Değiştir** der ve yeni ürünü okutur. Müşteri için tek işlemdir: fark varsa öder ya da geri alır. Kayıtta iade özgün satışa, yeni ürün yeni satışa bağlanır. Ödemenin sonucu belirsizse iade ile yeni satışın durumu ayrı ayrı görünür.

### Fiş yanında değilse

Fiş numarası yoksa müşterinin izniyle adı, kartı veya telefonu üzerinden satış aranabilir. Eşleşme bulunursa aynı satırdan devam edersiniz. Bulunamazsa ekranda yalnızca satışın eşleştirilemediği belirtilir. Şirketin fişsiz iade politikası devreye girer. Varsayılan yol müdür onayıyla mağaza kredisi tanımlamaktır.

Fişini kaybeden müşteri için **Son satışlar** ekranından fişi yeniden yazdırırsınız. Üzerinde “nüsha” yazar. Mali belgenin nüshası ülke paketinin kuralına uyar.

<a id="vardiya"></a>

## Vardiya değişiyor. Açık sepet ne olacak?

Zeynep bir sepeti bekletmiş. Burak kendi hesabıyla giriş yaptığında sepet hâlâ Zeynep’e ait. Burak **Sepeti devral** dediğinde kendi yetkileriyle kaldığı yerden devam eder.

<img src="gorseller/pos-devir.svg" width="800" alt="Bekleyen 205 numaralı sepet açıkça devralınana kadar Zeynep’e ait. Burak kendi işlem ve indirim yetkileriyle çalışıyor.">

Kasiyerin rolü gün içinde [Yönetim Merkezi’nden](yonetim.md) kaldırılırsa açık sepeti kesinleştiremez. Sepet müdüre devredilir. **Kasada müdür onayı.** İndirim veya fişsiz iade onayı gerektiğinde istek müdürün telefonuna bildirim olarak gider ve İşlerim’ine düşer. Müdür aynı kasada kendi hesabıyla da onaylayabilir. Müşteri beklediği için süre kısadır; süre dolarsa onay sayılmaz. Satışsız çekmece açma, fiş iptali, fiyat değişikliği, fişsiz iade ve indirim onayı [İşlem Zinciri’ne](../platform/denetim.md) ayrı olaylar olarak kaydedilir.

## Gün içinde kasadan para alındı

Başka bir gün mağazaya gelen kargo için kasadan 300 TL verildi, öğleden sonra müdür 5.000 TL’yi merkeze teslim etti. **Kasadan para al**, **Kasaya para koy** ve **Ara teslim** ayrı hareketlerdir. Her biri tutarını, nedenini ve parayı alanı taşır. Şirketin sınırını aşan tutar müdür onayı ister. O günün akşam sayımında beklenen nakit bu hareketlerle hesaplanır.

<a id="gun-sonu"></a>

## Akşam · Kartlar eşleşti, nakit 600 TL eksik

Şirketiniz kör sayım kullanıyorsa önce çekmecedeki parayı sayar, beklenen tutarı sonradan görürsünüz. Açılış nakdi düşüldüğünde 11.400 TL kalmış. POS ve mali cihaz nakit satış için 12.000 TL gösteriyor. Bankanın kart cihazındaki 52.400 TL ise iki kayıtla da eşleşiyor.

<img src="gorseller/pos-sayim.svg" width="800" alt="POS, mali cihaz, banka cihazı gün sonu ve fiziksel sayım karşılaştırması. Nakit 600 TL eksik, kart farkı yok.">

Sabah kum rengi sandalyede uygulanan etiket farkı da 600 TL’ydi. Aynı tutar, aynı neden anlamına gelmez. Etiket indirimi zaten satış fiyatına yansımıştır. Nakit farkının kaynağını ayrıca araştırırsınız.

**Nedeni incele** ile vardiya kayıtlarına, mali cihaz raporuna, banka cihazı gün sonuna ve iade belgelerine dönersiniz. Belirsiz ödemeleri, çevrimdışı satışları, iptal edilmiş fişleri ve fişsiz iadeleri tek tek kontrol edebilirsiniz. Farkı açıklamasıyla kaydedersiniz. Vardiyayı kapatmak farkı gider yazmaz. Farkı ERP’de ya da harici ERP’nizde finans yetkilisi kapatır.

Ertesi gün bankaya yatan net tutarı Finans’taki kart tahsilatlarıyla eşleştirirsiniz. POS’taki **kasa** mağazanın satış terminalidir. Finans’taki **nakit kasası** para hareketlerini tutar. Finans ekranındaki **POS tahsilatları** ise bankanın kart cihazından geçen ödemelerdir.

### Müdür bugün hangi kayıtları açmalı?

<img src="gorseller/pos-islerim.svg" width="800" alt="Müdürün İşlerim ekranında sonradan doğrulanan kart işlemi, fişsiz iadeler ve yoğunlaşan indirim talepleri kaynaklarıyla listeleniyor.">

Kasiyerin satış ekranında yapay zekâ yoktur. [AI Asistan](../platform/ai-asistan.md) gün sonunda müdürün görmeye yetkili olduğu kayıtları özetler. Örneğin 184 numaralı satışta kart yanıtının geciktiğini, sorguda onay alındığını görürsünüz. Her bulgudan dayanağına geçebilirsiniz. Asistan kişileri “şüpheli” diye etiketlemez. Kararı müdür verir.

Mağazanın günlük ve aylık satışlarını müdür [Raporlar ve Analiz](../platform/raporlar-ve-analiz.md) ekranında karşılaştırır; ERP edisyonu gerekmez.

## Aynı depoda iki şirketin sandalyeleri varsa

Antalya mağazasını [Satış ve Yayın Noktaları’nda](../platform/satis-ve-yayin-noktalari.md) bir kez tanımlarsınız. POS ilk kurulumda bu ortak ekranı kullanır. Terminal tek şirkete aittir. Vardiyayı, sepeti ve fişin açılıştan iptale kadar geçirdiği adımları POS yönetir. Kasa ayarları ve numara serileri [Yapılandırma](../platform/yapilandirma.md) üzerinden gelir.

Dağıtım merkezindeki 100 sandalyenin 80’i Mobilya A.Ş.’ye, 20’si Tasarım A.Ş.’ye aitse Mobilya A.Ş. terminalinde en fazla 80 adet kullanılabilir görünür. Satış belgesi, stok ve rezervasyon [satışın ait olduğu şirketle](../platform/sirket-yapisi-ve-calisma-baglami.md) sınırlıdır.

İnşaat A.Ş. kendi adına alım yaptığında kasiyer onu ortak kuruluş kayıtlarından alıcı olarak seçer. Satıcı hâlâ Mobilya A.Ş.’dir. Veresiye istenirse cari hesabı ve riski Ticari Çekirdek değerlendirir.

<a id="baglanti"></a>

## Mağazanın düğümle bağlantısı kesilirse

Nakit satışa ve kart cihazının kendi kanalıyla onayladığı ödemelere devam edebilirsiniz. Bağlantı geri gelene kadar fişli ve fişsiz iade, puan harcama ve mağaza kredisi kullanımı durur. Çevrimdışı satışta kazanılan puan, bağlantı dönünce müşterinin hesabına işlenir.

Düğüme ulaşılamaması internetin olmadığı anlamına gelmez. Satışın kaydı, mali belgenin düzenlenmesi ve belgenin müşteriye iletilmesi ayrı adımlardır:

| Belge yolu | Kesinti sırasında |
|---|---|
| Mali cihaz belgesi | Cihaz belgeyi kendi kanalıyla düzenler, satış tamamlanır. |
| Düğümden geçen e-belge | Satış **Kaydedildi · Belge bekliyor** olur, belge kuyruğa girer. Müşteriye verilen kâğıt mali belge olmadığını söyler. Belge numarası çevrimdışı harcanmaz; satış yerel kimlikle tutulur, numara bağlantı dönünce verilir. |
| Belge yolu yok | O satış türü kapanır, kasiyer nedenini görür. |

Kuyruk [ülke paketindeki](../platform/yerellestirme.md) süreye göre uyarı ve inceleme üretir. Kalan süre güvenli eşiğin altındaysa e-belge gerektiren satış baştan engellenir. Kapalı ağda e-belge gerektiren satış türü kurulumda açılmaz.

<img src="gorseller/pos-baglanti.svg" width="800" alt="Düğümle bağlantı kesildiğinde nakit ve cihaz onaylı kart satışı açık kalır. Üç satış eşitleme bekliyor; vardiya kapanabilir, finansal mutabakat açık kalır.">

Bağlantı dönünce her satış kendi yerel kimliğiyle bir kez eşitlenir. Numara çakışmaz.

**Vardiya kesinti yüzünden kilitlenmez.** Üç durum ayrıdır: kasa sayımı, vardiyanın operasyonel kapanışı ve finansal mutabakatın kesinleşmesi. Kasa sayımı ve mali cihaz gün sonu yapılır, vardiya kapanır. Bekleyen belge ve eşitleme yalnız finansal mutabakatı açık tutar. Belge kuyruğunun sorumluluğu sonraki vardiyaya ve müdürün [İşlerim](../platform/islerim.md)’ine kayıtlı olarak devredilir.

### Kapalı ağdaki mağazada iade alabilir miyim?

Evet. Kapalı ağdaki kasa kendi düğümüne erişiyorsa yerel kayıtlarla iade yapabilir. Mağazanın düğüme erişimini kaybetmesi ise geçici bir kesintidir. Aşağıdaki tablo düğüme erişilebildiği durumu gösterir.

| İşlem | Bağlı | Kısıtlı | Kapalı ağ |
|---|---|---|---|
| Satış, iade, vardiya ve gün sonu | Var | Var | Var |
| Mali cihaz ve kart cihazı | Cihazın kendi kanalı | Cihazın kendi kanalı | Cihazın kendi kanalı |
| Kanal siparişini mağazada iade | Sipariş Ticari Çekirdek’teyse | Sipariş Ticari Çekirdek’teyse | İçe alınmış siparişlerde |
| Müşteriye e-belge e-postası | İletişim Merkezi | Yok | Yok |
| Müdür için gün sonu özeti | İzinli model | Yerel model varsa | Yerel model varsa |

Mali cihaz ve kart cihazı kendi iletişim kanallarını kullanır. Bu bağlantılar Rebirth düğümüne dış ağ erişimi açmaz.


<a id="edinim"></a>

**Nasıl edinilir?** Ayrı ürün hakkıyla edinilir ve gereken [Ticari Çekirdek](../platform/lisans-sistemi.md#edinim) yetenekleriyle gelir. Tam ERP değildir: fatura, muhasebe ve e-belge için ERP edisyonu ya da harici ERP bağlantısı gerekir.

**Hak sona ererse.** POS hakkı sona erdiğinde yeni vardiya açılmaz. Açık vardiya kapatılır, gün sonu ve mutabakat yapılır; satış ve iade kayıtları okunabilir ve dışa aktarılabilir. Genel kural [Lisans Denetimi](../platform/lisans-denetimi.md)’ndedir.

[Ürün haritası](../README.md) · [ERP](erp.md) · [E-Ticaret](e-ticaret.md) · [Pazarlama ve Sadakat](pazarlama-sadakat.md)
