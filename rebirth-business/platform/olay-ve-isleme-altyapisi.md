# Rebirth Olay ve İşleme Altyapısı

**5.000 faturayı dışa aktarırken satışa devam edin. Bankadan yanıt gelmediğinde aynı ödemeyi ikinci kez göndermeyin.**

20 Aralık 2026 · [Sistem çekirdeği](cekirdek.md) · [Rebirth Business](../README.md)

Bir fatura kesinleştiğinde Rebirth, faturayla birlikte bu işlemin gerçekleştiğini de kaydeder. Kayıt tamamlanmazsa “fatura kesinleşti” haberi çıkmaz. Böylece müşteriye henüz kesinleşmemiş bir faturayı gönderecek süreç de başlamaz.

Uygulamalar bu ortak Katman 1 altyapısını ayrı bir lisans almadan kullanır. **Olay** ne olduğunu bildirir. **Zamanlayıcı** işin ne zaman başlayacağını takip eder. **İş kuyruğu** yapılacak işlemi arka planda yürütür ve sonucunu izler.

## Bir giriş, iki kanal

Saat 23.14’te [Rebirth Login](../urunler/login.md) yeni bir cihazdan yapılan girişi şüpheli bulur. G-42 numaralı olayı kaydeder. Login’in telefonunuza hangi sağlayıcının ulaşacağını bilmesi gerekmez.

<img src="gorseller/olay-giris.svg" width="760" alt="Login’in G-42 olayı Bildirim Merkezi’ne ulaşır. Hesap sahibinin kutusunda kayıt açılır ve mobil uyarı İletişim Merkezi’ne gider.">

[**Bildirim Merkezi**](../urunler/bildirim.md#gece-gelen-güvenlik-uyarısı) hesap sahibini ve kanalları seçer. [**İletişim Merkezi**](../urunler/iletisim.md#teslimat-geçmişi) mobil sağlayıcıdan eski cihaz kaydının geçersiz olduğu yanıtını alınca tanımlı yedek e-postayı kullanır. Kutunuzdan da e-postadan da aynı oturum kaydına ulaşırsınız.

Her hizmet yalnızca yetkisi kapsamındaki ilgili olayları alır. Bir hizmet geride kaldığında diğerleri çalışmaya devam eder. Aynı kaydın değişiklikleri kendi sırasını korur. Bir olay yeniden ulaştığında hizmet, olayın kimliğinden hangi işlemi daha önce tamamladığını ayırt eder.

## 5.000 faturayı dışa aktarın

Mobilya A.Ş.’nin aralık faturalarını [ERP](../urunler/erp.md) üzerinden seçip dışa aktarımı başlatın. Teklif hazırlamaya dönebilir, daha sonra aynı işlemi açıp kaç faturanın tamamlandığını görebilirsiniz.

<img src="gorseller/olay-faturalar.svg" width="760" alt="ERP’de 5.000 faturanın 3.750’si dışa aktarıldı. 1.250 fatura sırada, ilerleme yüzde 75.">

Geçici bir kesintide Rebirth tamamlanan adımları ayırır ve güvenle tekrarlanabilen işlemleri yeniden dener. Sonuç ekranında hangi kayıtların işlendiğini ve varsa hangi kayıtların neden tamamlanamadığını görürsünüz.

**Başka şirkete geçseniz de dışa aktarım Mobilya A.Ş. adına sürer.** İlk çalıştırmada ve her denemede [şirket, yetki ve gerekli onaylar](sirket-yapisi-ve-calisma-baglami.md) yeniden kontrol edilir. Dayanak değişmişse eski onayla devam edilmez.

- **Kişi adına çalışan iş** o kişinin güncel yetkileriyle sınırlıdır. Yetki kalktığında iş kendiliğinden şirket adına devam etmez.
- **Şirket adına çalışan iş** açıkça yetkilendirilmiş hizmet kimliğini kullanır. Kuralı yazan kişi ayrılsa bile izinler ve bağlantılar geçerliyse iş sürebilir. Sorumlusuz kalan akış için sağlık uyarısı ve devir görevi oluşur.

Şirket verisine dokunan her iş ilgili müşteri ve şirket sınırında kalır. Kişisel hesaptaki giriş ve düğümün disk uyarısı gibi olaylar için şirket seçmek gerekmez.

## Banka yanıt vermediğinde

Bağlı düğümde banka bağlantısı üzerinden bir ödeme talimatı gönderdiniz. Yanıt gelmeden bağlantı kesildi. Banka ödemeyi gerçekleştirmiş olabilir. Rebirth sonucu **belirsiz** olarak işaretler ve talimatı yeniden göndermez.

<img src="gorseller/olay-banka.svg" width="760" alt="Banka durum sorgusu sunuyorsa yalnızca mevcut talimat okunur. Kesin sonuç kaydedilir. Sorgu yoksa veya sonuç belirsizse iş yetkili kişiye gider.">

Banka destekliyorsa Rebirth ilk talimatın referansıyla **yalnızca durumunu sorgular**. Kesin yanıtı işlem geçmişine kaydeder. Banka sorgu sunmuyorsa veya sorguya rağmen sonuç belirsiz kalıyorsa yetkili kişinin [İşlerim](deneyim.md#size-atanan-işler) listesine inceleme görevi düşer. Yetkili kişi talimatı, tutarı ve eldeki son bilgiyi birlikte inceler. İnceleme görevini açmak ödeme başlatmaz.

## Kapalı ağda 50.000 ürün

Arama dizinini yenilediğinizde Rebirth, ürün bilgilerini kendi düğümünüzde yeniden işler. Bu sırada yeni bir mal kabulü yapılmaz, muhasebe fişi oluşmaz. Dışarıya veri çıkmadan ürünleri güncel bilgilerle arayabilirsiniz.

<img src="gorseller/olay-dizin.svg" width="760" alt="Kapalı ağda 50.000 ürünün arama kaydı yenilendi. Yeni stok hareketi ve muhasebe fişi sayısı sıfır.">

**Geçmişi yeniden işlerken hangi adımların çalışabileceğini her uygulama işlem bazında tanımlar.** Örneğin aynı uygulamada satış raporu yeniden hesaplanabilirken faturanın gönderimi tekrarlanmaz.

| İhtiyaç | Rebirth nasıl davranır? |
|---|---|
| Geçmişi incelemek | Yetkiniz kapsamındaki kayıtları gösterir. İşlem başlatmaz. |
| Bir görünümü yeniden oluşturmak | Yalnızca izin verilen arama veya raporlama adımlarını çalıştırır. |
| Yarım kalan işi sürdürmek | Sonucu, yetkiyi ve onayı kontrol edip güvenli adımları yeniden dener. |
| Yeni bir ticari işlem yapmak | İlgili uygulamada ayrı bir işlem başlatılır. Güncel kurallar ve onaylar uygulanır. |

Geçmişi yeniden işlemek e-posta veya e-belge göndermez, stok hareketi veya muhasebe fişi üretmez. Dış bağlantılar her zaman düğümün ağ izinleriyle sınırlıdır.

## İşi nereden takip edersiniz?

<img src="gorseller/olay-izleme.svg" width="760" alt="Node Admin teknik işleri, Rebirth Otomasyon ticari akışları, Yönetim Merkezi yetkileri, İşlerim kişiye atanan kararları, ilgili uygulama ise ilerlemeyi gösterir.">

Örneğin her pazartesi 09.00’da tahsilat hatırlatması hazırlayan akışın saatini [Rebirth Otomasyon](../urunler/otomasyon.md) üzerinden değiştirirsiniz. Hizmet kimliğinin hangi şirket adına çalışacağını [Yönetim Merkezi](../urunler/yonetim.md) üzerinden yönetirsiniz. Teknik bir aksaklıkta düğüm yöneticisi **Node Admin** üzerinden hata kuyruğunu inceler. Alıcı listesi kararınızı bekliyorsa size **İşlerim** üzerinden ulaşır.

**İş kuralını ilgili uygulama belirler.** İskonto sınırı ERP’de, hizmet süresi Destek Masası’nda tanımlanır. [Otomasyon hizmeti](hizmetler.md) ortak kuralları yürütür, sistemin oluşturduğu görevleri ve onayları izler. [Rebirth Otomasyon](../urunler/otomasyon.md) ile işletmenize özel akışlar tasarlarsınız. Teknik kuyruk, bu kararların gerektirdiği işleri zamanında ve doğru yetkiyle yürütür.

[Çekirdek](cekirdek.md) · [Merkezi hizmetler](hizmetler.md) · [Ortak çalışma deneyimi](deneyim.md) · [Ürün haritası](../README.md)
