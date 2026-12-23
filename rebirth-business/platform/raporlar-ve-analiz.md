# Raporlar ve Analiz

**“Bu ay kaç teklif verdik, kaçı siparişe döndü?”** Yalnız CRM kullanıyorsanız da bu sorunun yanıtını alırsınız. Raporlar ve Analiz, kullandığınız bütün Rebirth uygulamalarının raporlarını tek ekranda toplar.

23 Aralık 2026 · [Ortak hizmetler](hizmetler.md) · [Ortak deneyim](deneyim.md) · [Rebirth Business](../README.md)

<img src="gorseller/rapor-merkez.svg" width="800" alt="Ece’nin Rolüm için sekmesinde ERP, CRM, Orbit ve Servis Yönetimi raporları iş sorularıyla listeleniyor.">

*Şirketler, kampanyalar ve tutarlar örnektir.*

## Raporlarıma nereden ulaşırım?

| Nereden? | Ne görürsünüz? |
|---|---|
| [Hub](../urunler/hub.md) › Raporlar ve Analiz | Yetkili olduğunuz bütün uygulamaların raporları |
| Uygulamadaki **Raporlar** satırı | Aynı ekran, yalnız o uygulamanın raporlarıyla. Süzgeci kaldırınca bütününe geçersiniz. |
| [Home](../urunler/home.md) kartı | Sabitlediğiniz görünümün özeti |

**ERP satın almanız gerekmez.** Yalnız Servis Yönetimi kullanan bir işletme kendi servis raporlarını görür. Mali dönem ve hesap planı gibi kavramlar yalnız ERP raporlarında çıkar.

Ekran **Rolüm için** sekmesiyle açılır. Sık baktıklarınızı sabitler, süzdüğünüz hâli görünüm olarak kaydedersiniz. Çok şirketli kurumda yetkili kişi salt okunur **Grup raporu**nu açar.

## Hangi soruya hangi uygulama yanıt verir?

| Uygulama | Örnek sorular |
|---|---|
| [ERP](../urunler/erp.md#analiz) | Brüt kârım neden düştü? Hangi alacak gecikti? Kasada ne kadar var? |
| [CRM](../urunler/crm.md) | Fırsatlar hangi aşamada kayboluyor? Hangi kaynak satış getiriyor? |
| [Orbit](../urunler/orbit.md) · [E-Ticaret](../urunler/e-ticaret.md) · [B2B](../urunler/b2b.md) · [POS](../urunler/pos.md) | Hangi nokta ne kadar sattı? İade nerede yoğunlaşıyor? |
| [Servis Yönetimi](../urunler/servis-yonetimi.md) | İşler kaç günde kapanıyor? Kaç arıza için ikinci kez gidildi? |
| [C2C Pazaryeri](../urunler/c2c.md) | Pazarın hacmi ne? Satışların kaçında uyuşmazlık çıktı? |
| [HR](../urunler/hr.md) | Kadro nasıl değişti? İzin ve fazla çalışma nerede birikti? |
| [WORK](../urunler/work.md) · [LMS](../urunler/lms.md) | Hangi projeler gecikiyor? Zorunlu eğitimde kim eksik? |
| [İletişim Merkezi](../urunler/iletisim.md) | Kaç ileti ulaştı, ulaşmayanların nedeni ne? |

Üzerinden karar verdiğiniz ekranlar uygulamalarında kalır: [CRM tahmini](../urunler/crm.md#tahmin), [Destek Masası hizmet kalitesi](../urunler/destek-masasi.md#hizmet-kalitesini-ölçün), [servis arıza analizi](../urunler/servis-yonetimi.md), [taşıyıcı performansı](../urunler/lojistik.md) ve [pazaryeri mutabakatı](../urunler/orbit.md).

<a id="olcu"></a>

## İki raporda neden aynı satış tutarını görürüm?

**Bir sayının tek tanımı vardır ve onu sahibi yapar.** Net satışı ticari kayıtlar, izin gününü HR tanımlar. Fırsat tutarı, sipariş, satış ve tahsilat ayrı ölçülerdir; biri ötekinin adıyla yazılmaz.

Her raporun başında **Nasıl hesaplandı?** satırı bulunur. Hangi tarihin esas alındığını, para birimini ve kuru, iade ve indirimin nasıl işlendiğini, verinin saatini buradan görürsünüz. Bakiye ve yaşlandırma güncel kayıttan okunur. Eğilim özetlerinde son güncelleme saati yazar.

### Bu kampanya ne kazandırdı?

<img src="gorseller/rapor-olcu.svg" width="800" alt="Aynı kampanyada 180.000 TL ek satış, 60.000 TL brüt kâr ve 55.000 TL gider düşülmüş katkı ayrı gösteriliyor. Altta hesaplama dayanağı var.">

Mesajı alan müşteriler [kontrol grubuna kıyasla](../urunler/pazarlama-sadakat.md#olcum) 20 sandalye fazla aldı. Ek satışı Pazarlama ve Sadakat ölçer, kârı maliyet kaydını tutan ERP ya da harici ERP belirler. Ek satış, brüt kâr ve kampanya gideri düşülmüş katkı üç ayrı tutardır. Maliyet bilgisi yoksa kâr gösterilmez, eksik tutar sıfır yazılmaz.

## Görmemem gereken bir sayı rapordan çıkarılabilir mi?

Rapor yeni bir yetki vermez. Göremediğiniz sütun kapalı gelir ve nedenini yazar. [Gizli bir tutarın](rebirth-ai.md#bir-yanıtı-kimler-görebilir) iki raporu karşılaştırarak ya da toplamdan çıkararak bulunması mümkünse o rapor size hiç gösterilmez. Aynı kural kayıtlı görünümde ve dışa aktarmada da geçerlidir. Dışa aktarmak ayrı izin ister.

Kurumsal veriler müşterinin düğümünde kalır. Rapor hazırlamak için kayıtlar KontrolSoft’ta veya başka bir düğümde toplanmaz. Kişisel AI Mail, AI Contacts, AI Identity, AI Files ve AI Calendar verileriniz şirket raporlarına girmez.

## Rapordan sonra

[Çıktı Merkezi](../urunler/cikti.md) raporu şirketinizin düzeniyle yazdırır veya PDF olarak hazırlar; hesaplamayı değiştirmez. [AI Asistan](ai-asistan.md) farkın nedenini kaynak kayıtlarla açıklar, sayıyı kendisi hesaplamaz. Kararı ekipçe değerlendirecekseniz çalışmayı [Meridian’a](../urunler/meridian.md) taşırsınız. Telefonda raporu okur, dışa aktarmayı masaüstünde yaparsınız.

**Nasıl edinilir?** Ayrıca satılmaz. Her kurulumda bulunur ve kullandığınız uygulamaların raporlarını gösterir.

[Ürün haritası](../README.md) · [ERP](../urunler/erp.md) · [Çıktı Merkezi](../urunler/cikti.md) · [Home](../urunler/home.md)
