# Rebirth Veri Entegrasyon Stüdyosu

**Tedarikçinizin dosyasını kendi düzeninde alın. Rebirth’te hangi bilginin nereye gideceğini bir kez gösterin.**

23 Aralık 2026 · [Rebirth Business](../README.md) · [Entegrasyon Merkezi](entegrasyon.md)

Veri Entegrasyon Stüdyosu, hazır aktarım şablonu bulunmayan tablo dosyalarını, XML ve JSON verilerini stok, cari, fatura ve diğer iş kayıtlarına dönüştürmenizi sağlar. Stüdyo’yu çalıştığınız listedeki **İçe aktar** düğmesinden, aramadan veya Tezgâh’ta **Tümü** menüsündeki ortak araçlardan açabilirsiniz. Stok ekranından başladığınızda hedef kayıt türü hazır gelir.

## Yapay zekâ alanları önerir, eşlemeyi siz seçersiniz

Almanya’daki tedarikçiniz yeni fiyat listesini gönderdi. Stüdyo sütun başlıklarını, örnek satırları, veri tiplerini ve daha önce onayladığınız eşlemeleri birlikte inceler. Her önerinin yanında güven puanını görürsünüz.

<img src="gorseller/veri-esleme.svg" width="720" alt="Artikelnummer stok koduyla, Bezeichnung ürün adıyla, Einkaufspreis alış fiyatıyla eşleşiyor. Mehrwertsteuer inceleme bekliyor. Wert 2 için hedef önerilmiyor.">

**Artikelnummer** sütunundaki M2-01 ve M2-02 değerleri stok koduna uygun görünüyor. **Mehrwertsteuer** için önerilen KDV alanını incelerken iki ayrı kararı siz verirsiniz. Sütun hangi bilgiyi taşıyor? Dosyadaki oran hedef kayıtta kullanılabilir mi? Sütunun anlamına duyulan yüksek güven, vergi oranını kesinleştirmez.

**Wert 2** gibi anlamı belirsiz bir sütunu elle eşleştirebilir veya zorunlu bir alanı karşılamıyorsa aktarım dışında bırakabilirsiniz. Görseldeki puanlar örnektir. **Güven puanı kayıt yazma yetkisi vermez.**

[AI Mail’de](ai-mail.md#gelen-e-postadan-iş-kaydına) tedarikçinin fiyat listesi ekini seçin. Ürün kodunu, para birimini ve yeni fiyatı eşleştirin. Mevcut fiyatlarla farkları önizlemede görürsünüz. Ekin gelmesi fiyatları değiştirmez. Yetkili kullanıcı aktarılacak satırları onaylar.

## Hataları kayıt açılmadan bulun

<img src="gorseller/veri-dogrulama.svg" width="720" alt="Dört satırdan ikisi hazır. Dördüncü satırın stok kodu eksik. Beşinci satırdaki M2-01 kodu ikinci satırla aynı.">

Önizlemede kaynak satırla oluşacak kaydı karşılaştırın. Dördüncü satırdaki eksik stok kodunu tamamlayın. Beşinci satırdaki ürünün ikinci satırla aynı olup olmadığını inceleyin. Stüdyo eksik zorunlu alanları gösterir ve mükerrerlik şüphesi taşıyan kayıtları kararınıza sunar.

Sayı ve tarih biçimlerini, birim dönüşümlerini ve alan eşlemelerini kontrol ettikten sonra şablonu tedarikçi adıyla kaydedin. Sonraki dosyada aynı kurallar yeniden uygulanır. Beklenen bir sütun değişmişse aktarım öncesi doğrulamada farkı görürsünüz.

### Mevcut ürünlerimin üzerine yazılır mı?

Aktarımın başında yalnız yeni kayıt mı açılacağını, mevcutların mı güncelleneceğini, ikisinin birden mi yapılacağını seçersiniz. Kaydın hangi alana göre eşleşeceğini de siz belirlersiniz. Provada her satırın eski ve yeni değerini yan yana görür, istemediğiniz satırı çıkarırsınız. **Dosyadaki boş hücre mevcut bilgiyi silmez.** Silmesini isterseniz provada ayrıca gösterilir.

Aktarılamayan satırları nedeniyle indirir, düzeltip aynı aktarıma geri verirsiniz; yazılmış satır ikinci kez yazılmaz. Süren aktarımı durdurabilir, kalanını sonra sürdürebilirsiniz. Durdurmak yazılmış kayıtları geri almaz.

## İlişkili kayıtlar nasıl oluşur?

Bir satış faturasındaki müşteri kodu mevcut cari karta, ürün kodları da stok kartlarına bağlanır. İş kuralları ve kaynak verileri yeterliyse Stüdyo, fatura satırlarını ve gerekli kayıt ilişkilerini ayrıca eşlemenize gerek kalmadan oluşturur.

Aynı müşteri kodu birden fazla adayla eşleşiyorsa seçimi siz yaparsınız. Yeni bir cari kartı gerekiyorsa zorunlu bilgiler ve kart açma yetkisi kontrol edilir. **Ana kayıt ve ilişkili kayıtlar aynı şirketin sınırları içinde, ilgili uygulamanın kurallarıyla oluşturulur.**

## Web sitesini taşırken

[Rebirth CMS’e geçerken](cms.md#tasima) eski sitenizden aldığınız dosyadaki sayfa başlığını, dili, içeriği ve eski adresi eşleyin. Prova sırasında iki eski sayfanın aynı yeni adresi kullandığını görebilirsiniz. Çakışmayı giderip yönlendirmeleri kontrol ettikten sonra aktarımı başlatın. Aktarım siteyi kendiliğinden yayımlamaz.

## Rebirth Geçiş Asistanı

Eski ticari yazılımınızdan topluca geçerken Stüdyo’nun içindeki **Geçiş Asistanı** sizi dosya seçiminden aktarım provasına kadar yönlendirir. Bu akış Stüdyo’ya dahildir ve ayrı lisans gerektirmez.

> Stoklarım, carilerim, faturalarım ve banka hareketlerim bu dosyalarda. Aralarındaki ilişkileri bul, aktarım sırasını çıkar ve eksikleri göster.

<img src="gorseller/veri-gecis.svg" width="720" alt="Örnek geçişte önce 12.480 stok ve 3.240 cari hazırlanıyor. 48.720 fatura bu kayıtlarla eşleştiriliyor. Sonra banka tahsilatları faturalarla karşılaştırılıyor.">

Asistan, fatura satırlarının hangi stoklara, belgelerin hangi carilere bağlı olduğunu inceler. Örneğin bu dosyalarda stoklarla cariler birbirinden bağımsız hazırlanabilir. Faturalar her ikisine, tahsilat eşlemeleri de faturalara ihtiyaç duyar. Asistan bu ilişkilerden bir aktarım sırası çıkarır.

**Açılış bakiyeleri.** Asistan aktarım sırasına bir kesme tarihi koyar. Bu tarihteki açılış stok miktarlarını ve değerlerini, açık cari kalemleri ve açılış fişini ayrı adım olarak hazırlar. Kesme tarihinden önceki hareketler geçmiş kayıt olarak okunur, açılış bakiyesini ikinci kez oluşturmaz. Geçmiş faturalar e-belge olarak yeniden gönderilmez, stoktan ikinci kez düşmez.

### Önce prova, sonra yetkili aktarım

<img src="gorseller/veri-prova.svg" width="720" alt="Kapalı ağdaki örnek provada 124 olası mükerrer, 38 eksik zorunlu bilgi ve 7 eşleme kararı raporlanıyor. Gerçek kayıtlara yazılan satır sayısı sıfır.">

Prova, hedef şirkette hiçbir ticari kaydı değiştirmeden sonucu gösterir. Örnekteki 124 mükerrerlik şüphesini, 38 eksik bilgiyi ve 7 eşleme kararını kaynak satırlarına kadar inceleyebilirsiniz. Düzeltmelerden sonra provayı tekrarlayın.

**Eşlemeyi onaylamak, aktarımı başlatmaz.** Gerçek aktarımı başlatan kullanıcının hedef şirkette ilgili işlemler için yetkisi ayrıca kontrol edilir. Yalnızca prova yetkisi bulunan kişi raporu inceleyebilir.

**Kapalı ağda** dosyalar, örnek satırlar ve eşleme geçmişi müşteri düğümünde kalır. Yerel model varsa öneriler düğümde üretilir. Model bulunmadığında kayıtlı şablonlar ve yerel kurallar kullanılır. Eşleme ve prova için dış buluta veri gönderilmez.

---

[Entegrasyon Merkezi](entegrasyon.md) · [Bağlantılarım](baglantilarim.md) · [Rebirth ERP](erp.md) · [Ürün haritası](../README.md)
