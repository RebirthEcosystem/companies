# Rebirth Otomasyon

**İş akışlarınızı kod yazmadan kurun.**

20 Aralık 2026 · [Ürün tanıtımı PDF](otomasyon.pdf)

**Rebirth Otomasyon, kaynak ile hedef arasındaki işleyişi yönetir.** Akışı başlatan olayı veya zamanı seçer, hangi koşulda hangi uygulamanın ne yapacağını belirlersiniz. Görsel tasarımcıda uygulama işlemlerini, yapay zekâ ajanlarını ve insan onaylarını birbirine bağlar, her adımın sonucunu izlersiniz.

<img src="gorseller/otomasyon-akis.svg" width="720" alt="WhatsApp destek hattından gelen mesajı ajan inceliyor. Her iki yolun hedefi Rebirth Destek Masası. Teknik destek ve ön inceleme yolları ekip bildirimi, yanıt taslağı ve temsilci adımında birleşiyor.">

## Kaynaktan hedefe bir iş akışı

Bu örnekte **kaynak** WhatsApp destek hattı, **hedef** Rebirth Destek Masası’dır. Şirket doğrulandıktan sonra ajan mesajın konusunu önerir. Otomasyon, teknik sorunları [Destek Masası](destek-masasi.md) içindeki Teknik Destek ekibine, diğer mesajları ön inceleme ekibine yönlendirir.

Görsel akış tasarımcısında adımları katalogdan sürükleyip iki yolu aynı noktada birleştirin. İlgili ekibe bildirim gitsin, ajan yanıt taslağı hazırlasın ve temsilci metni inceleyip müşteriye göndersin.

## Katalogdan kural oluşturun

Tekrarlanan bir iş için önce **ne zaman**, sonra **hangi koşulda**, son olarak **ne yapılacağını** seçin. Katalogda uygulamalarınızın sunduğu işlemleri bulursunuz. Her sabah aynı kontrolü çalıştırabilir veya stok hareketi kaydedildiği anda harekete geçebilirsiniz.

<img src="gorseller/otomasyon-katalog.svg" width="720" alt="Her iş günü 08.30’da Otomasyon, ERP’de ana depodaki M2 sandalye stokunu kontrol eder. Stok 20 adedin altındaysa ve açık satın alma talebi yoksa yeni talep oluşturur.">

### ERP’de aynı ürün ve depo için tek açık satın alma talebi

Mobilya A.Ş. her iş günü saat 08.30’da ana depodaki M2 sandalye stokunu kontrol ediyor. [ERP](erp.md) üzerinde belirlenen stok sınırı 20 adettir. Kullanılabilir miktar 18 adede düştüğünde kural açık satın alma taleplerine bakar.

Ana depodaki M2 sandalye için açık bir satın alma talebi varsa akış durur. Yoksa Otomasyon ERP’de bir satın alma talebi oluşturur. Ertesi sabah stok hâlâ düşükse önceki talep açık kaldığı sürece yenisi açılmaz.

## Tek ekip, farklı şirketler

Bir holdingin şirketlerine ayrı ekipler kurabilir veya hepsine tek bir [Destek Masası](destek-masasi.md) üzerinden hizmet verebilirsiniz. Bağlantıyı kurarken şirketi ve varsayılan ekibi seçersiniz. Otomasyon, talebin konusuna göre aynı şirket içinde farklı bir departmana yönlendirme yapar.

<img src="gorseller/otomasyon-yonlendirme.svg" width="720" alt="İnşaat, yazılım ve fintech şirketlerinin dört kanalı aynı ekipte farklı departmanlara yönleniyor. Holdingin genel hattına gelen mesaj, şirket doğrulanana kadar ön kabulde bekliyor.">

### Şirketi bağlantıdan, ekibi konudan belirleyin

Döşemealtı projesi için web formundan gelen fiyat sorusu İnşaat A.Ş.’nin satış ekibine, özel müşteri panelinden gelen hata bildirimi Yazılım A.Ş.’nin teknik ekibine gider. Müşteriye şirket sorulmaz. Temsilci yalnızca yetkili olduğu talepleri şirket rozetleriyle görür. Başka bir talebe geçtiğinde her kayıt kendi şirketinin erişim kurallarıyla açılır.

Fintech A.Ş.’ye bağlı WhatsApp hattında şirketi bağlantı belirler. “Havale itirazı” ifadesi yalnızca İşlem İtirazı ekibinin seçiminde kullanılır.

**Şirket doğrulanamıyorsa** mesaj ön kabulde bekler. Örneğin holdingin genel hattına aynı mesaj geldiğinde şirketlerin müşteri geçmişi kapalı kalır. Ajan, mesaj metninden bir ekip önerebilir. Bu öneri müşteri kimliğini doğrulamaz ve şirket kayıtlarına erişim sağlamaz. Yetkili temsilci hedef şirketi doğrulayıp talebi ilgili ekibe aktarır.

## Yapay zekâ ajanını akışa ekleyin

Bir mesajın konusunu belirlemek, içeriğini özetlemek veya yanıt hazırlamak için akışa bir ajan ekleyin. Hangi bilgileri kullanabileceğini ve çıktısının sonraki adımı nasıl etkileyeceğini belirleyin. Ajan, yalnızca ilgili şirket için yetkili olduğu kaynaklara erişir.

<img src="gorseller/otomasyon-ajan.svg" width="720" alt="Yazılım A.Ş. müşterisinin PDF sorununa teknik destek öneren ajan, yeni oluşturulan 1048 numaralı talep için temsilcinin inceleyeceği bir yanıt hazırlıyor.">

### Temsilciye hazır bir taslak sunun

Yazılım A.Ş.’nin WhatsApp hattına “Güncellemeden sonra faturayı PDF olarak kaydedemiyorum” mesajı geldi. Bağlantı, talebin hangi şirkete ait olduğunu belirler. Ajan, yalnızca bu şirketin izin verdiği kaynakları kullanarak Teknik Destek ekibini önerir.

Bu örnekte Destek Masası, mesajı mevcut bir taleple eşleştiremez. Otomasyonun yönlendirmesiyle **yeni bir teknik destek talebi oluşturur (#1048)**. Ajan eksik sürüm bilgisini soran bir taslak hazırlar. Temsilci taslağı inceleyip gönderir.

Müşteri aynı konuşmada sürüm bilgisini gönderdiğinde Destek Masası yanıtı **mevcut talebe (#1048) ekler**. İkinci bir talep açılmaz.

**Yanıt hazırlama yetkisi, müşteriye mesaj gönderme yetkisi vermez.**

## Onay gereken adımları belirleyin

Rutin kontrolleri otomatik çalıştırın. Şirketinizin onay istediği bir adıma gelindiğinde akış durur. Yetkili kişi işlem önizlemesinde hangi kaydın etkileneceğini, kime ulaşılacağını ve onay verdiğinde ne olacağını görür.

<img src="gorseller/otomasyon-onay.svg" width="720" alt="F-2048 için hazırlanan ödeme hatırlatması, alıcı adresi ve son bakiye kontrolüyle finans sorumlusunun onayını bekliyor.">

### İtiraz varsa farklı bir yol izleyin

Bir faturanın vadesi geçtiğinde önce açık bakiyeyi ve müşterinin itirazlarını kontrol edin. Açık bir itiraz varsa temsilciye inceleme görevi atayın. İtiraz yoksa ödeme hatırlatmasını finans sorumlusuna sunun.

[Bildirim Merkezi](bildirim.md) onay bekleyen işi ilgili kişiye duyurur. Bildirimi okumak akışı ilerletmez. Finans sorumlusu onay verdiğinde Otomasyon son kontrolleri yapar. Koşullar hâlâ geçerliyse e-postayı [İletişim Merkezi](iletisim.md) gönderir ve teslim sonucunu izler.

## Her adımın sonucunu izleyin

Çalıştırma geçmişinde bir kuralı neyin başlattığını, hangi koşulun sağlandığını, kimin onay verdiğini ve son adımın neden çalıştığını veya durduğunu görürsünüz. Her çalıştırmayı ilgili şirket ve kayıt üzerinden inceleyebilirsiniz.

<img src="gorseller/otomasyon-gecmis.svg" width="720" alt="Finans sorumlusu 10.16’da onay veriyor. 10.17’de ödeme kaydedildiği için 10.18’de hatırlatma durduruluyor.">

### Onaydan sonra ödeme gelirse

F-2048 için finans sorumlusu saat 10.16’da onay verdi. Bir dakika sonra ödeme ERP’ye işlendi. Otomasyon gönderim öncesi kaydı yeniden okuduğunda bakiyenin kapandığını gördü. Önceki onay geçerliliğini yitirdi ve müşteri gereksiz bir ödeme hatırlatması almadı.

**Kontrol sizde kalır.** Kuralın hangi şirket adına, kimin verdiği yetkiyle çalıştığını görebilir ve kuralı duraklatabilirsiniz. Zamanlanmış işler ve ajanlar yalnızca açıkça tanımlanan yetkilerle çalışır. İşlem anında ilgili şirketteki izin yeniden kontrol edilir. Akışı başlatan kişi başka bir şirkete geçse bile bekleyen işin şirketi değişmez. Ajan ve otomasyon, çalışma şirketinden farklı bir şirket adına yeni belge oluşturmadan veya mali işlem yapmadan önce ilgili şirket için açık onay arar. Gerekli onay yoksa işlem bekler. Bir adım başarısız olduğunda çalıştırma kaydı, sorunun hangi işlemde yaşandığını ve nedenini gösterir.

---

[Rebirth Business](../README.md) · [Destek Masası](destek-masasi.md) · [Bildirim Merkezi](bildirim.md) · [İletişim Merkezi](iletisim.md)
