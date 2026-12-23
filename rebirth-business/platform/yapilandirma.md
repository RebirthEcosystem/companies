# Rebirth Yapılandırma

**Bir ayarın nereden geldiğini, kimleri etkilediğini ve neden değiştirilemediğini görün.**

23 Aralık 2026 · [Ortak hizmetler](hizmetler.md) · [Rebirth Business](../README.md)

Elif destek talepleri için SMS’i seçmiş. Şirketi SMS kullanımını kapattığında tercihi silinmiyor. Elif, geçerli kanalın neden uygulama içi bildirim olduğunu ve hangi politikanın öncelik aldığını kendi ekranında görüyor.

<img src="gorseller/ayar-koken.svg" width="760" alt="Elif’in SMS tercihi korunuyor. Mobilya A.Ş. politikası SMS’i kapattığı için izin verilen uygulama içi kanal kullanılıyor.">

## Aynı ayara iki yoldan ulaşın

[Yönetim Merkezi](../urunler/yonetim.md) içindeki ayar kataloğunda “bildirim” araması yapabilir veya Destek Masası’ndan ilgili ayarı açabilirsiniz. İki yol aynı tanıma ulaşır. Uygulama hangi ayarı hangi düzeylerde kullanacağını bildirir. Yapılandırma geçerli değeri ve kaynağını gösterir.

Sistem, müşteri alanı (tenant), şirket, işletme, şube ve kullanıcı düzeylerinden yalnızca ilgili olanlar devreye girer. En özel geçerli değer uygulanır. Üst düzeyde kilitlenen politika alt düzeyde değiştirilemez. Ayar değiştirmek yeni bir işlem yetkisi vermez.

**Ayarları yönetmek, ayarın etkilediği iş kayıtlarını görme yetkisi vermez.** Örneğin fatura numara serisini düzenleyen kişi, faturaları ancak ayrıca okuma yetkisi varsa açabilir. Etki önizlemesi ve değişiklik geçmişi de aynı erişim sınırını korur.

| Ayar türü | Kullanım örneği |
|---|---|
| Politika | Şirketin SMS gönderimini sınırlandırması |
| Varsayılan | Yeni teklifte şubenin ödeme koşulunun seçilmesi |
| Tercih | Tema kullanıcıyı izlerken pencere yerleşiminin cihazda kalması |
| Liste | Kullanılmış cari grup kodunun eski kayıtlarda korunup yeni seçimlere kapatılması |
| Gizli değer | Bağlantı bilgisinin tanımlı olup olmadığının gösterilmesi. Değeri [Gizli Anahtarlar](gizli-anahtarlar.md) korur. |

## Yayından önce değişikliği deneyin

Geniş kapsamlı değişiklikleri yayımlamadan önce etki önizlemesinde uygulamaları, şubeleri ve istisnaları incelersiniz. Birden fazla ayarı paket halinde prova edebilirsiniz. Kritik değişiklikler ikinci onaydan geçer. [Geçmişte](denetim.md) eski değeri, gerekçeyi ve onayı görürsünüz.

<img src="gorseller/ayar-prova.svg" width="760" alt="Şirketin ödeme süresi 30 günden 45 güne çıkıyor. Sekiz şubenin altısı yeni değeri devralıyor, iki şubede özel koşul korunuyor.">

## Kayda kendi alanınızı ekleyin

Cari kartta “bayi sınıfı” veya üründe “kumaş kartelası” gibi bir **ek alan** tanımlarsınız. Şirketin ortak **etiket listesi**, [formları](ortak-yetenekler.md#form) ve saklama kuralları da buradadır. Ek alan listede, içe aktarmada, raporda ve çıktıda kullanılır; fiyatı, stoku veya muhasebeyi etkilemez. [Ek alan ve etiket](ortak-yetenekler.md#ek-alan)

## Belge numarası ve görünüm

Belge türü, şirket, şube ve yıl için geçerli seriyi kontrol edersiniz. Önizleme numara tüketmez. Zorunlu seri eksikse kesinleştirme durur. e-Belgede biçim kilitlidir. İzin verilen iç belgelerde sayacı ileri almak için gerekçe ve iki onay gerekir. Seri tanımını geri almak kullanılmış numaraları yeniden açmaz.

Ekrandaki ondalık basamak sayısını değiştirmek kayıtlı tutarı veya hesabı değiştirmez. [Çıktı Merkezi](../urunler/cikti.md) belgeye uygulanacak şablonu ve baskı kurallarını seçer. Kesinleşmiş belgeler özgün görünümünü korur.

[Yerelleştirme](yerellestirme.md) · [Bildirim Merkezi](../urunler/bildirim.md) · [Ürün haritası](../README.md)
