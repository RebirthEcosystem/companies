# Rebirth Otomasyon

**İş akışlarınızı kod yazmadan kurun.**

26 Aralık 2026

**Rebirth Otomasyon, kaynak ile hedef arasındaki işleyişi yönetir.** Akışı başlatan olayı veya zamanı seçer, hangi koşulda hangi uygulamanın ne yapacağını belirlersiniz. Görsel tasarımcıda uygulama işlemlerini, yapay zekâ ajanlarını ve insan onaylarını birbirine bağlar, her adımın sonucunu izlersiniz.

**Standart kurallar uygulamanızda, özel akışlar Rebirth Otomasyon’da.** ERP’de iskonto sınırını, Destek Masası’nda hizmet süresini tanımlarsınız. Rebirth Otomasyon ile örneğin sınırı aşan teklife özel bir inceleme adımı eklersiniz. Ortak [Otomasyon hizmeti](../platform/hizmetler.md) kuralları yürütür ve kararları tek yerde izler. Standart uygulama onayları için ayrıca Rebirth Otomasyon satın almanız gerekmez.

Ticari akışın saatini ve çalıştırma geçmişini burada yönetirsiniz. [Zamanlayıcı ve iş kuyruğu](../platform/olay-ve-isleme-altyapisi.md) arka planda çalışır. Teknik işlerin ve hata kuyruğunun takibi [Sistem Sağlığı](../platform/sistem-sagligi.md) ve [Node Admin](../platform/node-admin.md) üzerinden yapılır.

<img src="gorseller/otomasyon-akis.svg" width="720" alt="Destek hattından gelen mesajı ajan inceliyor. Her iki yolun hedefi Rebirth Destek Masası. Teknik destek ve ön inceleme yolları ekip bildirimi, yanıt taslağı ve temsilci adımında birleşiyor.">

## Kaynaktan hedefe bir iş akışı

Bu örnekte **kaynak** destek mesajlaşma hattı, **hedef** Rebirth Destek Masası’dır. Şirket doğrulandıktan sonra ajan mesajın konusunu önerir. Otomasyon, teknik sorunları [Destek Masası](destek-masasi.md) içindeki Teknik Destek ekibine, diğer mesajları ön inceleme ekibine yönlendirir.

Görsel akış tasarımcısında adımları katalogdan sürükleyip iki yolu aynı noktada birleştirin. İlgili ekibe bildirim gitsin, ajan yanıt taslağı hazırlasın ve temsilci metni inceleyip müşteriye göndersin.

## Katalogdan kural oluşturun

Tekrarlanan bir iş için önce **ne zaman**, sonra **hangi koşulda**, son olarak **ne yapılacağını** seçin. Katalogda uygulamalarınızın sunduğu işlemleri bulursunuz. Her sabah aynı kontrolü çalıştırabilir veya stok hareketi kaydedildiği anda harekete geçebilirsiniz.

<img src="gorseller/otomasyon-katalog.svg" width="720" alt="Her iş günü 08.30’da Otomasyon, ERP’de ana depodaki M2 sandalye stokunu kontrol eder. Stok 20 adedin altındaysa ve açık satın alma talebi yoksa yeni talep oluşturur.">

Akışa **Bekle** adımı koyup “üç gün sonra yeniden bak” diyebilirsiniz; bekleme bitince koşullar yeniden kontrol edilir. Bir adım **Olmazsa** ne yapılacağını da siz seçersiniz. Sonucu belirsiz adım başarısız sayılmaz, incelemeye düşer. Akışı elle de başlatabilir, önceki sürümünü yeni taslak olarak açabilirsiniz.

### ERP’de aynı ürün ve depo için tek açık satın alma talebi

Mobilya A.Ş. her iş günü saat 08.30’da ana depodaki M2 sandalye stokunu kontrol ediyor. [ERP](erp.md) üzerinde belirlenen stok sınırı 20 adettir. Kullanılabilir miktar 18 adede düştüğünde kural açık satın alma taleplerine bakar.

Ana depodaki M2 sandalye için açık bir satın alma talebi varsa akış durur. Yoksa Otomasyon ERP’de bir satın alma talebi oluşturur. Ertesi sabah stok hâlâ düşükse önceki talep açık kaldığı sürece yenisi açılmaz.

## Otomasyon kimin adına çalışır?

Pazartesi sabahı saat 09.00’da tahsilat kontrolü başlayacak. Kuralı Deniz oluşturdu, takibini finans ekibi yapıyor. Akış, Mobilya A.Ş.’nin bu iş için yetkilendirdiği **Tahsilat hizmeti** ile çalışıyor. Deniz’in bilgisayarının açık olması gerekmiyor.

<img src="gorseller/otomasyon-kimlik.svg" width="720" alt="Akışı Deniz Yılmaz oluşturdu. Finans ekibi sorumlu. İşlem Mobilya A.Ş. adına Tahsilat hizmetinin izinleriyle yürütülüyor.">

| Çalışma biçimi | Yetki nereden gelir? | Kişi ayrıldığında ne olur? |
|---|---|---|
| **Benim adıma** | İşlem anında geçerli kişisel yetkilerinizden. | Şirket erişiminiz kapandığında o şirkette adınıza çalışan iş durur. |
| **Şirket adına** | Adı ve izinleri yöneticinin görebildiği kurumsal hizmet kimliğinden. | Oluşturan kişinin ayrılması tek başına işi durdurmaz. Gerekli izinler ve bağlantılar geçerliyse iş sürer. |

Kişisel yetkiler kendiliğinden şirket yetkisine dönüşmez. Kurumsal akışlarda [şirket bağlantılarını](baglantilarim.md) seçin. Kişisel bir bağlantı kullanırsanız kurulumda, kişi ayrıldığında hangi adımın duracağı gösterilir. Akış sorumlusuz kalırsa [Yönetim Merkezi](yonetim.md) devir bekleyen işi ve sağlık uyarısını gösterir.

**İşin şirketi sabit kalır. Rebirth işlem anında yetkiyi yeniden kontrol eder.** Zamanlanmış işte şirket kuraldan gelir. Olayla başlayan işte doğrulanmış kaynak şirketin kural kapsamına girmesi gerekir. Aynı şablonu beş şirkette kullanabilirsiniz. Her çalıştırma yalnızca ilgili şirketin izinleriyle yürür. Kuralı oluşturan kişinin sonradan seçtiği şirket, kuyruktaki işi etkilemez. Akışın onay koşullarını kural ve şirket politikası belirler.

[Gece banka hareketlerini alan akış](../platform/gizli-anahtarlar.md) için yetkili şirket bağlantısını seçersiniz. Akış tanımına banka parolası yazmazsınız. Teknik anahtar yenilendiğinde bağlantı aynı kalır. [AI Identity](ai-identity.md) ile yönetilen bir web oturumunun izinleri bu bağlantıya taşınmaz.

## Tek ekip, farklı şirketler

Bir holdingin şirketlerine ayrı ekipler kurabilir veya hepsine tek bir [Destek Masası](destek-masasi.md) üzerinden hizmet verebilirsiniz. Bağlantıyı kurarken şirketi ve varsayılan ekibi seçersiniz. Otomasyon, talebin konusuna göre aynı şirket içinde farklı bir departmana yönlendirme yapar.

<img src="gorseller/otomasyon-yonlendirme.svg" width="720" alt="İnşaat, yazılım ve fintech şirketlerinin dört kanalı aynı ekipte farklı departmanlara yönleniyor. Holdingin genel hattına gelen mesaj, şirket doğrulanana kadar ön kabulde bekliyor.">

### Şirketi bağlantıdan, ekibi konudan belirleyin

Döşemealtı projesi için [web formundan](cms.md#formlar) gelen fiyat sorusu İnşaat A.Ş.’nin satış ekibine, özel müşteri panelinden gelen hata bildirimi Yazılım A.Ş.’nin teknik ekibine gider. Müşteriye şirket sorulmaz. Temsilci yalnızca yetkili olduğu talepleri şirket rozetleriyle görür. Başka bir talebe geçtiğinde her kayıt kendi şirketinin erişim kurallarıyla açılır.

Fintech A.Ş.’ye bağlı mesajlaşma hattında şirketi bağlantı belirler. “Havale itirazı” ifadesi yalnızca İşlem İtirazı ekibinin seçiminde kullanılır.

**Şirket doğrulanamıyorsa** mesaj ön kabulde bekler. Örneğin holdingin genel hattına aynı mesaj geldiğinde şirketlerin müşteri geçmişi kapalı kalır. Ajan, mesaj metninden bir ekip önerebilir. Bu öneri müşteri kimliğini doğrulamaz ve şirket kayıtlarına erişim sağlamaz. Yetkili temsilci hedef şirketi doğrulayıp talebi ilgili ekibe aktarır.

## Yapay zekâ ajanını akışa ekleyin

[Rebirth AI](../platform/rebirth-ai.md) görev için izin verilen kaynak ve araçları sunar. [İşlem Zinciri](../platform/denetim.md) ajanın önerisini, onayı ve şirket adına yürütülen işlemi birbirine bağlar.

Bir mesajın konusunu belirlemek, içeriğini özetlemek veya yanıt hazırlamak için akışa bir ajan ekleyin. Hangi bilgileri kullanabileceğini ve çıktısının sonraki adımı nasıl etkileyeceğini belirleyin. Ajan, yalnızca ilgili şirket için yetkili olduğu kaynaklara erişir.

<img src="gorseller/otomasyon-ajan.svg" width="720" alt="Yazılım A.Ş. müşterisinin PDF sorununa teknik destek öneren ajan, yeni oluşturulan 1048 numaralı talep için temsilcinin inceleyeceği bir yanıt hazırlıyor.">

### Temsilciye hazır bir taslak sunun

Yazılım A.Ş.’nin mesajlaşma hattına “Güncellemeden sonra faturayı PDF olarak kaydedemiyorum” mesajı geldi. Bağlantı, talebin hangi şirkete ait olduğunu belirler. Ajan, yalnızca bu şirketin izin verdiği kaynakları kullanarak Teknik Destek ekibini önerir.

Bu örnekte Destek Masası, mesajı mevcut bir taleple eşleştiremez. Otomasyonun yönlendirmesiyle **yeni bir teknik destek talebi oluşturur (#1048)**. Ajan eksik sürüm bilgisini soran bir taslak hazırlar. Temsilci taslağı inceleyip gönderir.

Müşteri aynı konuşmada sürüm bilgisini gönderdiğinde Destek Masası yanıtı **mevcut talebe (#1048) ekler**. İkinci bir talep açılmaz.

**Yanıt hazırlama yetkisi, müşteriye mesaj gönderme yetkisi vermez.**

Bir [AI Mail](ai-mail.md#gelen-e-postadan-iş-kaydına) iletisinde “siparişi hemen onayla” yazması akışa yeni bir yetki vermez. Yazışmadan önerilen ticari kayıt hedef uygulamada yetkili kişinin kararını bekler. Banka bilgisi değişikliği ve ödeme talimatı otomatik işleme alınmaz.

## Hangi gönderim otomatik yapılır?

Akışı kurarken üç soruyu yanıtlayın. **Ne gönderilecek? Kime? Ne zaman?** Önceden onaylanmış bir şablon kullansanız bile alıcıyı seçmek için ajan müşteri yazışmalarını yorumluyorsa gönderim başlangıçta insan kararı bekler. Bu adımı ajana tamamen bırakmak veya bir koşula bağlamak işletmenin kararıdır.

| Örnek | Gönderim kararı |
|---|---|
| Kargo çıkışı kaydedilince sipariş sahibine onaylı takip mesajı | Önceden yetkilendirilmiş kural otomatik gönderebilir. |
| Vadesi 15 günden fazla geçmiş, açık bakiyesi 10.000 TL üzerinde, itirazı olmayan ve son 7 günde hatırlatma almayan müşterilere onaylı şablon | Alıcı, içerik ve zaman kesin kurallarla belirlenmişse ve şirket izin verdiyse otomatik gönderilebilir. |
| Ajan ödeme sözlerini ve yazışmaları yorumlayarak alıcı öneriyor | Başlangıçta yetkili kişi alıcıları ve gönderilecek iletileri birlikte inceler. |
| Alıcılar belli, yanıtı ajan yazıyor | Dış gönderim başlangıçta insan onayı bekler. İşletme bu yetkiyi ajana verebilir; ticari veya mali taahhüt için ajanın ilgili işlem izni de gerekir. |

## Toplu karar ekranı

Otomasyon, tahsilat akışındaki önerileri [ortak toplu karar ekranına](../platform/karar-ve-onay.md#toplu-karar-ekranı) getirir. Satın alma taleplerini ERP’de incelerken de aynı ekranı kullanabilirsiniz.

Pazartesi sabahı ajan 248 müşterinin açık bakiyelerini ve yazışmalarını inceler. **37 müşteriye hatırlatma önerir.** Ödeme sözü bulunan 12 müşteriyi bekletir; 25 Aralık’ta ödeyeceğini yazan Murat İnşaat bunlardan biridir. Açık itirazı olan 8 müşteriyi incelemeye ayırır. Kalan 191 müşteri için işlem gerekmez.

<img src="gorseller/otomasyon-toplu-karar.svg" width="720" alt="248 müşteriden 37’si için toplam 1.284.500 TL açık bakiye var. Antalya Mobilya ve Ardıç Restoran seçili. İkisinin toplamı 173.000 TL.">

**Önerinin nedenini açın.** Deniz Ticaret’in itirazına bağlı kaydı, Akdeniz Gıda’nın ödeme sözü verdiği e-postayı veya bir müşterinin son tahsilatını inceleyin. İstisnaları bekletebilir, seçimden müşteri çıkarabilir veya incelemeyi erteleyebilirsiniz.

### İki müşteriyi seçin, iki ayrı iletiyi görün

Antalya Mobilya ve Ardıç Restoran’ı seçtiğinizde 37 önerinin içinden yalnızca bu iki gönderim önizlemeye gelir. Gönderen şirket ve hesabı, alıcı adreslerini, şablon sürümünü, ekleri ve her müşteriye özel metni kontrol edin.

<img src="gorseller/otomasyon-toplu-onay.svg" width="720" alt="Mobilya A.Ş. finans hesabından Antalya Mobilya’ya 48.000 TL ve Ardıç Restoran’a 125.000 TL için iki ayrı hatırlatma hazırlanıyor.">

**2 iletiyi onayla** komutu yalnızca gördüğünüz iki gönderimi kapsar. Diğer 35 öneri için izin vermez. Her müşteriye kendi iletisi gider. Bu karar bir sonraki pazartesiye taşınmaz.

Aynı ekranı satın alma önerileri, stok tamamlama, destek taleplerini sınıflandırma ve sözleşme yenileme gibi işlerde de kullanırsınız. Her işlem kendi şirketinin yetki ve onay sınırlarında kalır.

*Bu örnekteki şirketler, tutarlar ve eşikler temsili değerlerdir.*

## Onay gereken adımları belirleyin

Rutin kontrolleri otomatik çalıştırın. Şirketinizin onay istediği bir adıma gelindiğinde akış durur. Yetkili kişi işlem önizlemesinde hangi kaydın etkileneceğini, kime ulaşılacağını ve onay verdiğinde ne olacağını görür.

[ERP’nin akşam faturalaması](erp.md#ajan) gibi önceden yetkilendirilmiş adımlarda sistem önce koşulları doğrular. Ek onay gerekmiyorsa işlem doğrudan tamamlanır. Bir ajan sizin adınıza istisna talep ederse [bağımsız onayı](../platform/karar-ve-onay.md#teyit) başka bir yetkili verir. İnsan kararı gereken adımı ikinci bir ajan tamamlayamaz.

<img src="gorseller/otomasyon-onay.svg" width="720" alt="F-2048 için hazırlanan ödeme hatırlatması, alıcı adresi ve son bakiye kontrolüyle finans sorumlusunun onayını bekliyor.">

### İtiraz varsa farklı bir yol izleyin

Bir faturanın vadesi geçtiğinde önce açık bakiyeyi ve müşterinin itirazlarını kontrol edin. Açık bir itiraz varsa temsilciye inceleme görevi atayın. İtiraz yoksa ödeme hatırlatmasını finans sorumlusuna sunun.

[Bildirim Merkezi](bildirim.md) onay bekleyen işi ilgili kişiye duyurur. Bildirimi okumak akışı ilerletmez. Finans sorumlusu onay verdiğinde Otomasyon son kontrolleri yapar. Koşullar hâlâ geçerliyse e-postayı [İletişim Merkezi](iletisim.md) gönderir ve teslim sonucunu izler.

### Onaycı yoksa ne olur?

[Otomasyon hizmeti](../platform/hizmetler.md) işi yetkili onaycıya atar. Onaycı işi [İşlerim](../platform/islerim.md) listesinde görür. [Bildirim Merkezi](bildirim.md) atamayı haber verir. Onaycı uygun değilse vekâletin süresi, kapsamı ve işlem limiti kontrol edilir. Uygun vekil yoksa yöneticiye atama bildirimi gider. Atanan yetkili kişi aynı işi inceler. Atama veya karar zamanında gelmezse tanımlı süre politikası uygulanır. **Sürenin dolması onay sayılmaz.**

### Onaydan sonra koşullar değişirse

Onay, incelediğiniz içeriğe ve dayandığı bilgilere bağlıdır. Alıcı, gönderen hesap, içerik, tutar, ek, şirket kapsamı, kaynak kayıt veya yetki değişirse eski onayla işlem yapılmaz. Rebirth değişen bilgileri önceki değerleriyle birlikte gösterir. Kaynak güncellenir, işlem hâlâ gerekiyorsa ve yetki geçerliyse yeni önizleme [yeniden onaya sunulur](ai-mail.md).

## Her adımın sonucunu izleyin

Çalıştırma geçmişinde bir kuralı neyin başlattığını, hangi koşulun sağlandığını, kimin onay verdiğini ve son adımın neden çalıştığını veya durduğunu görürsünüz. Her çalıştırmayı ilgili şirket ve kayıt üzerinden inceleyebilirsiniz.

<img src="gorseller/otomasyon-gecmis.svg" width="720" alt="Finans sorumlusu 10.16’da onay veriyor. 10.17’de ödeme kaydedildiği için 10.18’de hatırlatma durduruluyor.">

### Tekrar denemeden önce

Akışın her adımı [kendi tekrar politikasını](../platform/olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır) taşır. Tahsilat hatırlatmasının teslimi belirsiz kalırsa Rebirth önceki gönderimi, açık bakiyeyi, itirazları ve onayı kontrol eder. Koşullar değişmişse eski onayla yeniden göndermez. Önceki teslim doğrulanırsa yeni bir hatırlatma göndermez.

### Onaydan sonra ödeme gelirse

F-2051 için finans sorumlusu saat 10.16’da onay verdi. Bir dakika sonra ödeme ERP’ye işlendi. Otomasyon gönderim öncesi kaydı yeniden okuduğunda bakiyenin kapandığını gördü. Önceki onay geçerliliğini yitirdi ve müşteri gereksiz bir ödeme hatırlatması almadı.

**Kontrol sizde kalır.** Akışı duraklatabilir, hangi şirket adına ve hangi kimlikle çalıştığını görebilirsiniz. Bir adım ilerlemediğinde çalıştırma geçmişi eksik yetkiyi, bekleyen onayı veya değişen koşulu gösterir.

---

[Rebirth Business](../README.md) · [Destek Masası](destek-masasi.md) · [Bildirim Merkezi](bildirim.md) · [İletişim Merkezi](iletisim.md)
