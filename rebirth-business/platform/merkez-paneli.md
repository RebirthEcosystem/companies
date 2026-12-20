# Rebirth Merkez Paneli

**Bir sürümü binlerce müşteriye sunarken her düğümün kurulum tercihini koruyun.**

20 Aralık 2026 · [Çatı](cati.md) · [Rebirth Business](../README.md)

KontrolSoft ekibi bir müşterinin sözleşmesini, lisans kapasitesini, kayıtlı düğümlerini, sürüm kanalını ve destek taleplerini aynı kurum kartından izler. Rebirth personeli ve yetkilendirilmiş bayiler kendi kurumsal kimlikleriyle, geçiş anahtarı veya çok adımlı doğrulamayla giriş yapar. Her kişi yalnızca görevi kapsamındaki müşterileri ve işlemleri görür.

<img src="gorseller/merkez-portfoy.svg" width="760" alt="Örnek portföyde lisans ve izleme ayrı sütunlardadır. Lisansı geçerli bir düğüm için dış izleme kapalı olabilir.">

## Müşterinin ilk gününden yenilemeye

Satış ekibi sözleşmeyi, paketi, kullanıcı kapasitesini ve faturalamayı takip eder. [KontrolSoft Lisans Sistemi](cati.md) ticari hakları tanımlar. Kurulum sırasında müşteri düğümü etkinleşir. [Store](../urunler/store.md) üzerinden edinilen ek haklar aynı lisansa yansır. Kimin uygulamaya gireceğine ve hangi işlemleri yapacağına müşteri karar verir.

Panel müşteri kuruluşunun KontrolSoft ile ticari ilişkisini gösterir. Müşterinin kendi satış faturaları, belgeleri, çalışanlarının içerikleri ve şirket içi işlem geçmişi burada yer almaz. Bir kuruma hizmet vermek o kurumun diğer şirketlerine erişim sağlamaz.

## Düğüm ne zaman yanıt verdi?

[Son lisans doğrulaması, son güncelleme kontrolü, kurulu sürüm, son sağlık sinyali ve güncel erişilebilirlik](sistem-sagligi.md#beş-ayrı-durum-bilgisi) ayrı gösterilir. Dış izleme kapalıysa bir dakika önce lisansını yenileyen düğüm bile **İzlenmiyor** görünür. Müşteri bu alanları ve gönderim geçmişini kendi [Node Admin](node-admin.md) panelinde inceleyebilir.

## Sürümü kademeli dağıtın

KontrolSoft imzalı sürümü önce kendi ortamında sınar. Ardından erken kanalı seçen müşterilere sunar. Sorun görülürse yeni dağıtım durur. Düzeltme yeniden sınandıktan sonra kararlı kanala kademeli geçilir.

<img src="gorseller/merkez-surum.svg" width="760" alt="İç kullanım, erken kanal ve kararlı kanal. Erken kanaldaki 20 düğümün 12’sinde başarı doğrulanmış, birinde sorun görülmüş, yedisinde sonuç bilinmiyor. Dağıtım duraklatılmış.">

Karar, iç kontroller ve paylaşım izni veren müşterilerden gelen bulgulara dayanır. Ölçülmeyen kurulumlar başarı sayılmaz. **KontrolSoft sürümü sunar, müşteri kurulum zamanını belirler.** Kapalı ağdaki müşteri imzalı paketi elle yükler.

## Satış, destek ve işletim

| İlişki | Bayinin kapsamı |
|---|---|
| Satış bayisi | Yetkili olduğu müşterilerin teklif, sözleşme ve lisans işlemleri |
| Destek iş ortağı | Kendisine atanmış talepler ve müşterinin paylaşmayı onayladığı bilgiler |
| Yönetilen hizmet sağlayıcısı | Müşterinin kendi düğümünde izin verdiği teknik işlemler |

Bir kurum üç görevi de üstlenebilir. İzinler ayrı verilir. KontrolSoft ve bayi aynı [yerel yetki kontrollerinden](node-admin.md) geçer. Personel için müşteri düğümünde kalıcı hesap açılmaz. Destek talebi oluşturmak erişim izni vermez. Canlı tanılama için sistem sahibinin kapsamı ve süresi belli onayı gerekir.

<img src="gorseller/merkez-devir.svg" width="760" alt="Müşteri eski bayinin iznini hemen kesebilir, sınırlı süre tanıyabilir veya yeni kuruma ayrıca izin vererek planlı geçiş yapabilir.">

Bayi değişiminde eski yetkiyi hemen kaldırabilir veya yalnızca belirli işleri kapsayan bir devir süresi tanımlayabilirsiniz. Sürenin sonunda eski yetki kendiliğinden kapanır. Yeni kurum için ayrıca izin verirsiniz. Müşterinin lisansı, verileri ve sistem sahipliği korunur.

[Rebirth Status](status.md) · [Sistem Sağlığı](sistem-sagligi.md) · [Sistem Yönetim Paneli](node-admin.md)
