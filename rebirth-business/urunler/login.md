# Rebirth Login

**Bir kez giriş yapın. Yetkiniz olan her yerde çalışın.**

24 Aralık 2026 · [Rebirth Business](../README.md) · [Sistem çekirdeği](../platform/cekirdek.md)

Rebirth Login, web’de, masaüstünde ve mobilde Rebirth uygulamalarına ortak giriş sağlar. Bir uygulamayı, bildirimi veya size gönderilen bir kayıt bağlantısını açtığınızda oturumunuzu kontrol eder. Oturumunuz geçerliyse ve hedef belliyse yeniden parola girmeden, şirket seçmeden veya [Home](home.md) üzerinden geçmeden doğrudan işinize ulaşırsınız.

## Bir bildirime dokunun, ilgili teklif açılsın

Deniz, Antalya şubesinde hazırladığı T-826 numaralı teklif için iskonto istiyor. Ece, [Bildirim Merkezi](bildirim.md) üzerinden gelen isteğe dokunuyor. Bağlantı hangi şirketteki hangi teklife gidileceğini belirtiyor. Ece’nin oturumu geçerli ve Mobilya A.Ş.’nin Antalya şubesinde iskonto onaylama yetkisi var. [ERP](erp.md) doğrudan teklifi ve üzerindeki karar kartını açıyor.

<img src="gorseller/login-teklif.svg" width="720" alt="Ece’nin oturumu, Antalya şubesi ve iskonto onay yetkisi kontrol edildikten sonra T-826 teklifi incelemeye açılıyor.">

Oturumun süresi dolmuşsa Ece önce kimliğini doğrular ve kaldığı yerden teklife döner. Yetkisi kaldırılmışsa bağlantı kaydı açmaz. Teklifi incelemek ve iskontoyu onaylamak ayrı işlemlerdir.

## Yalnızca gerekli seçimleri yapın

Bir uygulamayı doğrudan açtığınızda Login o uygulamada çalışmak için gereken bilgileri kullanır. Tek geçerli seçenek varsa sizi seçim ekranında bekletmez. Varsayılan şirketiniz erişim hakkı vermez. [Lisans Merkezi](../platform/lisans-sistemi.md)’nde onayı bekleyen veya reddedilen şirketler seçilemez. Geçici kullanım izni olan şirketlerde [kapsamı genişleten işlemler](../platform/lisans-denetimi.md#islem-siniflari) kapalıdır. Birden fazla seçenek varsa yalnızca karar vermeniz gerekenleri gösterir. Varsayılanınız, yoksa son kullandığınız seçili gelir; `Enter` ile geçersiniz.

<img src="gorseller/login-baglam.svg" width="720" alt="ERP’de şube ve dönem, POS’ta terminal ve vardiya, CMS’te site ve ortam seçilir. Kişisel AI Mail doğrudan gelen kutusunu açar.">

Örneğin iki şubede satış yapabiliyor ancak yalnızca bir mali dönemde çalışabiliyorsanız ERP size sadece şubeyi sorar. Kişisel [AI Mail](ai-mail.md) hesabınızın gelen kutusuna ulaşmak için bir şirkete üye olmanız bile gerekmez.

[POS’ta](pos.md#vardiya) aynı terminali kullanan her kasiyer kendi hesabıyla vardiya açar. Bekleyen sepeti devraldığınızda yalnızca kendi işlem yetkileriniz geçerlidir.

## Uygulama değiştirirken oturumunuzu koruyun

Deniz, Mobilya A.Ş. için teklif hazırlarken [Hub](hub.md) üzerinden [AI Files](ai-files.md) uygulamasına geçer ve ürünün ölçülerini kontrol eder. Ardından Kuzey Yazılım’daki bir müşteri talebini incelemek için [Destek Masası](destek-masasi.md) uygulamasını açar. Aynı cihazdaki geçerli oturumuyla her iki şirkette de çalışabilir.

<img src="gorseller/login-gecis.svg" width="720" alt="Deniz tek oturumla Mobilya A.Ş.’de ERP ve AI Files’a, Kuzey Yazılım’da Destek Masası’na erişiyor.">

**Oturum ortaktır. [Her kurumsal işlem tek bir şirket adına yapılır](../platform/sirket-yapisi-ve-calisma-baglami.md).** Ortak kutuda birden fazla şirketin talepleri görünse bile bir talep açıldığında o şirketin yetkileri kontrol edilir. Deniz’in Mobilya A.Ş.’deki satış rolü Kuzey Yazılım’a taşınmaz. Destek talebini açmak Deniz’in çalışma şirketini değiştirmez. Açık teklif [Tezgâh](../platform/tezgah.md) üzerinde Mobilya A.Ş.’ye bağlı kalır.

## Aynı bilgisayarda vardiya değiştiğinde

Kasadaki görevli oturumunu kapatır. Sıradaki görevli kendi hesabıyla giriş yapar. Login, yeni kullanıcının erişebildiği uygulamaları ve çalışma alanlarını yeniden belirler. Önceki görevlinin açık belgeleri ve yetkileri yeni kullanıcıya geçmez.

<img src="gorseller/login-cihaz.svg" width="720" alt="Paylaşılan bilgisayarda önceki oturum kapandıktan sonra yeni görevli kendi hesabını doğruluyor.">

Girişte kullanabileceğiniz doğrulama yöntemleri cihaza ve kurumunuzun güvenlik kurallarına göre değişir. Kurumunuz [kurumsal giriş](yonetim.md#kurumsal-giris) kullanıyorsa ayrı bir düğme aramazsınız: e-postanızı yazıp **Devam** dediğinizde Login adresin alan adını tanır, sizi şirketinizin giriş sayfasına götürür ve doğrulanınca geri getirir. Yalnız alan adına bakar, o adreste hesap olup olmadığını söylemez. Yeni bir cihazda veya ek doğrulama gerektiren bir işlemde kimliğinizi yeniden doğrulamanız istenebilir. Açık oturumlarınızı [Rebirth Hesabı](hesap.md) panelinde inceleyebilir ve artık kullanmadığınız cihazdaki oturumu kapatabilirsiniz.

## Giriş ekranı size uyar

Girişin sahnesini, ışığını, sesini ve açılış hikâyesini ekrandaki ayarlardan seçersiniz. Seçiminiz bu cihazda kalır. Hareket girişi bekletmez: sahne sürerken yazabilirsiniz. Cihazınızda hareket azaltma açıksa hareketsiz sahne gelir.

## Yeni bir cihazdan giriş

Login şüpheli bir giriş algıladığında [olay altyapısı](../platform/olay-ve-isleme-altyapisi.md) güvenlik kaydını [Bildirim Merkezi’ne](bildirim.md#gece-gelen-güvenlik-uyarısı) iletir. Kişisel hesabınıza ilişkin uyarıyı almak için bir şirkete bağlı olmanız gerekmez.

## Kimliğiniz ve şirket erişiminiz

| Soru | Yanıt |
|---|---|
| Hangi kimlikle çalışıyorum? | **[Rebirth Hesabı](hesap.md)** kişisel veya kurum tarafından yönetilen kimliğinizi ve üyeliklerinizi gösterir. |
| Oturumum geçerli mi? | **Rebirth Login** gerektiğinde kimliğinizi doğrular ve sizi açmak istediğiniz uygulamaya veya kayda götürür. |
| Bu şirkette ne yapabilirim? | Yetkili yöneticiler [Yönetim Merkezi](yonetim.md) üzerinden rollerinizi ve erişim kapsamınızı belirler. Şirketin düğümü bu kuralları uygular. |
| Başka bir uygulamaya nasıl geçerim? | **[Hub](hub.md)** çalıştığınız ekrandan erişebildiğiniz uygulamaları açar. |

**İki ayrı kurumsal müşteride üyeyseniz** müşteriyi Login’de seçersiniz. Home, İşlerim, Bildirim, arama ve yapay zekâ bağlamı müşteriler arasında birleşmez. Login, diğer müşteride bekleyen işinizin sayısını da göstermez.

Buluta bağlı kullanımda Rebirth Bulutu kimliğinizi doğrular. Şirketin erişim kurallarını kendi düğümü veya Rebirth’ün o şirket için barındırdığı düğüm uygular. Kısıtlı ağda kurumun bağlantı politikası geçerlidir. Kapalı ağda yerel hesapla, buluta bağlanmadan oturum açarsınız. İnternetteki bir sayfayı açan **Hizmet durumu** orada görünmez.

[Rebirth AI Identity](ai-identity.md) için de ortak Login kullanılır. Oturum açmanız veya hesabınızı kurtarmanız kasanın kilidini açmaz. Kasa erişimi ve kurtarma adımları AI Identity tarafından ayrıca yönetilir.

---

[Rebirth Hesabı](hesap.md) · [Yönetim Merkezi](yonetim.md) · [Hub](hub.md) · [Home](home.md)
