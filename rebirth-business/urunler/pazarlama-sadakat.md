# Rebirth Pazarlama ve Sadakat

**Kime ulaşabileceğinizi bilin, doğru zamanda ulaşın ve iletinin kaç ek satış getirdiğini ölçün.**

21 Aralık 2026 · [Rebirth Business](../README.md) · [ERP](erp.md#fiyat) · [İletişim Merkezi](iletisim.md) · [Kişi ve Kuruluş Hizmeti](../platform/kisi-ve-kurulus.md)

Rebirth Pazarlama ve Sadakat ile alışveriş geçmişinden müşteri kitleleri oluşturur, iletişim kampanyalarını planlar ve şirketinizin sadakat programını yönetirsiniz. Mesajı alanlarla aynı koşullarda alışveriş yapabilen ama mesajı almayan müşterileri karşılaştırır, kampanyanın getirdiği ek satışı ve iadelerden sonra kalan katkıyı görürsünüz.

*Mobilya A.Ş., M2 sandalye kampanyası, tutarlar, puanlar ve sonuçlar örnektir.*

## 01 · Bir yıldır gelmeyen müşterilerimden kimlere yazabilirim?

Antalya mağazasıyla e-ticaret sitenizi seçin. Daha önce M2 sandalye almış ve son 12 ayda alışveriş yapmamış 1.200 müşteri var. SMS’i seçtiğinizde ilk gördüğünüz sayı **700 ulaşılabilir kişi**. Geri kalanların neden dışarıda kaldığını ilgili kayıttan inceleyebilirsiniz.

<img src="gorseller/pazarlama-kitle.svg" width="880" alt="1.200 kişiden 700’üne SMS gönderilebilir. 50 kişi ret vermiş, 400 kişinin onayı, 50 kişinin telefon numarası yok.">

Kitleyi tarihli bir sorgu olarak saklarsınız. Satış, iade, kanal, ürün grubu ve kişi kayıtlarına göre koşulları değiştirip sonucu yeniden hesaplayabilirsiniz. Aynı kişileri başka bir listeye kopyalamanız gerekmez. Kanalı değiştirdiğinizde erişebileceğiniz kişi sayısı da değişebilir.

[POS](pos.md), [E-Ticaret](e-ticaret.md) ve [Orbit](orbit.md) üzerinden gelen işlemler ERP’nin ticari çekirdeğinde buluşur. Kendi ERP’nizi kullanıyorsanız [Entegrasyon Merkezi](entegrasyon.md) verileri aynı ticari kayıtlara eşler.

<a id="olcum"></a>

## 02 · Kampanya satış getirdi mi, yoksa müşteriler zaten alacak mıydı?

Her kampanyada varsayılan olarak bir kontrol grubu ayrılır. Örnekte ulaşılabilir 700 kişinin %5’i, yani 35 kişi, aynı fiyat avantajından yararlanabilir ama mesajı almaz. Kalan 665 kişi kampanya grubundadır. Gönderimden önce ret veren 3 kişiyi çıkardığınızda 662 kişiye gönderim yapılır.

<img src="gorseller/pazarlama-olcum.svg" width="880" alt="30 günlük karşılaştırmada kampanya ve kontrol gruplarının büyüklükleri hesaba katıldığında tahmini ek satış 20 sandalye.">

30 gün sonra iki grubun kişi başına satışını karşılaştırırsınız. Kontrol grubunun alışveriş düzeyini kampanya grubunun büyüklüğüne uyarladığınızda, mesaj olmadan beklenen satışla gerçekleşen satış arasındaki fark **tahmini 20 ek sandalye**. Kitle küçükse veya fark anlamlı değilse sonuçta **Yeterli veri yok** görürsünüz.

Finans yetkiniz varsa iadeler, verilen puanların karşılığı ve maliyetler düşüldükten sonra kalan katkıyı da incelersiniz. Maliyeti eksik ürünler ayrıca işaretlenir ve maliyetleri sıfır kabul edilmez. İndirimin dönem satışına etkisini ayrıca [ERP’deki Kampanya etkisi](erp.md#fiyat) analizinden açarsınız.

## 03 · İndirimi nerede tanımlarım, mesajı nerede hazırlarım?

Fiyat sorumlusu ERP’de **KMP-01 · M2’de %10 indirim** kuralını tanımlar. Siz iletişim kampanyasında bu kuralı seçersiniz. İndirim oranı fiyat kuralından, önceki fiyat ERP’nin fiyat geçmişinden gelir. Mesaja elle rakam girmeniz gerekmez.

<img src="gorseller/pazarlama-kural.svg" width="880" alt="ERP fiyat avantajını belirler. Pazarlama ve Sadakat kitleyi, mesajı ve zamanı seçer. İletişim Merkezi gönderir.">

İletişim Merkezi’ndeki şablonu seçer, mesajı hazırlayıp kanalı, gönderim zamanını, sıklık sınırını ve sessiz saatleri belirlersiniz. Tek seferlik duyuruların yanında hoş geldin, yeniden kazanım ve puan süresi hatırlatmalarını da kurabilirsiniz. Şirketinize özel çok adımlı akışları [Rebirth Otomasyon](otomasyon.md) ile yönetirsiniz.

**Kuponlar.** Kişiye özel veya tek kullanımlık kodlar üretir, dağıtır ve hangi satışta kullanıldığını izlersiniz. Kasada veya sitede indirimi ERP uygular. Satış satırından uygulanan fiyat kuralına ve kampanyaya dönebilirsiniz.

**Bayiler.** Yeni koleksiyonu duyurur, katalog paylaşabilirsiniz. Ön onay koşulunu ülke paketi belirler. Retleri her gönderimde kontrol eder, her iletide ret yolu sunarsınız. Bayi kitlesini bayinin kendi satış fiyatına göre kuramazsınız. Bayi primi, puanı ve teşviki bu programa dahil değildir. Birebir fırsat ve teklif sürecini [CRM’de](crm.md) izlersiniz.

<a id="puan"></a>

## 04 · Müşteri puanını sorduğunda kasada ne görürüm?

Müşterinin bugün harcayabileceği puanı, henüz bekleyen kazanımlarını ve yakında süresi dolacak tutarı ayrı görürsünüz. Süresi yaklaşan puan, kullanılabilir bakiyenin içindedir. Bir hareketi açtığınızda kaynak satış satırını, iadeyi, süre sonunu veya elle yapılan düzeltmeyi bulursunuz.

<img src="gorseller/pazarlama-puan.svg" width="880" alt="Puan defterinde 100 puan bekliyor. Harcanabilir 240 puanın 60’ının süresi yaklaşıyor. Her tutarın kaynağı görülebilir.">

Satışta kazanılan puan şirketin belirlediği iade süresi dolunca harcanabilir olur. Kasada veya sitede puan kullandığınızda Pazarlama ve Sadakat bakiyeyi doğrular ve kullanılan puanı düşer. **Kademe puanı** ayrı izlenir. Kademe düşmeden önce müşteriye bilgi verilir.

ERP, kullanılan puanı satış belgesinde gösterir ve muhasebeleştirir. Dağıtılan, harcanan ve süresi dolan puanların tutarları ERP muhasebesine kaynak olur.

## 05 · Müşteri ürünü iade ederse puanına ne olur?

10.000 TL’lik satışta 100 puan kazanıldı. Müşteri aynı satış satırının 4.000 TL’lik bölümünü iade ettiğinde o satırdan kazanılan puanın %40’ı geri alınır. İlk kaydı ve iadeye bağlı yeni hareketi birlikte görürsünüz.

<img src="gorseller/pazarlama-iade.svg" width="880" alt="Satış artı 100 puan, kısmi iade eksi 40 puan. Bu satıştan kalan kazanım 60 puan.">

Puan defterinden hareket silinmez. Düzeltme yeni bir hareketle yapılır. Müşteri puanı önceden harcadıysa şirketin seçtiği politika uygulanır. Bakiye eksiye düşebilir veya karşılığı iade tutarından düşülebilir. Politika seçilmemişse sistem kendiliğinden seçim yapmaz.

<a id="izin"></a>

## 06 · Müşteri “Bana artık mesaj atmayın” derse ne olur?

Müşteri SMS kanalında ret verdiği anda şirketinizin o kanaldaki bütün ticari iletileri durur. Önceden onaylanmış kampanyalar da buna dahildir. Tanıtım içermeyen teslimat bildirimi devam edebilir.

<img src="gorseller/pazarlama-ret.svg" width="880" alt="SMS reddi sonrası indirim duyurusu durur. Tanıtımsız teslimat bildirimi gönderilebilir.">

[CMS](cms.md), E-Ticaret ve POS üzerinden topladığınız kanal bazlı ticari ileti onayları ve retler [Kişi ve Kuruluş Hizmeti’nde](../platform/kisi-ve-kurulus.md) kaynak, metin sürümü ve zamanıyla tutulur. Kişisel veriler için verilen açık rıza ayrı kaydedilir. Birini vermek diğerini sağlamaz. Ülkeye özgü izin sistemi ve süreleri ülke paketinden gelir.

Şablonu **ticari** veya **bilgilendirme** olarak işaretlersiniz. Teslimat, puan bakiyesi veya abonelik yenileme bildirimine tanıtım eklenemez. AI Asistan tanıtım ifadesini işaretler, ileti niteliğine insan karar verir. [İletişim Merkezi](iletisim.md) gönderim anında izin ve ret durumunu yeniden kontrol eder.

**Arkadaşını getir** daveti, davet edilen kişiye pazarlama iletisi gönderme izni vermez. Önce o kişinin kendi aydınlatma ve onay adımları tamamlanır.

## 07 · Toplu gönderimi kim onaylar, liste değişirse ne olur?

[Karar ve Onay](../platform/karar-ve-onay.md#teyit) ekranında başka bir yetkili mesajı, gönderen hesabı ve alıcı kapsamını inceler. Kontrol grubu gönderim dışında kalır. Onaylanan kapsam sonradan daralabilir.

<img src="gorseller/pazarlama-onay.svg" width="880" alt="665 alıcı onaylandı. Üç ret sonrası 662 alıcı için onay geçerli. Listeye 40 yeni kişi eklemek yeniden onay gerektirir.">

Yalnızca kişi çıkarsa kalan alıcılar için onay geçerlidir. Yeni bir alıcı eklendiğinde, toplam sayı azalmış olsa bile, genişleyen kapsam yeniden onaya gider. Ajan kendi önerdiği gönderimi onaylayamaz.

## 08 · İki şirketimin müşterilerini birlikte görebilir miyim?

Grup yöneticisi olarak şirketlerin kampanya sonuçlarını salt okunur biçimde karşılaştırırsınız. Bu görünüm kişi listelerini açmaz. Her kitle, kampanya, üyelik ve puan hareketi tek bir şirkete aittir.

<img src="gorseller/pazarlama-sirket.svg" width="880" alt="Grup ekranı iki şirketin sonuçlarını karşılaştırır. Müşteri listesi açılmaz ve puanlar şirketler arasında taşınmaz.">

Aynı telefon numarasıyla iki şirkete üye olan müşteri için ayrı üyelikler tutulur. Puanı veren şirket yükümlülüğü üstlenir. Mobilya A.Ş.’de kazanılan puan Tasarım A.Ş. mağazasında harcanamaz.

## 09 · Yapay zekâ hangi müşterilere ulaşmamı öneriyor ve neden?

[AI Asistan](../platform/ai-asistan.md) M2 alan ve bir yıldır dönmeyen müşterileri önerdiğinde dayandığı satış ve iade kayıtlarını açabilirsiniz. Önerilen mesajı ve gerekçesini birlikte incelersiniz. Yalnızca görmeye yetkili olduğunuz kişiler öneriye girer.

<img src="gorseller/pazarlama-asistan.svg" width="880" alt="Öneri M2 satış geçmişine dayanıyor. Yeniden alım zamanı tahmin olarak işaretli. Alıcıların ve mesajın incelenmesi insanda.">

Kayıp riski ve beklenen yeniden alışveriş zamanı **Tahmin** etiketi taşır. Veri yetersizse gösterilmez. Alışverişlerden sağlık, inanç veya yaşam durumu çıkarımı yapılmaz. Ajan kayıtları yorumlayarak alıcı seçtiğinde veya dışarıya gidecek metni yazdığında gönderim insan onayı bekler.

## 10 · İnternet bağlantısı olmayan mağazamda sadakat programı kurabilir miyim?

Evet. Kapalı ağda mağaza içi kampanya bilgisini kasada açar, puan kazandırır, kullandırır ve bakiyeyi fişte gösterirsiniz. Dışarıya ileti gitmez. Gönderim engellendiğinde nedenini görürsünüz. İleti sessizce kuyrukta beklemez.

| İşlem | Bağlı | Kısıtlı | Kapalı ağ |
|---|---|---|---|
| Kitle kurma | Gönderimde izin doğrulanır | Kitle kurulur, dış izin “Doğrulanamadı” görünür | Kitle kurulur, dış doğrulama yoktur |
| Ticari ileti | İletişim Merkezi üzerinden | Gönderilmez | Gönderilmez |
| Bilgilendirme | İzinli kanaldan | Profil ve kurum izin veriyorsa | Yalnızca yerel ağ |
| Kasada puan kazanma, harcama ve bakiye | Var | Var | Var |
| Kontrol grubu ve ölçüm | Var | Var | Var |
| Yapay zekâ | İzinli model | Yerel model varsa | Yerel model varsa |

[Ürün haritası](../README.md) · [ERP fiyat kuralları](erp.md#fiyat) · [İletişim Merkezi](iletisim.md) · [Rebirth Otomasyon](otomasyon.md)
