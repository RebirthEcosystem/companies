# Rebirth Pazarlama ve Sadakat

**“Mesajı göndermeseydik kaç sandalye satardık?”**

Mobilya A.Ş. geçen ay M2 sandalyede indirim yaptı. Aynı indirimden yararlanabilen iki gruptan yalnızca birine SMS gitti. Mesaj gönderilen grupta 30, diğerinde 10 sandalye satıldı. **Mesajın tahmini katkısı 20 sandalye.**

<img src="gorseller/pazarlama-olcum.svg" width="800" alt="Önceki kampanyada 1.000’er kişilik iki grubun 30 günlük M2 satışları. Kontrol grubunda 10, kampanya grubunda 30 adet satıldı.">

Rebirth Pazarlama ve Sadakat ile mağazanıza dönmesini istediğiniz müşterileri bulur, hangi kanaldan kimlere ulaşabileceğinizi görür ve kampanyanın getirdiği ek satışı ölçersiniz. Müşteri kasaya döndüğünde hangi alışverişten kaç puan kazandığını, bugün ne kadarını kullanabileceğini ve iadenin bakiyesini nasıl değiştirdiğini gösterebilirsiniz.

23 Aralık 2026 · [Rebirth Business](../README.md) · [Kampanya](#kampanya) · [Gönderim](#izin) · [Sadakat](#puan) · [Sonuçlar](#olcum)

*Mobilya A.Ş., kampanyalar, satış sonuçları ve puan hareketleri örnektir.*

<a id="kampanya"></a>

## Bu ay kimlere yazalım?

### M2 almış ama bir yıldır dönmemiş müşteriler

Antalya mağazasını ve e-ticaret sitenizi seçin. Daha önce M2 sandalye alanlar arasından son 12 ayda alışveriş yapmayanları bulun. Karşınızda 1.200 kişi var. Kanal olarak SMS’i seçtiğinizde **700 kişiye ulaşabileceğinizi** görürsünüz.

<img src="gorseller/pazarlama-kitle.svg" width="800" alt="1.200 kişiden 400’ünün SMS onayı, 50’sinin telefonu yok. 50 kişi ret vermiş. 700 kişi ulaşılabilir.">

Dışarıda kalan 500 kişiden birini açtığınızda nedenini kaynağıyla görürsünüz. Örneğin telefon numarası kayıtlı bir müşteri SMS’i reddetmiş olabilir. E-postayı seçtiğinizde kitle o kanaldaki tercihlere göre yeniden hesaplanır.

Kitleyi tarihli bir sorgu olarak saklarsınız. Ürün grubu, kanal, satış, iade ve kişi koşullarını değiştirip sorguyu tekrar çalıştırabilirsiniz. [POS](pos.md), [E-Ticaret](e-ticaret.md) ve [Orbit](orbit.md) işlemleri Ticari Çekirdek’in ortak kayıtlarında buluşur. Harici ERP’den gelen veriler de [Entegrasyon Merkezi](entegrasyon.md) üzerinden bu kayıtlara bağlanır.

### Asistanın önerdiği bir müşteriyi açın

[AI Asistan](../platform/ai-asistan.md) müşterinin ne aldığını ve ne zamandır alışveriş yapmadığını kaynak satırlarla gösterir. “Önümüzdeki ay tekrar alışveriş yapabilir” önerisinin yanında **Tahmin** yazar.

<img src="gorseller/pazarlama-asistan.svg" width="800" alt="Asistan önerisini M2 satışı ve son 12 ayın kayıtlarıyla açıklıyor. Yeniden alışveriş zamanı tahmin, alıcılar ve mesaj insan incelemesinde.">

Yeterli veri yoksa yeniden alışveriş zamanı veya müşteri kaybı riski gösterilmez. Asistan yalnızca erişebildiğiniz kişileri önerir. Alışverişlerden sağlık, inanç veya yaşam durumu çıkarımı yapmaz. Ajan alıcıları yorumlayarak seçtiğinde veya müşteriye gidecek metni yazdığında gönderim başlangıçta insan onayı bekler. İşletme isterse belirlediği sınır içinde bu işi ajana bırakır. Ajan kendi önerdiği gönderimi onaylayamaz.

### Mesajdaki %10 nereden geliyor?

Fiyat sorumlusu fiyat kurallarında **KMP-01 · M2’de %10 indirim** kuralını tanımlar. Siz kampanyaya bu kuralı bağladığınızda önceki fiyat ve indirim oranı SMS önizlemesine gelir. Müşterinin telefonunda nasıl görüneceğini gönderimden önce okuyabilirsiniz.

<img src="gorseller/pazarlama-kural.svg" width="800" alt="Fiyat geçmişindeki 10.000 TL önceki fiyat ve yüzde 10 indirim SMS’e yansıyor. Yeni fiyat 9.000 TL. Mesaj henüz gönderilmedi.">

**Kasada hangi fiyatın uygulanacağını** [Ticari Çekirdek’in fiyat kuralları](erp.md#fiyat) belirler. Önceki fiyat aynı kaydın geçmişinden gelir. **Duyuruyu kimin, ne zaman alacağını** Pazarlama ve Sadakat’te belirlersiniz. [İletişim Merkezi’ndeki](iletisim.md) şablonu seçer, metni hazırlayıp kanal, sıklık sınırı ve sessiz saatleri ayarlarsınız.

Kişiye özel veya tek kullanımlık bir kupon dağıtırsanız kodun hangi satışta kullanıldığını izlersiniz. İndirimi Ticari Çekirdek uygular. Satış satırından hem fiyat kuralına hem iletişim kampanyasına dönebilirsiniz.

<a id="izin"></a>

## Gönder tuşuna basmadan önce

### 700 kişilik kitleden neden 662 mesaj çıktı?

Her kampanyada varsayılan olarak bir kontrol grubu ayrılır. Bu ayki örnekte 700 kişinin %5’i olan 35 kişi indirimi mağazada görebilir ama kampanya mesajını almaz. Kalan 665 kişi için mesajı, gönderen hesabı ve alıcıları [Karar ve Onay](../platform/karar-ve-onay.md#teyit) ekranında başka bir yetkili inceler.

<img src="gorseller/pazarlama-onay.svg" width="800" alt="665 alıcı onaylandıktan sonra üç kişi ret verdi. 662 kişiye gönderim yapılabilir. 40 yeni kişi eklenirse 702 alıcı için yeniden onay gerekir.">

Onaydan sonra üç müşteri SMS’i reddediyor. İletişim Merkezi gönderim anında güncel izin ve retleri kontrol edip bu kişileri çıkarıyor. Kalan **662 kişi** için onay geçerli. Sonradan tek bir yeni kişi eklense bile yeni kapsam yeniden onaya gider. Toplam alıcı sayısının düşmüş olması bunu değiştirmez.

### “İndirim mesajı istemiyorum. Kargomun durumunu yine de öğrenebilir miyim?”

Evet. Müşteri SMS’i reddettiği anda şirketinizin bu kanaldaki tüm ticari iletileri durur. Önceden onaylanan duyurular da buna dahildir. Tanıtım içermeyen teslimat bildirimi devam edebilir.

<img src="gorseller/pazarlama-ret.svg" width="800" alt="Saat 14.06’da SMS reddi kaydedildi. 14.10’daki indirim mesajı durdu. 14.12’de tanıtım içermeyen kargo bildirimi gönderildi.">

Her şablonu **ticari** veya **bilgilendirme** olarak işaretlersiniz. “Koliniz yola çıktı” mesajına “İkinci alışverişte %10 indirim” eklerseniz AI Asistan tanıtım ifadesini gösterir. İleti niteliğine insan karar verir. Teslimat, puan bakiyesi ve abonelik yenileme bildirimleri tanıtım içeremez.

[CMS](cms.md) formunda, kasada veya sitede toplanan ticari ileti onay ve retleri [Kişi ve Kuruluş Hizmeti’nde](../platform/kisi-ve-kurulus.md) ilgili kanal, kaynak, metin sürümü ve zamanıyla kayıtlıdır. Kişisel veriler için açık rıza ayrı tutulur. Birini vermek diğerini sağlamaz. Ülkeye özgü izin sistemi ve süreleri ülke paketinden gelir.

### İlk alışverişten sonraki mesajlar

Hoş geldin mesajını, uzun süre dönmeyen müşterilere duyuruyu ve puan süresi hatırlatmasını bir kez kurabilirsiniz. Şirketinize özel çok adımlı akışları [Rebirth Otomasyon](otomasyon.md) ile yönetirsiniz. **Arkadaşını getir** davetinde, davet edilen kişi kendi aydınlatma ve onay adımlarını tamamlamadan pazarlama iletisi almaz.

**Bayilere** yeni koleksiyonu duyurabilir, katalog gönderebilirsiniz. [B2B portalındaki](b2b.md) sipariş onayı ve sevk bildirimi işlem iletisidir. Duyuru ve kampanyalarda izin ve ret kuralları uygulanır. Ön onay koşulunu ülke paketi belirler. Her iletide ret yolu sunulur ve retler kontrol edilir. Bayinin kendi satış fiyatını kitle koşulu olarak kullanamazsınız. Bayi primi, puanı ve teşviki bu programın dışındadır. Birebir satış görüşmelerini [CRM fırsatında](crm.md#ilk-temas) izler, teklifi Ticari Çekirdek’te hazırlarsınız.

### Sepetini bırakan müşteriye yazabilir miyim?

[E-Ticaret](e-ticaret.md#izin) analiz izni olan ziyaretlerde sepetin hangi adımda bırakıldığını gösterir. Analiz izni kampanya gönderme hakkı vermez. Sepet hatırlatmasını burada planlarsınız. İletişim Merkezi, gönderim anında şirket ve kanal için geçerli izni ve retleri kontrol eder. Sipariş teyidi ve kargo bildirimi tanıtım içermez.

<a id="puan"></a>

## Müşteri kasaya döndüğünde

### “Geçen sefer 100 puan kazanmıştım. Neden kullanamıyorum?”

Kasiyer [Rebirth POS’ta](pos.md#satis) üyeliği açıyor. Müşterinin bugün kullanabileceği 240 puanı var. Bunun 60’ının süresi yaklaşıyor. Son alışverişteki 100 puan ise henüz beklemede. S-104 satırını açınca nedeni görülüyor. Şirketin belirlediği iade süresi henüz dolmamış.

<img src="gorseller/pazarlama-puan.svg" width="800" alt="Puan defterinde S-081 ve S-093 satışlarından toplam 240 puan kullanılabilir. S-104’ün 100 puanı bekliyor.">

İade süresi dolduğunda bekleyen kazanım kullanılabilir bakiyeye geçer. Müşteri kasada veya sitede puan harcadığında Pazarlama ve Sadakat bakiyeyi doğrular ve kullanılan puanı düşer. **Kademe puanı** ayrı izlenir. Kademe düşmeden önce müşteriye haber verilir.

[Kasada iade](pos.md#iade) özgün satış satırına bağlanır. Puanla yapılan ödemenin iadedeki karşılığını sadakat programının kuralları belirler.

### Aynı alışverişin bir kısmı iade edilirse

S-104’teki 10.000 TL’lik satışın 4.000 TL’lik bölümü geri geldi. Müşteri puan defterinde ilk 100 puanı hâlâ görür. Hemen altında İ-012 numaralı iadenin geri aldığı 40 puan yer alır.

<img src="gorseller/pazarlama-iade.svg" width="800" alt="10.000 TL’lik satıştan kazanılan 100 puanın 40’ı kısmi iadeyle geri alındı. Bekleyen kazanım 60 puana düştü.">

Defterde satış satırını, iadeyi, puan süresinin dolmasını veya elle yapılan düzeltmeyi kaynağına kadar izleyebilirsiniz. Hiçbir hareket silinmez. Düzeltme yeni bir hareket olarak eklenir.

Puan önceden harcanmışsa şirket politikanıza göre bakiye eksiye düşebilir veya karşılığı iade tutarından düşülebilir. Programı açarken bu politikayı seçmek zorunlu adımdır; seçim yapılmadan program yayına alınmaz. Kısmi iadede puan, ödemedeki payı oranında geri döner. Satış belgesinde puan kullanımı görünür. Dağıtılan, harcanan ve süresi dolan puanların tutarları ERP muhasebesine aktarılır.

<a id="olcum"></a>

## Ay sonunda hangi sonuçlara bakarsınız?

### İndirim mi etkili oldu, mesaj mı?

[ERP’de Kampanya etkisi](erp.md#fiyat) analizini açtığınızda fiyat kuralının dönem satışına etkisini incelersiniz. Burada ise aynı fiyat geçerliyken mesajı alanlarla kontrol grubunun kişi başına satışını karşılaştırırsınız.

Sayfanın başındaki önceki dönem örneğinde iki grup da 1.000 kişiydi. 30 günde gerçekleşen 30 satışın 10’u, kontrol grubunun alışveriş düzeyine göre mesaj olmadan da bekleniyordu. Aradaki 20 adet, mesajın tahmini katkısıdır. Bu ayın 35 kişilik kontrol grubuyla yapılan karşılaştırmada fark anlamlı değilse **Yeterli veri yok** görürsünüz.

Finans yetkiniz varsa iadeler, verilen puanların karşılığı ve maliyetler düşüldükten sonra kalan katkıyı da açabilirsiniz. Maliyeti eksik ürünler ayrıca işaretlenir. Hesaplamada maliyetleri sıfır kabul edilmez. [Ek satış, brüt kâr ve kampanya katkısı](../platform/raporlar-ve-analiz.md#olcu) üç ayrı tutardır.

Bütün programın dağıtılan, harcanan ve süresi dolan puanlarını **Sonuçlar** içindeki Sadakat görünümünde izlersiniz. “Bana neden yazdınız?” diye soran müşteriye giden iletileri, yetkiniz varsa kişi kartından açarsınız. Kampanya tarihlerini takvimde görürsünüz; bu tarihler kimsenin zamanını kapatmaz.

### İki şirketi yan yana getirince

<img src="gorseller/pazarlama-sirket.svg" width="800" alt="Grup yöneticisi Mobilya A.Ş. ve Tasarım A.Ş. sonuçlarını salt okunur görür. Bu ekrandan üyelere veya puan defterlerine geçilemez.">

Grup yöneticisi kampanya sonuçlarını karşılaştırabilir. Kişi listeleri şirket içinde kalır. Aynı telefon numarasıyla iki şirkete üye olan müşterinin iki ayrı üyeliği vardır. Her kitle, kampanya ve puan hareketi tek şirkete aittir. Puanı veren şirket yükümlülüğü üstlenir. Mobilya A.Ş. puanı Tasarım A.Ş. mağazasında kullanılamaz.

### İnternete kapalı mağazada sadakat

Kasada mağaza içi kampanya bilgisini açar, puan kazandırır, kullandırır ve bakiyeyi fişte gösterirsiniz. Dışarıya ileti gitmez. Gönderim engellendiğinde nedenini görürsünüz. İleti sessizce kuyrukta beklemez.



| İşlem | Bağlı | Kısıtlı | Kapalı ağ |
|---|---|---|---|
| Kitle kurma | Gönderimde izin doğrulanır | Kitle kurulur, dış izin “Doğrulanamadı” görünür | Kitle kurulur, dış doğrulama yoktur |
| Ticari ileti | İletişim Merkezi üzerinden | Gönderilmez | Gönderilmez |
| Bilgilendirme | İzinli kanaldan | Yok | Yalnızca yerel ağ |
| Kasada puan kazanma, harcama ve bakiye | Var | Var | Var |
| Kontrol grubu ve ölçüm | Var | Var | Var |
| Yapay zekâ | İzinli model | Yerel model varsa | Yerel model varsa |


<a id="edinim"></a>

**Nasıl edinilir?** Ayrı ürün hakkıyla edinilir ve gereken [Ticari Çekirdek](../platform/lisans-sistemi.md#edinim) yetenekleriyle gelir. Tam ERP değildir: fatura, muhasebe ve e-belge için ERP edisyonu ya da harici ERP bağlantısı gerekir.

**Hak sona ererse.** Pazarlama ve Sadakat hakkı sona erdiğinde yeni kampanya başlamaz. Müşterilerin kazandığı puanlar program koşullarına göre korunur; kayıtlar okunabilir ve dışa aktarılabilir. Genel kural [Lisans Denetimi](../platform/lisans-denetimi.md)’ndedir.

[Ürün haritası](../README.md) · [Fiyat kuralları](erp.md#fiyat) · [İletişim Merkezi](iletisim.md) · [Rebirth Otomasyon](otomasyon.md)
