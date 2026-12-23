# Çatı · KontrolSoft merkezi hizmetleri

23 Aralık 2026 · [Rebirth Business](../README.md)

**Çatı**, KontrolSoft’un üretici ve hizmet sağlayıcı olarak müşteri ilişkilerini, ticari hakları, düğüm kayıtlarını, sürüm dağıtımını ve destek süreçlerini yönettiği altyapıdır.

| Bileşen | Görevi |
|---|---|
| [Rebirth Merkez Paneli](merkez-paneli.md) | KontrolSoft personeli ve yetkili iş ortakları müşteri portföyünü yönetir, sürüm sunar ve destek taleplerini izler. |
| [KontrolSoft Lisans Sistemi](lisans-sistemi.md) | Lisans Merkezi’nde müşteri ve Rebirth iş ortağı (bayi) taleplerini, sözleşmeleri, hak hareketlerini ve düğüm tahsislerini izlersiniz. |
| [Rebirth Status](status.md) | Merkezi hizmetlerin durumunu, olay geçmişini ve planlı bakımları yayımlar. |

Rebirth Hesabı ile bireysel uygulamalar AI Identity, AI Mail, AI Contacts, AI Files ve AI Calendar Çatı’nın parçası değildir; kendi ürün alanlarında kalır. Bir hizmetin durumunun Status’te yayımlanması o hizmeti Çatı’ya taşımaz.

## Müşterinin düğümünde kim karar verir?

Örneğin KontrolSoft kararlı kanala güncelleme sunduğunda kurulum zamanını müşteri belirler. [Rebirth Sistem Yönetim Paneli](node-admin.md) müşterinin kendi düğümündedir. İşletim yetkisini burada verir ve geri alırsınız. [Yönetim Merkezi](../urunler/yonetim.md) ise şirket içindeki kişi ve rol atamalarını yönetir.

[Store](../urunler/store.md) üzerinden kapasite almak, bir çalışana belge erişimi vermez. Çatı müşterinin iş kayıtlarını toplamaz. Lisans bildirimi, harici izleme ve destek paylaşımı ayrı amaçlara hizmet eder.

[Lisans Denetimi](lisans-denetimi.md) hakkı işlem anında değerlendirir. Bu kontrol kullanıcıya rol atamaz.

## Ticari haklar ve dağıtım

Müşteri, Rebirth’ü kullanan kurumdur. Rebirth iş ortağı (bayi), yetkili olduğu kurum adına talep açabilir. Talep onaylandığında ticari hak doğar. Müşterinin kendi uygulamalarındaki verileri görme yetkisi iş ortağına geçmez. İş uygulamalarındaki “bayi” müşterinin kendi bayisidir; [sözlükte](../sozluk.md) iki ayrı kavramdır.

[Store](../urunler/store.md) üzerinden bir ürün veya paket seçersiniz. Sözleşme kullanım koşullarını belirler. Lisans Merkezi hakkı kaynağıyla birlikte deftere işler. Yetkili kişi hakkı düğümlere tahsis eder. Her düğüm kendi payını imzalı belgeyle alır.

<img src="gorseller/lisans-akis.svg" width="880" alt="Sözleşme, hak defteri, tahsis ve düğüme özel imzalı belge.">

[Standart ERP serisini, tekil paketleri ve özel destek seviyelerini inceleyin](lisans-sistemi.md). Kurumunuz için özel bir paket tanımlanabilir. Destek hizmetinizin seviyesi sözleşmede kalır ve düğümdeki uygulama haklarınızı değiştirmez.

**Sürüm kanalı** — Müşteri düğümünün hangi sürüm akışından (ör. kararlı, erken) güncelleme alacağını belirler.

[Ürün haritası](../README.md)
