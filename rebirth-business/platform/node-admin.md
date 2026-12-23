# Rebirth Sistem Yönetim Paneli (Node Admin)

**İş uygulamaları açılmadığında da sisteminizi yönetirsiniz.**

23 Aralık 2026 · [Rebirth Business](../README.md) · [Sistem Sağlığı](sistem-sagligi.md)

Sabah mağazalar açılmadan önce arka plan işleri duruyor. Düğüm operatörü ayrı bir adresten Node Admin’e giriyor, kuyruğu kontrol ediyor ve izinli bakım adımını çalıştırıyor. Kuyruk yeniden ilerlediğinde teknik sonucu görüyor. Hangi faturaların teslim edildiğini ise muhasebe ekibi kendi uygulamasından doğruluyor.

Node Admin müşteri düğümünün sistem panelidir. İş uygulamalarından bağımsız, ayrı oturum ve çok adımlı doğrulamayla açılır. ERP lisansı gerektirmez. [Sistem Sağlığı](sistem-sagligi.md) aksaklığı saptar, [Sistem Yönetimi Hizmeti](hizmetler.md) bakım işini yürütür. Panelde kimin hangi müdahaleyi yaptığını ve sonucunu izlersiniz.

## İlk kurulum

Kurulum sihirbazı düğümü etkinleştirirken lisansınızı, bağlantı profilinizi ve sistem sahibini doğrular. Yedekleme hedefini, bakım saatini ve güncelleme tercihlerini gözden geçirirsiniz. Yönetilen barındırmada KontrolSoft’un üstlendiği işleri açıkça görürsünüz. Dış izleme ve ayrıntılı sağlık paylaşımı için ayrı seçim yaparsınız.

<img src="gorseller/node-kurulum.svg" width="760" alt="Mobilya A.Ş. kurulum özeti. Bağlı profil, kararlı sürüm kanalı ve gece yedeği seçili. İki isteğe bağlı paylaşım da kapalı.">

**Kısıtlı profilde** lisans ve güncelleme trafiği ile müşterinin açtığı [herkese açık yayın ve e-belge alışverişi](../README.md#veri-yeri) bulunur. Merkez Paneli’nden uzaktan işletim, dış sağlık izlemesi ve sipariş veya stok çekme kapalıdır. Profili seçerken hangi özelliklerin kapalı kalacağını listede görürsünüz. Kapalı ağda lisans çevrimdışı etkinleştirilir, imzalı güncelleme elle yüklenir.

**Sürüm kanalını müşteri seçer.** Varsayılan kararlı kanaldır. KontrolSoft öneride bulunur, sorun görürse dağıtımı durdurur. Güncel sürüm ve ondan önceki belirli bir dönemin sürümleri desteklenir; sürümünüzün destek bitiş tarihi güncelleme ekranında yazar.

## İşletim iznini siz verirsiniz

Örneğin bir iş ortağına pazar sabahları güncelleme kurma izni verebilirsiniz. Kurumu, işlemleri, geçerlilik süresini, bakım saatlerini ve ek onayları kendi düğümünüzde belirlersiniz. İzni dilediğiniz an geri çekersiniz.

**KontrolSoft veya bayi işlem talep eder, düğüm karar verir.** Bağlı profilde düğüm talepleri kendisi alır. Düğüm ajanı yalnızca izin listesindeki imzalı işleri değerlendirir. İşletim imzası lisans imzasından ayrıdır. Geçerli imza tek başına yeterli olmaz. Düğüm çalıştırma anında yerel izni, zamanı ve gerekli onayları yeniden kontrol eder.

<img src="gorseller/node-yetki.svg" width="760" alt="Aynı bakım izniyle saat 02.15’te güncelleme yapılabilir. Saat 04.10’da pencere kapanmıştır. Yedek indirme bu iznin dışında kalır.">

[Merkez Paneli](merkez-paneli.md) personeline düğümde kalıcı kullanıcı açılmaz. Yerel [sistem denetim kaydında](denetim.md) talep eden kurum ve kişi, işlem, zaman, izin kararı ve sonuç görünür. Olağan kişi, rol ve uygulama atamalarını [Yönetim Merkezi](../urunler/yonetim.md) yürütür. Sistem sahibi olmak şirket belgelerine erişim sağlamaz.

| İşlem | Sistem sahibi | Operatör | Denetçi |
|---|---|---|---|
| Sağlık durumunu izleme | Evet | Evet | Evet |
| Yedek alma, doğrulama ve bakım | Evet | Yetkisiyle | Hayır |
| Sistem rollerini ve işletim izinlerini yönetme | Evet | Hayır | Hayır |
| Yedek indirme | Ayrı izin ve onayla | Hayır | Hayır |
| Destek paketini paylaşma onayı | Evet | Hayır | Hayır |
| Süreli destek erişimini onaylama | Evet | Hayır | Hayır |
| Sistem denetim kaydını inceleme | Evet | Yetkisi kapsamında | Evet |

## Yedeğiniz gerçekten geri yüklenebiliyor mu?

Yedeğin alınma zamanı ile son başarılı geri yükleme provasını ayrı görürsünüz. Prova, yedeği canlı verinin üzerine yazmadan ayrı bir ortamda açar ve tutarlılığını sınar. Başarısız prova, önceki doğrulanmış yedeğin tarihini değiştirmez.

<img src="gorseller/node-yedek.svg" width="760" alt="Bugünün yedeği alındı ancak prova tamamlanamadı. Son doğrulanmış yedek düne ait. Canlı kayıtlar değişmedi.">

Yedekler müşteri anahtarıyla şifrelenir. İndirme başlangıçta kapalıdır. İşletim izni bulunsa bile indirme ve canlı geri yükleme müşteri onayı ister. Birden fazla sistem sahibi varsa geri yüklemeyi iki sahip onaylar. Tek sahip varsa güçlü yeniden doğrulama, yazılı onay, işlem öncesi güvenlik yedeği ve diğer yetkili yöneticilere bildirim gerekir.

### Sunucu bozuldu. Yeni sunucuda nasıl devam ederim?

Kurulum sihirbazında **Yedekten kur** seçeneğini kullanırsınız. Yedek önce ayrı ortamda açılıp doğrulanır, ardından yeni düğüm yetkilendirilir. **Eski düğüm durdurulmadan yenisi işlem yapmaya başlamaz**; aynı şirketin kayıtları iki yerde birden değişmez. Geçişi sistem sahibi onaylar.

## Sorun büyümeden haber alın

Disk dolmaya yaklaştığında, sertifikanın süresi azaldığında veya yedek alınamadığında uyarı gelir. Disk, bellek ve işlemci kullanımının geçmişini görür, diskin ne zaman dolacağını **Tahmin** etiketiyle okursunuz. Sertifikayı aynı panelden yenilersiniz. Yedekler için saklama süresi ve ikinci hedef belirlersiniz; son doğrulanmış yedek süresi dolsa da silinmez.

## Erişim kaybında neyi kurtarırsınız?

- **Şirket yöneticileri kilitlendiyse** kontrollü kurtarma, adı belirtilen kişiye yönetimi yeniden kuracak sınırlı ve süreli yetki sağlar. Acil durumda kullanıcıyı devre dışı bırakma, oturumlarını kapatma ve ikinci doğrulama adımını sıfırlama işlemleri kayda geçer.
- **Bütün sistem sahipleri erişimi kaybettiyse** kurulumda oluşturulan kurtarma anahtarıyla düğüm yönetimine erişim yeniden kurulur.
- **Şifreleme anahtarı kayıpsa** yönetici erişimini geri almak [teknik sırları](gizli-anahtarlar.md), şifreli yedekleri veya [AI Identity](../urunler/ai-identity.md) kasalarını kendiliğinden açmaz.

## KontrolSoft ile paylaşılan bilgiler

[Beş ayrı durum bilgisini](sistem-sagligi.md#beş-ayrı-durum-bilgisi) Merkez Paneli ile aynı adlarla görürsünüz. Her paylaşımın kapsamını ve geçmişini inceleyebilirsiniz. **Son gönderilen sağlık özetini görüntüle** ile gerçekten iletilen içeriği açarsınız. Paylaşım yoksa panel bunu belirtir.

Destek paketindeki maskelenmiş günlükleri, yapılandırma özetini ve sağlık raporunu paylaşmadan önce incelersiniz. Pakete onay vermek canlı oturum açmaz. Canlı destek için ayrıca kapsam ve süre belirler, erişimi istediğiniz anda sonlandırırsınız.

[Bağlantı profilleri](sistem-sagligi.md#bağlantı-profilleri) · [Çatı](cati.md) · [Rebirth Status](status.md)
