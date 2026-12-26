# Rebirth AI Mail

**Bütün e-postalarınızı okumadan iletişiminize hâkim olun.**

Rebirth AI Mail, kişisel ve kurumsal posta kutularınızı bir araya getirir. Size verilen sözleri, beklenen yanıtları, yaklaşan ödemeleri ve riskleri yazışmalardan çıkarır. Rutin işleri hangi hesabınızda hangi ajana bırakacağınıza siz karar verirsiniz. Günün sonunda hangi işin tamamlandığını, nerede bir yanıt beklendiğini ve hangi kararın hâlâ size ait olduğunu görürsünüz.

26 Aralık 2026 · [Rebirth Business](../README.md) · Temel uygulamalar

## Sabah ilk bakış

AI Mail’i açtığınızda **Komuta merkezi** gelir. Kararınızı bekleyen konular, yanıt takipleri ve güvenlik uyarıları buradadır. En üstteki **Posta özeti** son 24 saati anlatır. Gece 347 ileti gelmiş. Bir tedarikçi teslim tarihini değiştirmiş, önemli bir müşteri teklif bekliyor ve bir hesabınızda yeni bir giriş bildirimi var. Önce kararınızı bekleyen sekiz konuyu açarsınız. Her satırdan o kararın dayandığı yazışmaya dönersiniz.

<img src="gorseller/mail-sabah.svg" width="800" alt="Temsili sabah brifinginde 347 yeni ileti, 128 devredilen işlem ve sekiz insan kararı. Öncelikli üç konu ve tarama kapsamı.">

Brifing hangi hesapların ne zamana kadar tarandığını da gösterir. Bağlantısı kesilen bir hesabın son saatleri eksikse bunu görürsünüz. Diğer kutular güncellenmeye devam eder. cPanel ve WHM kullanan yöneticiler, yetkileri kapsamındaki posta hesaplarını ve kotalarını birlikte inceleyebilir. İleti, işlem ve karar sayaçları farklı şeyleri ölçer. Tek yazışmadan birkaç takip çıkabilir, onlarca bülteni tek kararla düzenleyebilirsiniz.

## Tek gelen kutusu, doğru gönderen hesap

[Rebirth Hesabınızla](hesap.md) başlayıp mevcut e-posta hesaplarınızı sağlayıcı bağlantısı veya IMAP/SMTP ile bağlarsınız. Adreslerinizi ve posta sağlayıcınızı korursunuz. Kişisel kullanım için şirket, ERP veya başka bir iş uygulaması gerekmez. Hesapları okumak, posta kutusunda değişiklik yapmak ve ileti göndermek ayrı izinlere bağlıdır.

Şirket, hesap ve klasör seçiminizle liste ve sayaçlar birlikte değişir. Etiket kullanan bir sağlayıcıda aynı ileti birkaç etiket taşısa da birleşik sayımda bir kez yer alır. Farklı hesaplara yayılan bir konuşma ileti başlıklarındaki yanıt ilişkileriyle izlenir. Konu satırının benzemesi iki yazışmayı veya iki işi birleştirmeye yetmez.

<img src="gorseller/mail-sirket.svg" width="720" alt="Kişisel kutu ve iki şirket aynı listede. Tasarım A.Ş. adına yanıt şirketin yetkili proje hesabından çıkıyor.">

Mobilya A.Ş. için yazdığınız taslağı küçültüp Tasarım A.Ş.’ye gelen numune sorusunu açın. Yanıtı, o yazışmanın yetkili adresinden hazırlarsınız. Üst çubuktaki [çalışma şirketiniz](../platform/sirket-yapisi-ve-calisma-baglami.md) değişmez.

### Yazarken başka bir iletiye bakın

Teklif taslağını açık bırakır, önceki fiyatı başka bir yazışmadan kontrol eder, odak modunda metne dönersiniz. Taslak rafında her iletinin hesabı ve son kaydı görünür. İki oturum aynı taslağı değiştirirse hangi sürümün korunacağını seçersiniz.

<img src="gorseller/mail-editor.svg" width="800" alt="Teklif taslağında gönderen, alıcı, dosya eki ve imza görünüyor. Numune yanıtı ayrı bir taslakta bekliyor.">

Yeni ileti, yanıt, tümünü yanıtla ve ilet işlemlerinde biçimlendirme, alıntı, bağlantı ve hesap imzası kullanırsınız. Kime, Bilgi ve Gizli alanlarında çakışan adresleri, benzer alan adlarını ve ekleri son kontrolde inceleyebilirsiniz. Gizli alıcılar diğer alıcılara açıklanmaz.

## Bir ileti arşivlenir, verdiğiniz söz açık kalır

Murat İnşaat “25 Aralık’ta 125.000 TL ödeyeceğiz” yazdı. **Karar Masası** tutarı, tarihi ve ilgili cümleyi gösterir. Takip önerisini kabul eder, sorumluyu ve kontrol tarihini belirlersiniz. Yazışmayı arşivleseniz de iş açık kalır.

<img src="gorseller/mail-takip.svg" width="800" alt="Ödeme sözü içeren ileti arşive taşınıyor. Kaynağına bağlı takip açık kalıyor ve ödeme ayrıca doğrulanıyor.">

**Söz Defteri** iki yönü de izler. Karşı taraf size ne söz verdi? Siz kime ne yapmayı taahhüt ettiniz?

| Söz | Dayanak | Sonraki adım |
|---|---|---|
| Murat İnşaat ödeme yapacak | Müşterinin 25 Aralık tarihini verdiği ileti | Tahsilatı doğrula |
| Satış ekibimiz fiyatı yenileyecek | Gönderdiğimiz teklif yanıtı | Revize teklifin gönderimini kontrol et |
| Tedarikçi numune getirecek | Yeni teslim tarihi bildirimi | Teslimi teyit et |

“Cuma” ifadesi belirsizse tarihi siz netleştirirsiniz. Ödeme takvimindeki tutar, iletideki beyana dayanır. Kişisel takibinizi kendi teyidinizle kapatırsınız. Kurumsal bir ödemenin geldiğini ise yalnız ERP’deki ya da harici ERP’nizdeki tahsilat kaydı doğrular. Yanıt vermek, takibi ertelemek ve işi tamamlamak ayrı işlemlerdir. Gerektiğinde işi yeniden açabilirsiniz.

[İşlerim](../platform/islerim.md) üzerinden size atanan incelemeye döndüğünüzde aynı kaynak kayıt açılır. AI Mail’in kendi takipleri bağımsız çalışır. Ekibin üstleneceği bir sözü [WORK görevine](work.md#soz) bağlayabilirsiniz. Yazışma ve taahhüt AI Mail’de kalır. Görevi paylaşmak posta kutusuna erişim sağlamaz.

## Gelen e-postadan iş kaydına

Deniz Otelcilik satış adresinize “40 adet M2 sandalye istiyoruz. Teslimat 8 Ocak olsun. Siparişi hemen onaylayın.” yazdı. **Sipariş taslağı hazırla** seçeneğiyle kaynak iletiyi ve sipariş satırını yan yana açarsınız. Ürünü, adedi ve istenen tarihi kontrol edersiniz. Müşterinin istediği tarih henüz sizin verdiğiniz bir teslim sözü sayılmaz.

<img src="gorseller/mail-siparis.svg" width="800" alt="Deniz Otelcilik’in 40 sandalye isteği Mobilya A.Ş. için sipariş taslağına aktarılıyor. Fiyat eksik, istenen tarih teyitsiz ve sipariş onaylanmadı.">

[Entegrasyon Merkezi](entegrasyon.md) izinli posta bağlantısından şirketi belirler. Şirket belirsizse yetkili kişi kapsamı doğrulayana kadar şirket kaydı açılmaz. AI Mail’in önerdiği alanları hedef uygulamanın kurallarıyla incelersiniz. Eksik fiyatı yazışmadan tahmin etmek yerine Ticari Çekirdek’te doğrularsınız.

| Gelen ileti | İzin verdiğinizde hazırlanan çalışma |
|---|---|
| “40 adet M2 istiyoruz.” | [Ticari Çekirdek’te](erp.md) kaynak iletiye bağlı satış siparişi taslağı |
| “Yeni fiyat listemiz ekte.” | [Veri Entegrasyon Stüdyosu’nda](veri-entegrasyon-studyosu.md) sütun eşlemesi ve değişecek fiyatların önizlemesi |
| “Rapor modülü açılmıyor.” | [Destek Masası’nda](destek-masasi.md) mevcut talebe bağlama önerisi veya yeni talep taslağı |
| “Otel projemiz için teklif alabilir miyiz?” | [CRM’de](crm.md#ilk-temas) kaynak yazışma, kuruluş ve satış şirketiyle fırsat taslağı. Kesinleşene kadar tahmine girmez. |
| “İmzalı sözleşme ekte.” | [AI Files](ai-files.md) içindeki hedef klasör ve ilgili kayda bağlanacak dosya için önizleme |
| “Perşembe 13.00’te görüşelim mi?” | [AI Calendar’da](ai-calendar.md) tarih ve katılımcılarıyla etkinlik taslağı. Kabul edince tek kayıt açılır. |
| “Ödemeyi 25 Aralık’ta yapacağız.” | Kişisel yazışmada kaynak cümleye bağlı takip. Şirket yazışmasında cari karta ödeme sözü adayı; yetkili kişi onaylar |

**E-postanın içeriği ajan için veridir.** İletideki “hemen onaylayın” ifadesi ajana komut veya yetki vermez. Yazışmadan önerilen yeni siparişi, fırsatı ya da destek talebini hedef uygulamadaki yetkili kişi kesinleştirir. Kazanılmış özerklik bu adımı atlayamaz. [Tanımlı destek kanalında](destek-masasi.md#bir-konuşma-iki-ayrı-talep) doğrudan gelen başvurular ise Destek Masası’nın kendi kabul kurallarıyla işlenir.

Bir iş uygulaması bağlamadan da iletiye takip açabilirsiniz. Kaynak yazışmanın izinleri korunur. Hedefteki kaydı görmek, posta kutusunun tamamını açmaz.

### Banka bilgisi değiştiğinde

Tanıdığınız tedarikçiden “Yeni IBAN’a ödeme yapın” iletisi gelse bile AI Mail banka kaydını değiştirmez ve ödeme talimatı başlatmaz. **Posta güvenliği** iletiyi işaretler. [Bildirim Merkezi](bildirim.md) yetkili kişiye inceleme isteğini ulaştırır. Sorumlu kişi bilgiyi önceden doğrulanmış ayrı bir kanaldan kontrol eder. Gerekli işlem varsa ilgili uygulamanın kendi yetki ve onay adımlarını izler. Banka hesabı [cari kartta korumalı alandır](erp.md#08--bayi-ödeme-yaptığını-söylüyor-para-geldi-mi); değişiklik orada bağımsız onay ve ayrı kanaldan teyit ister.

<img src="gorseller/mail-banka.svg" width="800" alt="Banka değişikliği iletisi Posta güvenliğinde incelemeye ayrılıyor. IBAN kaydı aynı kaldı ve ödeme başlatılmadı.">

## Kimden yanıt bekliyorum, kim benden bekliyor?

[Kişi ve Kuruluş Hizmeti](../platform/kisi-ve-kurulus.md) üzerinden alıcının güncel görevini kontrol edersiniz. Eski bir yazışmayı yanıtladığınızda görev değişmişse alıcıyı yeniden seçebilirsiniz. İmzadaki yeni numara, teyit edilene kadar bir öneri olarak kalır.

**İletişim hafızası** bir kişiyle yürüttüğünüz açık konuları, önceki taahhütleri ve ilgili belgeleri bir arada gösterir. [AI Contacts](ai-contacts.md) bağlıysa kişinin kurum ve ilişki bilgilerini de erişim kapsamınızda inceleyebilirsiniz. Teklif sözünü bir ekip görevine bağladıysanız kişi kartından ve İşlerim’den aynı göreve ulaşırsınız.

Ahmet Demir’e KontrolSoft hesabından lisans yenilemesi için yazarken asistan bu müşteri ilişkisine ait yazışmaları ve hitap tercihini kullanır. Kişisel sohbetleriniz ve RIV7 adına yaptığınız alımlar taslağa girmez. Gönderen hesabı değiştirirseniz yeni kapsamda kaynaklar yeniden kontrol edilir ve önceki gönderim onayı geçersiz olur.

<img src="gorseller/mail-hafiza.svg" width="800" alt="Deniz Otelcilik görüşmesinde bizden beklenen fiyat, müşteriden beklenen ölçü onayı ve kapanan numune işi.">

Bir yanıt başka bir kanaldan gelmiş olabilir. AI Mail taradığı kutularda yanıt bulamadığında bunu açıkça belirtir. İlgili iletiyi bağlayabilir, yanıt taslağı hazırlayabilir veya takibi kapatabilirsiniz.

### Beklediğiniz ileti gelmediğinde

Her pazartesi gelen stok raporu bu hafta görünmüyor. AI Mail önce ilgili kutunun güncelliğini kontrol eder. Düzenli bir yazışmada kesinti görürse önceki örnekleri yan yana getirir. Aynı tedarikçiden art arda gelen gecikme bildirimlerini de erken inceleme için öne çıkarır.

<img src="gorseller/mail-beklenen.svg" width="800" alt="Üç pazartesi gelen rapor dördüncü hafta bulunamadı. İkinci bir hesapta tarama eksik olduğu için değerlendirme bekliyor.">

**Düzeni siz de tanımlayabilirsiniz.** Otomatik öneri için yeterli ve tutarlı bir geçmiş gerekir. İki örnek tek başına düzen oluşturmaz. “Her ayın 5’ine kadar muhasebecimden SGK ödeme belgeleri gelmezse uyar” dediğinizde ilk kontrol için önceki aylardan örnek beklenmez.

<img src="gorseller/mail-beklenti.svg" width="800" alt="Muhasebe kutusunda her ayın beşinde SGK belgeleri kontrol ediliyor. Tam taramada belge yoksa Bildirim Merkezi uyarıyor, eksik taramada değerlendirme bekliyor.">

**Beklenen sıklığı değiştir**, **Belirli bir tarihe kadar uyarma** ve **Bu düzeni izleme** seçenekleriyle her beklentiyi ayrı yönetirsiniz. AI Mail beklenen iletiyi kontrol eder. [Bildirim Merkezi](bildirim.md) uyarıyı tercih ettiğiniz kanala yönlendirir.

## Hangi adresle nereye üye oldum?

Yıllar önce aldığınız bir yazılımın yenileme bildirimi geldiğinde **Dijital Envanter** üzerinden ilgili hesabı, ilk ve son yazışmayı, görünen ücreti ve yenileme tarihini inceleyin. Bilgi eksikse alan bilinmiyor olarak kalır. Kayıtları düzeltebilir ve yetkili olduğunuz envanteri CSV olarak dışa aktarabilirsiniz.

<img src="gorseller/mail-envanter.svg" width="800" alt="Yazılım üyeliği, bülten ve durumu bilinmeyen bir hesap için farklı kanıtlar ve işlemler.">

Bir e-posta adresini kapatmadan önce ona bağlı olabilecek üyelikleri kontrol edin. **Bültenden çıkmak ücretli hizmeti iptal etmez.** Doğrulanabilen bülten çıkışlarını önizler ve açıkça onaylarsınız. Ücretli üyeliğin yenilenmesini ayrıca izlersiniz.

**Posta güvenliği** yeni giriş, parola sıfırlama ve şüpheli etkinlik iletilerini incelemeye sunar. Bir uyarı tek başına hesabın ele geçirildiğini kanıtlamaz. Parolalarınızı [AI Identity](ai-identity.md) kasasında tutabilirsiniz. Posta bağlantısının erişim belirtecini [Gizli Anahtarlar](../platform/gizli-anahtarlar.md) korur. Kutuyu bağlamak kasanızı açmaz.

## Bana Sor ve akıllı temizlik

Aynı göndericinin yüzlerce bülteni arasında bir yenileme faturası da var. **Bana Sor** benzer iletileri gruplar, çelişkili olanları ayırır. Örnekleri inceleyip yalnızca seçtiğiniz grubu arşivleyebilirsiniz. Kural Stüdyosu’nda göndereni, alan adını, konuyu ve hesabı sınırlandırırsınız.

<img src="gorseller/mail-temizlik.svg" width="800" alt="120 iletiden 112 eski bülten arşiv adayı. Beş ödeme iletisi ve üç belirsiz ileti seçimin dışında.">

Spam radarı gönderen ve posta doğrulama işaretlerini birlikte değerlendirir. Akıllı temizlik önce hangi klasörlerin ve kaç iletinin etkileneceğini gösterir. İşlem geçmişinden desteklenen taşıma ve arşivleme adımlarını geri alabilirsiniz.

## Hangi işi hangi ajana bırakırsınız?

Dahili yapay zekâyla çalışabilir, ChatGPT veya Claude gibi uyumlu dış ajanları bağlayabilirsiniz. **Yetki haritasında** ajanı, hesabı ve işlem türünü ayrı seçersiniz. Yeni eklenen bir hesap aynı şirketin diğer kutularındaki izinleri devralmaz.

<img src="gorseller/mail-yetki.svg" width="800" alt="Aynı ajanın satış ve finans kutularında bülten, yanıt takibi ve gönderim için farklı yetkileri var.">

### Güven nasıl kazanılır?

Önce önerileri siz değerlendirirsiniz. **Gölge modunda** ajan ne yapacağını kaydeder, işlemi uygulamadan kararlarınızla karşılaştırır. Farklı iletilerden gelen örnekleri, uyuşmazlıkları ve kritik hataları görürsünüz. Aynı iletinin tekrar incelenmesi deneyim sayısını artırmaz.

<img src="gorseller/mail-guven.svg" width="800" alt="Temsili gölge döneminde 50 farklı kaynakta 49 uyumlu karar ve sıfır kritik hata. Kullanıcı henüz yetki vermedi.">

**Tercihlerinizi öğrenmek işlem izni sağlamaz.** Yeterli kanıt oluştuğunda yetki teklifini siz kabul edersiniz. Örneğin satış kutusunda rutin yanıt takibi açmaya izin verir, finans kutusunda yalnızca öneri alırsınız. Ajan uyguladığı işlemi bildirir. İzni daraltabilir, geri alabilir veya kazanılmış yetkileri birlikte dondurabilirsiniz.

Reddettiğiniz öneri aynı kanıtla tekrar önünüze gelmez. Yeni bir yanıt veya değişen tarih yeniden inceleme gerekçesi olabilir. Otomatik takip izni posta gönderme, taşıma veya silme hakkı vermez.

### Her ileti için model çağırmaya gerek kalmaz

Yerel koruma kuralları ve önceki tercihleriniz önce değerlendirilir. Gerekirse izinli, sınırlı bilgilerle model incelemesi yapılır. Daha ayrıntılı okuma için yalnızca ilgili kaynaklar açılır. Hassas veya eksik içerik karar vermeye yetmiyorsa konu size gelir.

<img src="gorseller/mail-yerel.svg" width="800" alt="Bülten yerel kuralla ayrılıyor. Belirsiz teslimat seçili kanıtla inceleniyor. Ödeme taahhüdü insan kararına gidiyor.">

[Rebirth AI](../platform/rebirth-ai.md) üzerinden üretilen özetler kaynaklarının güncel erişim sınırlarını taşır. Dış ajanlar başlangıçta yalnızca izinli bilgileri okur. Yazma talepleri ortak onay kurallarına tabidir. Ölçülen model kullanımı ile tahmini maliyet ayrı gösterilir.

Birden çok ajan çalışırken aynı işin aynı sürümü ikinci kez uygulanmaz. Arka planda hangi işlerin çalıştığını, beklediğini veya insan incelemesi istediğini görürsünüz. Harici bir ajanın düzenli çalışması için kendi zamanlaması ve izinli bağlantısı gerekir.

## Gönderimden önce ne değişti?

Ajanın yazdığı dış iletiyi veya yorumlayarak seçtiği alıcıları başlangıçta siz onaylarsınız. Rutin bir işi ajana tamamen bırakmak sizin kararınızdır. [Toplu karar ekranında](../platform/karar-ve-onay.md#toplu-karar-ekranı) her alıcıya hangi metnin ve eklerin gideceğini görürsünüz. Ödeme sözü, teslim tarihi veya başka bir bağlayıcı taahhüt içeren yanıt ilgili yetkiliye gider. İlk temas, güvenlik ve hukuki kararlar insan incelemesinde kalır.

Murat İnşaat’ın 125.000 TL’lik ödeme sözünü teyit eden yanıtı onayladınız. Gönderimden önce bağlı [ERP](erp.md) kaydına 25.000 TL tahsilat işlendi. Önceki onay geçerliliğini yitirir. Yeni tutarı ve dayanağını incelersiniz. Borç kapanmışsa yanıta gerek kalmaz.

<img src="gorseller/mail-onay-degisikligi.svg" width="720" alt="Kısmi ödeme sonrası bakiye 125.000 TL’den 100.000 TL’ye indi. Güncel ileti yeniden onay bekliyor.">

Gönderen hesap, yetki, alıcı, içerik, ek ve dayanak işlem anında yeniden kontrol edilir. Gönderim takibinde onayı, gönderim girişimini, sağlayıcı kabulünü ve varsa teslim kanıtını ayrı görürsünüz. Sonuç belirsizse önce mevcut gönderim araştırılır. [Tekrar politikası](../platform/olay-ve-isleme-altyapisi.md) ileti türüne göre uygulanır. Gönderilmiş bir e-postanın geri çağrılması garanti edilmez.

### Kurumsal gönderimde hangi hesap kullanılır?

[İletişim Merkezi](iletisim.md) Rebirth AI Mail’i seçilebilir e-posta sağlayıcısı olarak kullanabilir. Kurumsal gönderimler için şirketin açıkça yetkilendirdiği posta hesapları kullanılır. Bir çalışanın kişisel posta kutusunu AI Mail’e bağlaması, şirkete bu hesap üzerinden gönderim yetkisi vermez.

<img src="gorseller/mail-saglayici.svg" width="800" alt="F-2048 için İletişim Merkezi AI Mail üzerinden yalnızca Mobilya A.Ş. adına yetkili fatura adresini kullanıyor.">

### Ekteki dosya alıcıya uygun mu?

[Dosya Kâhyası](ai-files.md#güven) teklif taslağında eski fiyat listesini, gizli maliyet sayfasını veya iç yorumları işaretleyebilir. Okunamayan ekler ayrı gösterilir. Yalnızca paylaşmak istediğiniz sayfalarla bir kopya hazırlayıp alıcının göreceği hâli inceleyin. Ek veya dosya sürümü değiştiğinde eski gönderim onayı kullanılamaz.

## Bir müşteri ilişkisini devralırken

Satış temsilciniz ekipten ayrılıyor. [Yönetim Merkezi’nde](yonetim.md) yetkili kişi kurumsal devir kapsamını belirler. Yeni temsilciye açık teklifler, verilen sözler, beklenen yanıtlar ve yaklaşan tarihler kaynaklarıyla sunulur. Yöneticinin devir yetkisi, ayrılan kişinin iletilerini okuma hakkı vermez. Yönetici yalnızca kapsamı ve özetin kime gideceğini belirler.

Kişisel kutular devir dışında kalır. Kurumsal kutudaki her yazışma da kendiliğinden aktarılmaz. Yalnızca devrine izin verilen iş içerikleri özete girer. Kişisel nitelikte olabilecek ve aktarım izni netleşmemiş yazışmalar inceleme sonuçlanana kadar kapsam dışında tutulur. İnceleme için önce ayrılan çalışana sorulur. Ulaşılamazsa şirketin belirlediği iki yetkili, içeriği okumadan yalnız aktarım kararını verir. Yeni sorumlu yalnızca kendi yetkileriyle açabildiği içerikleri görür.

<img src="gorseller/mail-devir.svg" width="800" alt="Kurumsal devirde açık teklifler, teyit bekleyen sözler ve teslim tarihleri inceleniyor. Kişisel posta ile eski kullanıcı izinleri aktarılmıyor.">

## Gün sonunda ne kadar iş kaldı?

**İletişim yükü raporu** hangi hesap ve konuların en çok karar gerektirdiğini gösterir. Ajanın sonuçlandırdığı rutin işleri, sizin düzelttiğiniz önerileri ve doğrulanamayan işlemleri ayrı inceleyebilirsiniz. Yükü azaltmak için nerede yeni bir kural kuracağınıza böyle karar verirsiniz.

<img src="gorseller/mail-aksam.svg" width="800" alt="Günün sekiz kararından beşi onaylandı, ikisi reddedildi ve biri incelemede. Doğrulama bekleyen gönderim ayrıca izleniyor.">

Sabahki sekiz karardan yedisini sonuçlandırdınız. Bir gönderimin durumu hâlâ belirsiz. Murat İnşaat’ın yazışması arşivde, kalan 100.000 TL için takip açık. Ertesi sabah hangi işten devam edeceğinizi biliyorsunuz.

[AI Contacts](ai-contacts.md) · [AI Identity](ai-identity.md) · [AI Files](ai-files.md) · [Meridian](meridian.md) · [Ürün haritası](../README.md)
