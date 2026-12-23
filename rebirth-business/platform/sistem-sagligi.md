# Rebirth Sistem Sağlığı

**E-belge hizmeti geri geldi. Peki bekleyen faturalarınız ne oldu?**

23 Aralık 2026 · [Sistem çekirdeği](cekirdek.md) · [Rebirth Business](../README.md)

Mobilya A.Ş. satışa devam ederken e-belge sağlayıcısı yanıt vermeyi keser. Muhasebe ekibi [Home](../urunler/home.md) üzerinden hangi faturaların beklediğini görür. Teknik ekip bağlantıyı inceler. Hizmet geri geldiğinde Rebirth, teslimi doğrulanan faturaları ayırır ve sonucu belirsiz kalanları incelemeye sunar.

Sistem Sağlığı, Rebirth’ün tüm uygulamalarına hizmet eden Katman 1 bileşenidir. Ayrı kurulum, ERP veya ek lisans gerektirmez.

## Düğümde neler oluyor?

<img src="gorseller/saglik-panel.svg" width="760" alt="Saat 14.50 itibarıyla e-belge bağlantısı 18 dakikadır yanıt vermiyor. Veritabanı ve diğer hizmetler çalışıyor. Son doğrulanmış yedek bugün 03.00’te alındı.">

Düğüm yöneticisi **[Rebirth Sistem Yönetim Paneli (Node Admin)](node-admin.md)** üzerinden API’yi, arka plan çalışanlarını, zamanlayıcıyı ve düğüm ajanını izler. Veritabanı bağlantısını, varsa kopyalama gecikmesini, disk alanını, dosya sayısı sınırını, saat sapmasını ve bütünlük kontrollerini görür. Sertifika ve lisans geçerliliğini, son doğrulanmış yedeğin yaşını ve [hata kuyruğunu](olay-ve-isleme-altyapisi.md) aynı yerden takip eder.

Bir [bağlantı](../urunler/baglantilarim.md) yanıt vermediğinde, [teknik anahtar](gizli-anahtarlar.md) açılamadığında veya [kurumsal akış](../urunler/otomasyon.md) sorumlusuz kaldığında uyarı, ilgili kişiyi sorunu çözebileceği yere götürür.

## Aynı olayın işinize etkisi

<img src="gorseller/saglik-etki.svg" width="760" alt="Aynı kesintiyi düğüm yöneticisi bağlantı gecikmesi, muhasebe 37 bekleyen fatura, yetkili işletme sahibi ise 12 müşteriyi etkileyen gecikme olarak görür.">

Teknik yönetim yetkisi, faturaları veya müşteri sayılarını görme hakkı vermez. [Yönetim Merkezi](../urunler/yonetim.md) üzerinden şirketi yönetmek de düğüme müdahale yetkisi vermez. İki yetkiniz de varsa aynı olayın iki yönünü birlikte izleyebilirsiniz.

İş etkisi, ilgili uygulamanın erişiminize açtığı kayıtlardan hesaplanır. [Bildirimden](../urunler/bildirim.md) faturaya geçtiğinizde şirket ve erişim yetkiniz yeniden kontrol edilir. Yapay zekâ, görebildiğiniz bulguları açıklar ve sonraki adımı önerir. Sağlayıcıdan yanıt alınamıyorsa sebep doğrulanana kadar arızanın nerede olduğunu kesinleştirmez.

Ortak dosya hizmeti olağandışı bir toplu değişiklik tespit ettiğinde Sistem Sağlığı düğümde yalnızca zaman aralığını ve değişiklik sayısını gösterir. Bu sayı dış sağlık özetine girmez. Bildirim Merkezi yetkili ekibe haber verir. Dosya adları ve ilgili kişiler yalnızca [AI Files’ta](../urunler/ai-files.md#olağandışı-hareket-ve-kurtarma) inceleme yetkisiyle görülebilir. İzleme politikası çalışanlara görünür. Tekil dosya kurtarma provası AI Files’ta, düğüm yedeğinden dönüş sistem yönetiminde yürütülür.

## Uyarı yolu da kesilirse

<img src="gorseller/saglik-uyari.svg" width="760" alt="Normal uyarı Bildirim ve İletişim üzerinden gider. Kuyruk veya bildirim hizmeti durursa düğüm ajanı bağımsız kanalı kullanır. Düğümden sinyal kesilirse dış izleyici uyarır.">

Normal akışta Bildirim Merkezi alıcıyı ve kanalı, [İletişim Merkezi](../urunler/iletisim.md) sağlayıcıyı seçer. Ortak hizmetler veya kuyruk çalışmıyorsa düğüm ajanı, önceden yapılandırılmış bağımsız e-posta ya da webhook kanalını kullanır. Yerel izleme veritabanı kesintisini de bildirir. Dış bağlantı yoksa uyarı yerelde kalır ve bağlantı döndüğünde güncel durumuyla iletilir. Kapalı ağda yalnızca kurum içi hedefler kullanılır.

**Dış izleme ve ayrıntılı sağlık özeti paylaşımı ayrı ayrı açılır. İkisi de başlangıçta kapalıdır.** Lisans doğrulaması kendi politikasına göre yürür. Lisans yenileme trafiğinden erişilebilirlik sonucu çıkarılmaz. Paneldeki lisans durumu, düğümün kendi geçerlilik bilgisidir.

Dış izlemeyi açtığınızda düğüm, seçtiğiniz Rebirth izleyicisine veya kurumunuzun izleme sistemine düzenli olarak kısa bir sinyal gönderir. Dışarıdan düğüme bağlantı açılmaz. Sinyal ve isteğe bağlı teknik sağlık özeti ticari içerik, belge sayısı veya müşteri bilgisi taşımaz.

| Dış izleme durumu | Anlamı |
|---|---|
| Erişilebilir | Beklenen sinyal alındı. |
| Kısmi aksama | Düğüm yanıt veriyor ancak teknik bir aksama bildiriyor. |
| İletişim kesildi | Beklenen sinyal gelmedi. Ağ, düğüm veya izleme yolu kesilmiş olabilir. |
| İzlenmiyor | Dış izleme kapalı. Yerel sağlık kontrolleri sürer. |

## Beş ayrı durum bilgisi

[Merkez Paneli](merkez-paneli.md) ile [Node Admin](node-admin.md) aynı alan adlarını kullanır. **KontrolSoft ile paylaşılan bilgiler** bölümünde kapsamı, gönderim geçmişini ve varsa son iletilen sağlık özetini görebilirsiniz.

| Alan | Ne anlatır? |
|---|---|
| Son lisans doğrulaması | Lisans işleminin zamanı |
| Son güncelleme kontrolü | Sürüm sorgusunun zamanı |
| Kurulu sürüm | Yetkili sürüm bildirimiyle iletilen sürüm |
| Son sağlık sinyali | Dış izleyiciye ulaşan son izinli sinyalin zamanı |
| Güncel erişilebilirlik | Yalnızca izinli izlemenin sonucu |

## Bağlantı profilleri

| Profil | Lisans ve güncelleme | İzleme ve işletim |
|---|---|---|
| Bağlı | Çevrimiçi doğrulama ve sürüm kontrolü | Dış izleme isteğe bağlıdır. Uzaktan işletim yerel izin gerektirir. |
| Kısıtlı | Lisans ve güncelleme dışında yalnızca müşterinin açtığı [herkese açık yayın ve e-belge alışverişi](../README.md#veri-yeri) vardır. Sipariş ve stok çekilemez. | Yerel izleme sürer. Merkez Paneli üzerinden uzaktan işletim, destek oturumu veya dış sağlık bildirimi açılamaz. |
| Kapalı ağ | Lisans imzalı dosya veya çevrimdışı kodla etkinleşir. Güncelleme elle yüklenir. | Dış bağlantı yoktur. Panel, izleme ve bakım kurum içinde çalışır. |

## Kim müdahale eder?

Sistem Sağlığı sorunu tespit eder ve müdahale sonrasında sonucu kontrol eder. Katman 2’deki [Sistem Yönetimi Hizmeti](hizmetler.md) yedekleme, güncelleme ve bakım işlerini yürütür. Node Admin, iş uygulamalarından bağımsız açılan, ayrı oturum ve çok adımlı doğrulama kullanan sistem panelidir.

<img src="gorseller/saglik-mudahale.svg" width="760" alt="Güvenli ve önceden izinli adımlar sınırlı olarak otomatik uygulanır. Kesinti riski onay, veri veya güvenlik değişikliği özel yetki gerektirir. Sonuç doğrulanamazsa teknik sorumluya iletilir.">

Örneğin takılan bir arka plan hizmeti, güvenli yeniden başlatma izni varsa belirlenen sınır içinde yeniden başlatılır. Rebirth çalışanın yanıt verdiğini ve kuyruğun ilerlediğini kontrol eder. Sorun tekrarlanırsa denemeleri durdurur, müdahale geçmişini kaydeder ve sorumluya haber verir. Disk dolduğunda kendiliğinden yedek silmez.

### Kendi sunucunuz veya yönetilen barındırma

Sunucunun bulunduğu yer ile Rebirth’ü işleten ekip ayrı seçilir. Teknik uyarı, ilgili işi üstlenen ekibe gider.

| Hizmet modeli | Altyapı | Rebirth işletimi |
|---|---|---|
| Kendi altyapım | Müşteri | Müşteri |
| Yalnız barındırma | KontrolSoft | Müşteri |
| Yönetilen barındırma | KontrolSoft | KontrolSoft |
| Yönetilen müşteri altyapısı | Müşteri | KontrolSoft |

Son iki modelde uzaktan işletim yalnızca Bağlı profilde ve düğümün verdiği yetkiyle yürür. Kısıtlı profilde KontrolSoft kendi veri merkezindeki altyapıyı işletebilir, ancak Merkez Paneli üzerinden düğüme işlem talebi gönderemez. Kapalı ağ için yerinde hizmet değerlendirilebilir. Bu özel koşullar standart pakete dahil sayılmaz.

**Yönetilen barındırmada** KontrolSoft altyapıyı işletir, teknik sağlığı izler ve hizmet kapsamındaki bakım ile yedeklemeyi yürütür. Uygulama güncellemelerinde tercihlerinizi gözetir. Siz işlerinize etkisini görür, kullanıcıları ve yetkileri yönetirsiniz. İşletim sorumluluğu, isteğe bağlı dış izlemeyi veya sağlık paylaşımını kendiliğinden açmaz.

Yedekler müşterinin anahtarıyla şifrelenir. Yedekleme görevi, içeriği okuma yetkisi vermez. Geri yükleme için müşteri onayı gerekir. Destek paketindeki günlüklerde, yapılandırma özetinde ve sağlık raporunda kişisel bilgiler ve sırlar maskelenir. Paketi inceleyip onayladığınızda paylaşılır. Canlı destek erişimi ayrıca onaylanır, kapsamı ve süresi sınırlıdır.

## Hizmet döndü, işlemler tamamlandı mı?

<img src="gorseller/saglik-sonuc.svg" width="760" alt="14.32’de başlayan kesinti 14.55’te sona erdi. 37 faturanın 32’sinin teslimi doğrulandı, üçü sırada, ikisinin sonucu belirsiz. İş takibi sürüyor.">

Saat 14.55’te bağlantı yeniden çalışır. Üç fatura henüz gönderilmemiştir. Diğer iki faturanın ise sağlayıcıya ulaşıp ulaşmadığı bilinmez. Rebirth bu iki belgeyi yeniden göndermeden önce durumlarını sorgular. Sorgu yapılamazsa veya sonuç belirsiz kalırsa [yetkili kişinin incelemesine](olay-ve-isleme-altyapisi.md) bırakır.

Muhasebe ekibi **Kesinti raporu**nu bildirimden veya Home’daki uyarıdan açar ve doğrudan bu iki kayda gider. Sonuçlar doğrulandıkça rapor güncellenir. Yeterli kanıt olmadan mükerrer gönderim olmadığı söylenmez. **Teknik kesinti bittiğinde iş takibi açık kalabilir.**

## Rebirth Status

Genel bir kesinti olup olmadığını [Rebirth Status](status.md) üzerinden oturum açmadan kontrol edebilirsiniz. Genel sayfa Login’den bağımsız çalışır. Hizmet durumu, planlı bakım, olay geçmişi ve normale dönüş bilgilerini yayımlar. Etkilenen müşterilerin kimliğini ve şirketlere özel sonuçları göstermez.

Kişisel görünüm, oturum ve yetki kontrolüyle kullandığınız hizmetleri ve izlemeye açtığınız düğümleri gösterir. Login kesintisinde oturum açamıyorsanız genel sayfayı izleyebilirsiniz. Fatura gibi ticari ayrıntılara kendi uygulamanızdan ulaşırsınız.

[Çekirdek](cekirdek.md) · [Ortak hizmetler](hizmetler.md) · [Home](../urunler/home.md) · [Ürün haritası](../README.md)
