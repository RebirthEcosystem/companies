# Rebirth İletişim Merkezi

**E-posta, SMS ve mobil bildirimlerinizi gönderimden teslimata kadar izleyin.**

20 Aralık 2026 · [Ürün tanıtımı PDF](iletisim.pdf)

Rebirth İletişim Merkezi, tüm Rebirth uygulamalarının e-posta, SMS ve mobil bildirimlerini seçtiğiniz sağlayıcılar üzerinden gönderir. Şirketinizin gönderen kimliklerini, şablonlarını ve kullanım kotalarını tek yerden yönetirsiniz. Hangi iletinin teslim edildiğini, hangisinin beklediğini ve nerede müdahale gerektiğini görürsünüz.

<img src="gorseller/iletisim-gonderimler.svg" width="720" alt="ERP faturası teslim edildi, servis SMS’i sağlayıcı tarafından kabul edildi, görev uyarısı sırada ve teklif e-postası başarısız oldu">

## Gönderimleriniz tek listede

Müşteriniz faturanın ulaşıp ulaşmadığını soruyor. Belge numarasıyla gönderimi bulun. Aynı listeden [Destek Masası](destek-masasi.md) üzerinden gönderilen servis mesajını, [WORK](work.md) görev bildirimini ve CRM’de hazırlanan teklifi izleyin.

**Sırada** olan ileti gönderilmeyi bekler. **Kabul edildi** durumunda sağlayıcı isteği almıştır. **Teslim edildi** durumunda ilgili kanal teslimi doğrulamıştır. **Başarısız** kaydını açtığınızda sorunun nedenini ve hangi adımda oluştuğunu görürsünüz.

## Sağlayıcıyı siz seçin

Rebirth’ün yönettiği iletişim paketlerini kullanın veya kendi sağlayıcı hesabınızı [Store](store.md) üzerinden bağlayın. Bu iki yolu aynı şirkette birlikte kullanabilirsiniz. Örneğin servis mesajlarını Rebirth SMS paketiyle gönderirken faturalarınızı kendi kurumsal e-posta adresinizden iletin.

<img src="gorseller/iletisim-saglayici.svg" width="720" alt="10.000 SMS paketinin 2.400’ü kullanıldı, 7.600 kaldı. Kurumsal e-posta için Microsoft 365 bağlı.">

### Bakiyeyi ve bağlantıyı birlikte takip edin

**Bağlantılarım** bölümünde hesabın hangi şirkete ait olduğunu, hangi uygulamaların bağlantıyı kullanabildiğini ve bağlantının durumunu görürsünüz. Yetki verdiğiniz uygulamalar aynı sağlayıcı hesabını kullanır.

Örnekte ERP ve Destek Masası, 10.000 SMS’lik ortak paketten 2.400 ileti gönderdi. Şirketin kullanabileceği 7.600 SMS kaldı. Kendi sağlayıcınızı kullandığınız gönderimlerde ise o sağlayıcıyla yaptığınız anlaşmanın koşulları geçerlidir.

## Belgeden hazır iletiye

[ERP](erp.md) içinde bir faturayı açıp e-postayla göndermeyi seçin. İletişim Merkezi, faturanın sahibi olan şirketin yetkili gönderici adresini ve satış faturası şablonunu kullanır. Ortak listede son kullandığınız hesap başka bir şirkete aitse o hesaptan gönderim yapılmaz. Faturanın numarası konuya, müşterinin adresi alıcı alanına gelir. Belgenin PDF’si iletiye eklenir.

<img src="gorseller/iletisim-sablon.svg" width="720" alt="F-2048 faturası için gönderen, alıcı, satış faturası şablonu, ileti metni ve PDF eki">

### Her kanal için uygun içerik

E-postada açıklama ve dosya eki kullanabilir, SMS’te kısa bir servis bilgisi paylaşabilirsiniz. Mobil bildirimde ise kullanıcıyı ayrıntıları görmesi için ilgili uygulamaya yönlendirebilirsiniz.

İletişim Merkezi, F-2048’in hangi adresten gönderildiğini ve teslim sonucunu faturayla ilişkilendirir. Müşteri bu e-postaya yanıt verdiğinde yazışmayı bağlı posta kutunuzda [AI Mail](ai-mail.md) ile sürdürebilirsiniz.

## Şablon hangi durumda otomatik gönderilir?

Kargo kaydı oluştuğunda sipariş sahibine takip numarasını ileten kuralı düşünün. Alıcı, gönderici hesap, zaman ve onaylı şablon önceden belirlenmişse yetkili kural gönderimi otomatik başlatabilir.

Aynı şablonun kime gönderileceğine ajan yazışmaları yorumlayarak karar veriyorsa alıcılar önce [toplu karar ekranında](../platform/deneyim.md#toplu-karar-ekranı) incelenir. Ajan dış iletiyi yazdığında da insan onayı gerekir. İletişim Merkezi, yalnızca onay kapsamındaki iletileri yetkili hesaptan gönderir. Alıcı, içerik, ek, hesap, kapsam, dayanak veya yetki değiştiğinde eski onay kullanılamaz.

## Teslimat geçmişi

[Bildirim Merkezi](bildirim.md#gece-gelen-güvenlik-uyarısı), G-42 güvenlik uyarısını saat 23.14’te hesap sahibinin telefonuna yönlendirdi. Mobil sağlayıcı eski cihaz kaydının geçersiz olduğunu bildirdi. İletişim Merkezi, güvenlik kuralında tanımlı yedek e-posta adresini kullanarak aynı uyarıyı iletti.

<img src="gorseller/iletisim-teslim.svg" width="720" alt="G-42 uyarısında mobil gönderim başarısız oluyor ve yedek e-posta beş saniye içinde alıcı sunucusuna teslim ediliyor">

### Gönderim belirsiz kaldığında

Sağlayıcı yanıt vermediyse İletişim Merkezi mümkün olduğunda mevcut gönderimin durumunu sorgular. [Sonuç belirsizken](../platform/olay-ve-isleme-altyapisi.md#banka-yanıt-vermediğinde) iletiyi yeniden göndermez. Sonuç doğrulanamıyorsa yetkili kişiye inceleme görevi gider. Teslim edilemediği kesinleştiğinde ileti türüne ve politikaya göre güvenli biçimde yeniden dener veya tanımlı yedek kanala geçer.

**Kritik uyarılar** için paket tükendiğinde de teslimat takibi sürer. Hiçbir kanaldan ulaşılamazsa nedenini görünür bir kayıtta izlersiniz. G-42 örneğinde alıcı posta sunucusu teslimi doğruladı. Hesap sahibinin e-postayı okuyup okumadığı ise bilinmiyor.

---

[Rebirth Business](../README.md) · [Bildirim Merkezi](bildirim.md) · [Store](store.md) · [AI Mail](ai-mail.md)
