# Rebirth İletişim Merkezi

**E-posta, SMS ve mobil bildirimlerinizi gönderimden teslimata kadar izleyin.**

26 Aralık 2026

Rebirth İletişim Merkezi, tüm Rebirth uygulamalarının e-posta, SMS ve mobil bildirimlerini seçtiğiniz sağlayıcılar üzerinden gönderir. Şirketinizin gönderen kimliklerini, şablonlarını ve kullanım kotalarını tek yerden yönetirsiniz. Hangi iletinin teslim edildiğini, hangisinin beklediğini ve nerede müdahale gerektiğini görürsünüz.

<img src="gorseller/iletisim-gonderimler.svg" width="720" alt="ERP faturası teslim edildi, servis SMS’i sağlayıcı tarafından kabul edildi, görev uyarısı sırada ve teklif e-postası başarısız oldu">

## Gönderimleriniz tek listede

Müşteriniz faturanın ulaşıp ulaşmadığını soruyor. Belge numarasıyla gönderimi bulun. Aynı listeden [Destek Masası](destek-masasi.md) üzerinden gönderilen servis mesajını, [WORK](work.md) görev bildirimini ve [CRM fırsatından](crm.md#ilk-temas) gönderilen teklifin teslim durumunu izleyin. [AI Calendar daveti](ai-calendar.md#davet) katılımcıya ulaştığında teslim bilgisini burada görürsünüz. Bir görev bildiriminin okunması görevi tamamlamaz.

**Sırada** olan ileti gönderilmeyi bekler. **Kabul edildi** durumunda sağlayıcı isteği almıştır. **Teslim edildi** durumunda ilgili kanal teslimi doğrulamıştır. **Başarısız** kaydını açtığınızda sorunun nedenini ve hangi adımda oluştuğunu görürsünüz. **Belirsiz** durumunda sağlayıcının işlemi tamamlayıp tamamlamadığı henüz bilinmez.

## Sağlayıcıyı siz seçin

Rebirth’ün yönettiği iletişim paketlerini kullanın veya kendi sağlayıcı hesabınızı [Store](store.md) üzerinden bağlayın. Bu iki yolu aynı şirkette birlikte kullanabilirsiniz. Örneğin servis mesajlarını Rebirth SMS paketiyle gönderirken faturalarınızı kendi kurumsal e-posta adresinizden iletin.

<img src="gorseller/iletisim-saglayici.svg" width="720" alt="10.000 SMS paketinin 2.400’ü kullanıldı, 7.600 kaldı. Kurumsal e-posta sağlayıcısı bağlı.">

### Bakiyeyi ve bağlantıyı birlikte takip edin

**Bağlantılarım** bölümünde hesabın hangi şirkete ait olduğunu, hangi uygulamaların bağlantıyı kullanabildiğini ve bağlantının durumunu görürsünüz. Yetki verdiğiniz uygulamalar aynı sağlayıcı hesabını kullanır.

Örnekte ERP ve Destek Masası, 10.000 SMS’lik ortak paketten 2.400 ileti gönderdi. Şirketin kullanabileceği 7.600 SMS kaldı. Kendi sağlayıcınızı kullandığınız gönderimlerde ise o sağlayıcıyla yaptığınız anlaşmanın koşulları geçerlidir.

SMS sağlayıcısının API anahtarını [Gizli Anahtarlar](../platform/gizli-anahtarlar.md) korur. Yenilemeden önce bağlantıyı kullanan akışları, bekleyen mesajları ve kritik bildirimleri inceleyin. Gönderimler için çalışanların kişisel kasalarına erişim gerekmez.

### Kayıtlı elektronik posta

Hukuki sonuç doğuran yazışmalar için kayıtlı elektronik posta İletişim Merkezi’nin bir kanalıdır. Sağlayıcısını [Bağlantılarım](baglantilarim.md)’dan bağlarsınız, erişim bilgileri [Gizli Anahtarlar](../platform/gizli-anahtarlar.md)’da kalır. Gönderilen belgenin imzası, doğrulaması ve zaman damgası [ortak dosya hizmetindedir](../platform/dosya-hizmeti.md#imza), kanıt [Denetim](../platform/denetim.md)’e yazılır. [Sahiplik tablosu](../platform/hizmetler.md#imza)

### AI Mail üzerinden kurumsal gönderim

E-posta sağlayıcısı olarak [Rebirth AI Mail’i](ai-mail.md#kurumsal-gönderimde-hangi-hesap-kullanılır) seçebilirsiniz. Şirket, ilgili gönderim için hangi kurumsal adresin kullanılacağını açıkça belirler. Bir çalışanın kişisel kutusunu bağlaması bu adresi şirketin gönderici listesine eklemez. Yetkili hesap kullanılamıyorsa kişisel adrese geçilmez.

<img src="gorseller/mail-saglayici.svg" width="800" alt="F-2048, Mobilya A.Ş. için belirlenmiş kurumsal göndericiyle AI Mail üzerinden gönderiliyor.">

## Belgeden hazır iletiye

[ERP](erp.md) içinde bir faturayı açıp e-postayla göndermeyi seçin. İletişim Merkezi, faturanın sahibi olan şirketin yetkili gönderici adresini ve satış faturası şablonunu kullanır. Ortak listede son kullandığınız hesap başka bir şirkete aitse o hesaptan gönderim yapılmaz. Faturanın numarası konuya, müşterinin adresi alıcı alanına gelir. Belgenin PDF’si iletiye eklenir. Şablonun birden çok dili varsa alıcının diline uyan sürüm seçilir.

<img src="gorseller/iletisim-sablon.svg" width="720" alt="F-2048 faturası için gönderen, alıcı, satış faturası şablonu, ileti metni ve PDF eki">

### Her kanal için uygun içerik

E-postada açıklama ve dosya eki kullanabilir, SMS’te kısa bir servis bilgisi paylaşabilirsiniz. Mobil bildirimde ise kullanıcıyı ayrıntıları görmesi için ilgili uygulamaya yönlendirebilirsiniz.

İletişim Merkezi, F-2048’in hangi adresten gönderildiğini ve teslim sonucunu faturayla ilişkilendirir. Müşteri bu e-postaya yanıt verdiğinde yazışmayı bağlı posta kutunuzda [AI Mail](ai-mail.md) ile sürdürebilirsiniz.

## Ret geldiğinde hangi iletiler durur?

Her şablon için **ticari** veya **bilgilendirme** seçersiniz. Bilgilendirme şablonunda tanıtım bulunamaz. AI Asistan olası tanıtım ifadelerini gösterir. İletinin niteliğine insan karar verir.

İletişim Merkezi gönderim anında ilgili şirket ve kanal için [Kişi ve Kuruluş Hizmeti’ndeki](../platform/kisi-ve-kurulus.md) güncel izin ve ret kayıtlarını kontrol eder. SMS reddi o kanaldaki tüm ticari iletileri durdurur. Tanıtımsız teslimat bildirimi sürebilir. Kişisel veri açık rızası ticari ileti onayı yerine geçmez. [Pazarlama ve Sadakat](pazarlama-sadakat.md#izin) gönderim dışında kalan her kişi için gerekçeyi gösterir.

“Randevunuz yarın” bir [servis bilgilendirmesidir](servis-yonetimi.md#emir). Kampanya eklerseniz bilgilendirme şablonu ile gönderim durur. Tanıtım için ticari ileti izin ve kayıt kontrolleri uygulanır. Destek Masası ile Servis Yönetimi aynı ziyaret için iki ayrı mesaj göndermez. Kısıtlı ve kapalı ağda otomatik randevu ve yola çıkış iletileri gönderilmez.

### Adres artık çalışmıyorsa

Kalıcı olarak ulaşılamayan e-posta ve numaralar **Ulaşılamayan adresler** görünümünde nedeniyle toplanır. Bu, müşterinin iletiyi reddetmesinden ayrıdır. Adres düzeltilince gönderim sürer.

### İletilerimiz neden istenmeyen kutusuna düşüyor?

Gönderen kimliğinizin yanında **Doğrulandı**, **Bekliyor** veya **Bozuldu** yazar ve yapılacak adım gösterilir. Doğrulanmamış kimlikle gönderim başlamaz. Yanlış bir şablon fark ettiğinizde gönderimi duraklatırsınız; bekleyen iletiler sırada kalır.

## Şablon hangi durumda otomatik gönderilir?

Kargo kaydı oluştuğunda sipariş sahibine takip numarasını ileten kuralı düşünün. Alıcı, gönderici hesap, zaman ve onaylı şablon önceden belirlenmişse yetkili kural gönderimi otomatik başlatabilir.

Aynı şablonun kime gönderileceğine ajan yazışmaları yorumlayarak karar veriyorsa alıcılar önce [toplu karar ekranında](../platform/karar-ve-onay.md#toplu-karar-ekranı) incelenir. Ajanın yazdığı dış ileti de başlangıçta insan onayı bekler. Yetkili yönetici bu işleri ajana tamamen bırakabilir; o zaman ajan kendi izni ve sınırı içinde gönderir, her ileti [İşlem Zinciri’ne](../platform/denetim.md) yazılır. İletişim Merkezi, yalnızca verilen onayın veya yetkinin kapsadığı iletileri yetkili hesaptan gönderir. Alıcı değiştirildiğinde veya eklendiğinde, içerik, ek, hesap, dayanak ya da yetki değiştiğinde eski onay kullanılamaz. Toplu kampanyada yalnızca alıcı çıkarıldığında kalan kişiler için onay geçerlidir.

## Teslimat geçmişi

[Bildirim Merkezi](bildirim.md#gece-gelen-güvenlik-uyarısı), G-42 güvenlik uyarısı için saat 23.14’te mobil kanalı seçti. Sağlayıcı cihaz kaydının geçersiz olduğunu bildirdi. İletişim Merkezi bu kesin hatayı Bildirim Merkezi’ne iletti. Bildirim Merkezi güvenlik kuralındaki yedek kanalı seçti ve İletişim Merkezi uyarıyı hesap sahibine e-postayla gönderdi.

<img src="gorseller/iletisim-teslim.svg" width="720" alt="G-42 için mobil teslim hatası doğrulanıyor. Bildirim Merkezi yedek e-postayı seçiyor. İletişim Merkezi gönderiyor ve alıcı sunucusu teslimi doğruluyor.">

### Yedek kanal ve yedek sağlayıcı

G-42’de **kanal** değişti. Mobil uyarıdan e-postaya geçişi Bildirim Merkezi belirledi. Bir servis SMS’inin ilk sağlayıcı tarafından reddedildiğini düşünün. Aynı SMS’i başka bir yetkili sağlayıcıyla göndermeye İletişim Merkezi karar verir. Kanal hâlâ SMS’tir.

<img src="gorseller/iletisim-kanal.svg" width="720" alt="Bildirim Merkezi mobil uyarıdan e-postaya geçebilir. İletişim Merkezi aynı SMS için izinli başka bir sağlayıcı kullanabilir.">

### Gönderim belirsiz kaldığında

İletişim Merkezi mümkünse mevcut gönderimin durumunu sorgular. Sonuç alınamazsa [işlemin tekrar politikası](../platform/olay-ve-isleme-altyapisi.md#her-işlem-kendi-tekrar-politikasını-taşır) uygulanır.

- **Kritik güvenlik uyarısı** aynı uyarı kaydı üzerinden sınırlı olarak yeniden denenebilir. Gerektiğinde Bildirim Merkezi izinli yedek kanalı seçer.
- **Bilgilendirme e-postası** izin varsa aynı ileti kimliğiyle (`Message-ID`) en fazla bir kez daha gönderilebilir. Alıcının posta sistemi iki kopyayı da gösterebilir.
- **E-belge gönderimi** belirsiz kaldığında otomatik tekrarlanmaz. Yetkili kişi belgeyi inceler. Faturanın PDF kopyasını e-postayla paylaşmak ayrı bir işlemdir.

Kanal veya sağlayıcı değişse de yetki, onay ve tekrar sınırları geçerlidir. Her denemenin sonucu aynı işlem geçmişine eklenir.

**Kritik uyarılar** için paket tükendiğinde de teslimat takibi sürer. Hiçbir kanaldan ulaşılamazsa nedenini görünür bir kayıtta izlersiniz. G-42 örneğinde alıcı posta sunucusu teslimi doğruladı. Hesap sahibinin e-postayı okuyup okumadığı ise bilinmiyor.

---

[Rebirth Business](../README.md) · [Bildirim Merkezi](bildirim.md) · [Store](store.md) · [AI Mail](ai-mail.md)
