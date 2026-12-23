# Rebirth Merkez Paneli

**Bir sürümü binlerce müşteriye sunarken her düğümün kurulum tercihini koruyun.**

23 Aralık 2026 · [Çatı](cati.md) · [Rebirth Business](../README.md)

KontrolSoft ekibi sözleşmeleri, kayıtlı düğümleri, sürüm kanallarını ve destek taleplerini kurum kartında izler. Ticari haklarla ilgili işlemler için [KontrolSoft Lisans Sistemi’ni](lisans-sistemi.md) açar.

**Lisans Merkezi’nde** KontrolSoft personeli, Rebirth iş ortakları ve müşteri yetkilileri davetle ve zorunlu iki adımlı doğrulamayla giriş yapar. Genel Bakış ve Lisans işleri ekranları seçilen role göre açılır. İş ortağı yalnız yetkili olduğu müşteriler için talep oluşturur. Müşteri yetkilisi kendi kurumunun haklarını ve düğümlerini görür. Haklarının tarihli dökümünü alır, yeni düğümünü kaydeder. Hak bitişi ve kapasite sınırı için e-postayla uyarılır. Bu erişim, Merkez Paneli’nin tüm yönetim alanlarını açmaz.

<img src="gorseller/merkez-portfoy.svg" width="760" alt="Örnek portföyde lisans ve izleme ayrı sütunlardadır. Lisansı geçerli bir düğüm için dış izleme kapalı olabilir.">

## Müşterinin ilk gününden yenilemeye

Satış ekibi kurum kartından sözleşmeyi ve paket sürümünü takip eder. [Store](../urunler/store.md) ve muhasebe fiyatlandırmayı yürütür. Lisans Merkezi’nde bir artışın dayanağını, hak defteri hareketini ve düğümlere dağılımını incelersiniz. Özel destek seviyesini sözleşmede görürsünüz. Müşterinin çalışanlarına uygulama ve rol atamasını kendi yöneticisi yapar.

Panel müşteri kuruluşunun KontrolSoft ile ticari ilişkisini gösterir. Müşterinin kendi satış faturaları, belgeleri, çalışanlarının içerikleri ve şirket içi işlem geçmişi burada yer almaz. Bir kuruma hizmet vermek o kurumun diğer şirketlerine erişim sağlamaz.

**Deneme istekleri** de buraya gelir. KontrolSoft ürünün denemeye uygun olup olmadığına ve bitiş tarihine karar verir, sonucu müşteri [Store’da](../urunler/store.md) görür.

## Düğüm ne zaman yanıt verdi?

[Son lisans doğrulaması, son güncelleme kontrolü, kurulu sürüm, son sağlık sinyali ve güncel erişilebilirlik](sistem-sagligi.md#beş-ayrı-durum-bilgisi) ayrı gösterilir. Dış izleme kapalıysa az önce lisansını yenileyen düğüm bile **İzlenmiyor** görünür. Müşteri bu alanları ve gönderim geçmişini kendi [Node Admin](node-admin.md) panelinde inceleyebilir.

## Sürümü kademeli dağıtın

KontrolSoft imzalı sürümü önce kendi ortamında sınar. Ardından erken kanalı seçen müşterilere sunar. Sorun görülürse yeni dağıtım durur. Düzeltme yeniden sınandıktan sonra kararlı kanala kademeli geçilir.

<img src="gorseller/merkez-surum.svg" width="760" alt="İç kullanım, erken kanal ve kararlı kanal. Erken kanaldaki 20 düğümün 12’sinde başarı doğrulanmış, birinde sorun görülmüş, yedisinde sonuç bilinmiyor. Dağıtım duraklatılmış.">

Karar, iç kontroller ve paylaşım izni veren müşterilerden gelen bulgulara dayanır. Ölçülmeyen kurulumlar başarı sayılmaz. **KontrolSoft sürümü sunar, müşteri kurulum zamanını belirler.** Kapalı ağdaki müşterinin yetkilisi imzalı paketi buradan indirir, düğüme elle yükler.

## Satış, destek ve işletim

| İlişki | İş ortağının kapsamı |
|---|---|
| Satış iş ortağı | Yetkili olduğu müşterilerin lisans taleplerini açar ve sonucunu izler. |
| Destek iş ortağı | Kendisine atanmış talepler ve müşterinin paylaşmayı onayladığı bilgiler |
| Yönetilen hizmet sağlayıcısı | Müşterinin kendi düğümünde izin verdiği teknik işlemler |

Bir kurum üç görevi de üstlenebilir. İzinler ayrı verilir. KontrolSoft ve iş ortağı aynı [yerel yetki kontrollerinden](node-admin.md) geçer. Personel için müşteri düğümünde kalıcı hesap açılmaz. Destek talebi oluşturmak erişim izni vermez. Canlı tanılama için sistem sahibinin kapsamı ve süresi belli onayı gerekir.

<img src="gorseller/merkez-devir.svg" width="760" alt="Müşteri eski iş ortağının iznini hemen kesebilir, sınırlı süre tanıyabilir veya yeni kuruma ayrıca izin vererek planlı geçiş yapabilir.">

İş ortağı değişiminde eski yetkiyi hemen kaldırabilir veya yalnızca belirli işleri kapsayan bir devir süresi tanımlayabilirsiniz. Sürenin sonunda eski yetki kendiliğinden kapanır. Yeni kurum için ayrıca izin verirsiniz. Müşterinin lisansı, verileri ve sistem sahipliği korunur.

[Rebirth Status](status.md) · [Sistem Sağlığı](sistem-sagligi.md) · [Sistem Yönetim Paneli](node-admin.md)
