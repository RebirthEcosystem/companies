# Rebirth ERP

**Bir satıştan geriye hangi sorular kalır?**

20 Aralık 2026 · Ürün fikri ve kullanım örnekleri · [İki sayfalık PDF](erp.pdf)

## Bir işlemin tamamı

Bayi yirmi sandalye sipariş ediyor. On sekizi teslim ediliyor, ikisi sonraya kalıyor. Bayi bir ürünü iade edip kalan tutarın bir kısmını ödüyor. Satış, depo ve finans aynı olayın farklı parçalarını görüyor. Rebirth ERP’nin amacı, herkesin kendi işini yaparken bu parçaların birbirine nasıl bağlandığını da görebilmesi.

## Arka planda çalışan işlemler

[5.000 faturayı dışa aktarırken](../platform/olay-ve-isleme-altyapisi.md) teklif hazırlamaya devam edin. İlerlemeyi ve sonucu ERP’de görün. İskonto sınırınızı ERP’de belirleyin. [Ortak Otomasyon hizmeti](../platform/hizmetler.md) sınırı aşan teklifin onayını izler. Bunun için ayrıca Rebirth Otomasyon satın almanız gerekmez.

## Tezgâhta çalışma

Kullanıcı teklif satırında ürün rehberini açar, varyantı seçer ve doğru satıra döner. Seçilen varyantın barkodu okutulduysa beden veya renk tekrar sorulmaz. Klavye komutları odaktaki pencereyi izler. Cari hesabı kontrol etmek için teklif kapatılmaz.

## İşletme büyüdüğünde

Satın alma, stok, satış, finans ve muhasebe aynı ticari temelde ilerler. Bayi portalı, mağaza, üretim ve e-ticaret bu temelden yararlanır. Yetkili yöneticiler şirketlerin sonuçlarını salt okunur grup raporunda karşılaştırabilir. Üst çubukta [çalışma şirketinizi](../platform/sirket-yapisi-ve-calisma-baglami.md), şubeyi ve mali dönemi görürsünüz. Menüden **Yeni fatura** dediğinizde formda çalışma şirketiniz açıkça gösterilir.

## Ürün nerede satışa çıkacak?

Ürün Kartı’nda **Yayına Hazırlık** ile mağaza, site, portal ve pazaryeri mağazalarını seçer, her noktada eksik olan bilgileri görürsünüz. ERP hazırlığı hesaplar. [Rebirth Orbit](orbit.md) kullanıyorsanız Yayın Matrisi aynı [ürün–nokta atamasını](../platform/satis-ve-yayin-noktalari.md) açar. Noktaya özel sunumu Orbit’te yönetirsiniz.

Ürün analizlerindeki **Satış Noktası Performansı**, satışları belgede kayıtlı noktaya göre karşılaştırır. Siparişin çıktığı depo tek başına satışın nereden geldiğini göstermez.

## Teklifi kime gönderirsiniz?

Cari kartta [Kişi ve Kuruluş Hizmeti](../platform/kisi-ve-kurulus.md) üzerinden güncel satın alma sorumlusunu seçersiniz. Muhatap değiştiğinde önceki teklif ve bakiyeler ait oldukları caride kalır. [AI Contacts](ai-contacts.md) kullanıyorsanız son görüşmede verdiğiniz sözü de inceleyebilirsiniz.

## Tekliften dayanağa

Ürün kartında [AI Drive’dan seçtiğiniz fotoğraf](ai-drive.md#bağ) güncel sürümü izler. Gönderdiğiniz teklif müşterinin gördüğü sürümü saklar. Muhasebede ise fişin dayanağı taslak boyunca güncellenebilir. Zorunlu dayanak şirket adına korunup kullanılan sürüme sabitlenmeden fiş kesinleşmez. Bir dekont eklemek kendiliğinden tahsilat oluşturmaz.

## E-postadan satış siparişine

[AI Mail’den](ai-mail.md#gelen-e-postadan-iş-kaydına) gelen 40 adet M2 sandalye talebini kaynak iletiyle yan yana inceleyin. ERP’de müşteri, ürün, fiyat ve teslim koşullarını doğrulayıp yetkinizle siparişi kesinleştirin. Müşterinin istediği tarih taslakta kalır, kendiliğinden teslim taahhüdüne dönüşmez.

<img src="gorseller/mail-siparis.svg" width="800" alt="E-postadan hazırlanan sipariş taslağında eksik fiyat ve teyit bekleyen teslim tarihi gösteriliyor.">

E-postadaki banka hesabı değişikliği veya ödeme isteği otomatik olarak işlenmez. [Güvenlik incelemesi](ai-mail.md#banka-bilgisi-değiştiğinde) ile ticari onay ayrı yürür.

## Siparişten fatura oluşturma

Çalışma şirketiniz Mobilya A.Ş. iken İnşaat A.Ş.’nin **#1824** numaralı siparişini açtınız. Siparişte **Fatura oluştur** komutunu seçtiğinizde Rebirth, kaynak siparişi ve faturanın hangi şirket adına oluşturulacağını gösterir.

<img src="gorseller/erp-sirket-onayi.svg" width="720" alt="Çalışma şirketi Mobilya A.Ş. Sipariş 1824 ve oluşturulacak fatura İnşaat A.Ş.’ye ait. Kullanıcı vazgeçebilir veya İnşaat A.Ş. adına devam edebilir.">

**İnşaat A.Ş. adına devam et** seçeneğiyle yalnızca bu işlemi onaylarsınız. Vazgeçerseniz fatura oluşmaz. Her iki durumda da çalışma şirketiniz Mobilya A.Ş. olarak kalır.

Bir belgeyi **Kopyala** komutuyla çoğaltırken de hedef şirketi açıkça görürsünüz. Kaynak belge yerinde kalır. İşlem şirketi çalışma şirketinizden farklıysa yeni belge üretmek veya mali sonuç doğuran bir işlem yapmak için açık onay gerekir. İlgili şirkette işlem yetkiniz yoksa onayla ilerleyemezsiniz.

## Aralıkta kesilen fatura, ocakta gelen ödeme

Mobilya A.Ş. 28 Aralık 2026’da Deniz Otelcilik’e 100.000 TL’lik bir fatura keser. Yıl sonunda alacak hâlâ açıktır. 15 Ocak 2027’de ödeme geldiğinde muhasebeci tahsilatı doğrudan aralık ayındaki faturayla eşleştirir.

<img src="../platform/gorseller/baglam-donem.svg" width="720" alt="28 Aralık 2026 tarihli F-1048 faturası 15 Ocak 2027’de 100.000 TL tahsilatla kapanıyor. Kalan alacak sıfır.">

Aralık sonu raporunda açık alacak görünür. Ocak ayındaki tahsilattan sonra aynı faturanın kalan bakiyesi sıfırdır. Ödeme ocak ayına kaydedilir ve aralık dönemindeki kayıtlar değişmez.

Mali yıl seçimi çalışma tarihlerini ve rapor filtrelerini belirler. Cari hesap, stok, kasa, banka, çek ve senet hareketleri yıllar boyunca aynı geçmişte izlenir. Bu kayıtları yeni yıla kopyalamak gerekmez. Muhasebenin dönem sonu kontrolleri, kapanış ve açılış kayıtları ayrıca yürütülür.

## Nerede fark yaratmak istiyoruz?

Aynı bayi siparişini iki sistemde baştan sona deneyelim. Kaç bilgi yeniden yazıldı? Fiyatın kaynağını bulmak için kaç ekran değişti? Kısmi sevkiyattan sonra kalan miktarı satışçı ve depo aynı şekilde açıklayabiliyor mu? Bu sorular karşılaştırılabilir bir gösterim sağlar.

## Bir adım daha

Kullanıcı “Bu hesap neden açık?” dediğinde [Rebirth AI Asistan](../platform/rebirth-ai.md) faturayı, kısmi ödemeyi ve iade belgesini ilişkilendirir. Temsilci işlemi kendisi yapabilir veya yetkili ajandan taslak isteyebilir. İki yol aynı iş kurallarına dayanır.

## Bugün ne gösterilebilir?

Hedef müşteriye gösterilebilir bütünleşik bir prototip. Ticari kayıtların gerçek müşteride çalışması ayrı bir teslim ve kabul konusudur. Hız veya rakiplere üstünlük iddiası için aynı senaryoda süre, hata, fare kullanımı ve yeniden giriş ölçümleri gerekir.

---

Kaynak · Rebirth Yazılım Özeti · 3606, 3693, 19262 ve 37435 · kısa tanıtım

[Ürün haritası](../README.md) · [Brief rehberi](../rehber.md)
