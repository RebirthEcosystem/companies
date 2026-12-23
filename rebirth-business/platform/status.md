# Rebirth Status

**Giriş yapamıyorsanız hizmetin durumunu öğrenmek için oturum açmanız gerekmez.**

23 Aralık 2026 · [Rebirth Business](../README.md) · [Çatı](cati.md)

Sabah Rebirth Login yavaşladığında herkese açık durum sayfasından hangi hizmetlerin etkilendiğini, son açıklamayı ve bir sonraki bilgilendirme saatini görebilirsiniz. Rebirth Status’ün genel bölümü Login’den bağımsız çalışır. ERP lisansı veya Rebirth Hesabı gerektirmez.

<img src="gorseller/status-genel.svg" width="760" alt="Temsili genel görünüm. Login’de kısmi aksama var. Store ve lisans doğrulaması çalışıyor. Sonraki açıklama 09.30’da.">

## Yalnızca ilgilendiğiniz hizmetleri izleyin

Hizmet seçerek kesinti, iyileşme ve planlı bakım duyurularına abone olursunuz. Bakım takviminden başlangıç saatini, beklenen süreyi ve etkilenecek işlemleri görürsünüz. Bir olayın geçmişinde ilk bildirim, müdahale, doğrulama ve kapanış açıklaması birlikte yer alır. Büyük olaylarda sonradan **Ne oldu, ne değiştirdik?** açıklaması eklenir. Aboneliğinizi oturum açmadan, iletideki bağlantıdan yönetirsiniz.

<img src="gorseller/status-olay.svg" width="760" alt="Temsili Login olayı 09.05’te başladı. 09.30’da yanıt süreleri düzeldi, 09.42’de izleme tamamlandı. Abonelikler ve planlı bakım ayrıca gösteriliyor.">

Herkese açık açıklamalar müşteri adı, düğüm kimliği, belge sayısı veya şirkete özgü işlem sonucu içermez.

## Benim hizmetlerim

Oturum açtığınızda kullandığınız merkezi hizmetleri ve görmeye yetkili olduğunuz kayıtlı düğümleri birlikte izlersiniz. Genel hizmet çalışırken size ait bir düğümle iletişim kesilmiş olabilir. İki durum ayrı görünür. Teknik ayrıntılar [Node Admin](node-admin.md) üzerinden, bekleyen işler ise [yetkili olduğunuz uygulamalardan](sistem-sagligi.md) açılır.

<img src="gorseller/status-ozel.svg" width="760" alt="Temsili kişisel görünüm. Genel hizmet çalışıyor, bir düğümle iletişim kesilmiş ve diğerinde dış izleme kapalı. Genel oran bu iki düğümden etkilenmiyor.">

Merkezi kaydı bulunmayan düğüm listelenmez. Kayıtlı fakat izlemeye açılmamış düğüm **İzlenmiyor** görünür. Lisans hareketleri sağlık sinyali yerine geçmez. Login kesintisi oturum açmayı engellerse yalnızca genel sayfa kullanılabilir.

## Erişilebilirlik geçmişi nasıl okunur?

Her merkezi hizmetin geçmişinde ölçüm aralığı, yöntem, ölçülemeyen süreler ve planlı bakımların hesaba nasıl katıldığı açıklanır. Ölçüm boşlukları başarılı çalışma süresine eklenmez. Müşteri düğümlerindeki kesintiler genel hizmet oranını değiştirmez. **İzlenmiyor** ile **Kesinti var** ayrı durumlardır; biri ötekinin yerine yazılmaz. Geçmiş ölçümler, sözleşmenizdeki hizmet seviyesi taahhüdünden ayrı gösterilir.

[Bağlantı profilleri](sistem-sagligi.md#bağlantı-profilleri) · [Rebirth Merkez Paneli](merkez-paneli.md)
