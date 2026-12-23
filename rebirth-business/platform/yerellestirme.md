# Rebirth Yerelleştirme

**Ekranınızı Türkçe kullanın, teklifinizi İngilizce gönderin, şirketin belge tarihini koruyun.**

23 Aralık 2026 · [Ortak hizmetler](hizmetler.md) · [Rebirth Business](../README.md)

Dubai’de çalışan Deniz, Türkiye’deki şirketi için bir teklif hazırlar. Türkçe menüleri kullanır, rakamları alıştığı biçimde okur ve İngilizce teklif gönderir. Arayüz dilini değiştirmek teklifin para birimini değiştirmez.

<img src="gorseller/yerel-tercih.svg" width="760" alt="Arayüz Türkçe, sayı biçimi İngilizce, ekran saati Dubai, şirket saati İstanbul, ülke paketi Türkiye, teklif dili İngilizce.">

## Altı ayrı seçim

Kişisel [tercihleriniz](yapilandirma.md) arayüz dilini, bölgesel gösterimi ve ekranda gördüğünüz saati belirler. Şirketin yasal saat dilimi ve ülke paketi kendi kayıtlarında tanımlanır. Dışarı gönderilen belgenin dili alıcıya ve belgeye göre seçilir.

Türkçe ve İngilizce arayüzler aynı kayıtlarla çalışır. Sayı, para, tarih ve ölçü birimi gösterimleri seçtiğiniz bölgeye uyar. Birimi farklı biçimde göstermek stok miktarını değiştirmez. Ürünün ana alanları ve temel çevirisi Ticari Çekirdek’teki ürün kartındadır. [Rebirth CMS](../urunler/cms.md#diller) ve [Rebirth Orbit](../urunler/orbit.md) yalnız noktaya özel metni üst katman olarak ekler; temel çeviriyi yeniden yazmaz.

Bir editör Türkçe arayüzle [Rebirth CMS’te İngilizce bir sayfa](../urunler/cms.md#diller) hazırlayabilir. Sayfanın dili, yazım yönü ve yayın durumu editörün arayüz dilinden bağımsızdır.

## Gece yarısını hangi saat belirler?

İstanbul’da 20 Aralık saat 23.30’da gerçekleşen bir işlem Dubai’de 21 Aralık saat 00.30 olarak görünür. Aynı anı iki yerel saatte izlersiniz. Belgenin iş tarihi, vadesi ve mali dönemi ekranın saat dilimine göre kaymaz.

<img src="gorseller/yerel-tarih.svg" width="760" alt="Tek bir olayın İstanbul ve Dubai gösterimi farklı günlere düşüyor. Şirketin 20 Aralık tarihli belgesi değişmiyor.">

## Ülke paketleri

Aynı müşteri alanındaki iki şirket farklı ülke paketleri seçebilir. Paket, ülkeye özgü tanımları, belge biçimlerini, doğrulama kurallarını ve e-belge standartlarını geçerlilik tarihleriyle birlikte sunar. İlgili iş uygulaması o tarihteki kuralları kullanarak hesabı yapar. [Çıktı Merkezi](../urunler/cikti.md) uygun şablonu ve izin verilen belge dilini uygular.

**Türkiye ülke paketi** şu elektronik belge ve defter türlerini kapsar: e-Fatura, e-Arşiv, e-İrsaliye ve e-Defter. Ticari ileti izinlerinde İleti Yönetim Sistemi (İYS) kurallarını uygular. Mali müşavire aktarım bu belge ve defterlerin dışa aktarımıyla yapılır. Mevzuat yorumu, şartnameler, eşikler, süreler ve kurum bağlantıları ülke paketinin kendi bilgi kaynaklarındadır; katalogda yazılmaz.

<a id="ulkeler"></a>

### Ülke paketleri bir bakışta

| | Türkiye | Birleşik Arap Emirlikleri | Suudi Arabistan | Amerika Birleşik Devletleri |
|---|---|---|---|---|
| Belge dili | Türkçe, İngilizce | Arapça, İngilizce | Arapça, İngilizce | İngilizce |
| Yazım yönü | Soldan sağa | Arapça belgede sağdan sola | Arapça belgede sağdan sola | Soldan sağa |
| Para birimi | Türk lirası | BAE dirhemi | Suudi riyali | ABD doları |
| Elektronik belge türleri | e-Fatura, e-Arşiv, e-İrsaliye, e-Defter | İşletmeler ve kamu arasında yapılandırılmış elektronik fatura ve alacak dekontu | Vergi faturası (işletmeye), basitleştirilmiş vergi faturası (tüketiciye), alacak ve borç dekontları | İşletmeler arasında zorunlu elektronik belge yok; fatura ve alacak dekontu PDF veya yapılandırılmış biçimde, kamuya satışta istenen elektronik fatura |
| Ülke paketinde yerleşik | Belge türleri, alanlar, doğrulama, numaralama, vergi hesabı, hesap planı şablonu, iş günü takvimi | Belge türleri, alanlar, doğrulama, vergi hesabı, iş günü takvimi | Belge türleri, alanlar, doğrulama, belge zinciri ve karekod, vergi hesabı, iş günü takvimi | Belge türleri, alanlar, eyalet ve posta kodu adres biçimi, muafiyet belgesi kaydı, iş günü takvimi |
| Entegrasyonla çözülen | Belgenin iletimi, yetkili elektronik belge sağlayıcısı üzerinden | Belgenin iletimi ve vergi idaresine raporlanması, yetkili hizmet sağlayıcısı üzerinden | Belgenin onaya ve bildirime gönderilmesi, vergi idaresinin sistemiyle | Eyalet ve yerel satış vergisi oranları, yetkili vergi hesaplama sağlayıcısından |
| Beyan | Beyana esas raporlar ve defterler ülke paketinde; beyanın gönderimi mali müşavirde | Beyana esas raporlar ülke paketinde | Beyana esas raporlar ülke paketinde | Satış vergisi beyanına esas raporlar ülke paketinde; beyanın gönderimi vergi hesaplama sağlayıcısında veya mali danışmanda |

Sağlayıcı bağlantıları [Entegrasyon Merkezi](../urunler/entegrasyon.md)’nden kurulur; sonucu belirsiz belge kendiliğinden yeniden gönderilmez. Tüketiciye satışta belge yükümlülüğü ülkeden ülkeye değişir; [POS](../urunler/pos.md) ve [E-Ticaret](../urunler/e-ticaret.md) hangi belgenin gerektiğini ülke paketinden öğrenir. Başka ülkelerin paketleri eklendikçe bu tabloya sütun olarak girer.

Yeni bir paket sürümü geçmişte kesinleşmiş belgeleri değiştirmez. Bir arayüz dilinin bulunması o ülkedeki bütün mevzuat işlemlerinin desteklendiği anlamına gelmez.

[Çalışma bağlamı](sirket-yapisi-ve-calisma-baglami.md) · [Ürün haritası](../README.md)
