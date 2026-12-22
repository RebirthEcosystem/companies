# Rebirth Denetim

**Bir işlemden geriye doğru gidin. Kimin ne önerdiğini, kimin onayladığını ve neyin değiştiğini görün.**

21 Aralık 2026 · [Ortak hizmetler](hizmetler.md) · [Rebirth Business](../README.md)

Deniz Otelcilik’in vadeli satış limiti 100.000 TL’den 150.000 TL’ye çıktı. Finans müdürü kaydı açtığında yalnızca son değeri görmekle kalmaz. İncelemeyi kimin istediğini, ajanın hangi gerekçeyi sunduğunu ve değişikliği hangi hizmetin uyguladığını izler.

<img src="gorseller/denetim-zincir.svg" width="760" alt="Satış sorumlusunun talebi, Finans Ajanı’nın önerisi, finans müdürünün onayı ve şirket adına ERP’ye uygulanan limit değişikliği.">

## İşlem Zinciri

Her adımda zaman, şirket, işlemi yapan kişi veya hizmet, kimin adına çalışıldığı, dayanak yetki ve sonuç ayrı gösterilir. Öneri vermek onay hakkı sağlamaz. [Otomasyon hizmeti](hizmetler.md) onayı izler, limiti ERP uygular. Tutar veya dayanak değişirse önceki onay yeni işleme taşınmaz.

[Akşam faturalarında](../urunler/erp.md#ajan) şirket adına çalışan ajanı, dayandığı kuralı ve sonucu görürsünüz. Önceden verilen yetkiyle tamamlanan işlemlerle kullanıcının teyit ettiği veya [bağımsız bir yetkilinin onayladığı](karar-ve-onay.md#teyit) işlemleri ayırt edebilirsiniz.

Zincir kayıtları kaynağında ilişkilendirir. Denetçi kendi kapsamındaki olayları görür. İlgili faturayı veya dosyayı açmak için ayrıca içerik yetkisi gerekir.

<img src="gorseller/denetim-iz.svg" width="760" alt="Aynı incelemede iş denetimi, sistem denetimi, düğüm ajanı ve işletim günlüklerinin farklı soruları yanıtladığı gösteriliyor.">

## Hangi sorunun yanıtı nerede?

| Soru | Kaynak | Uygulamadaki görünüm |
|---|---|---|
| Limiti kim değiştirdi? | İş denetimi | İşlem Zinciri |
| Geri yüklemeyi kim onayladı? | [Node Admin](node-admin.md) sistem denetimi | Node Admin · Sistem denetimi |
| Düğüm hangi bakım talebini uyguladı? | Düğüm ajanı günlüğü | Node Admin · Ajan günlüğü |
| Hizmet neden yanıt vermedi? | Teknik işletim günlüğü | Sistem Sağlığı |
| Onay hangi aşamada bekledi? | Uygulama veya süreç geçmişi | İşlem Zinciri · Çalıştırma geçmişi |
| Belgenin o günkü hali nasıldı? | [AI Files](../urunler/ai-files.md) ve uygulamanın sürüm geçmişi | AI Files · Zaman Çizgisi |

Uygulamalardaki geçmiş ekranları (Teslimat geçmişi, Çıktı geçmişi, Çalıştırma geçmişi, Gönderim takibi) İşlem Zinciri’ne bağlı görünümlerdir; üst ad İşlem Zinciri’dir.

## Kayıt bütünlüğü

Denetim geçmişine yeni kayıt eklenir. Bir düzeltme, önceki işlemi silmeden ona bağlanır. Bütünlük kontrolü geçmişteki değişikliklerin tespit edilmesini sağlar. İmha edilen bir dosyanın kanıtı da burada kalır: ne zaman, hangi kuralla ve kimin onayıyla. Kanıtı okumak için dosyanın veya [ortak dosya hizmetinin](dosya-hizmeti.md) erişilebilir olması gerekmez. Parolalar, erişim belirteçleri ve gereksiz kişisel içerik kayda girmez.

Bağlı profilde müşteri isterse doğrulama için içeriksiz bir denetim özetinin dışarıda tutulmasına ayrıca izin verir. Bu seçenek başlangıçta kapalıdır. Sağlık verisi paylaşımı veya lisans doğrulaması bu izni vermez.

[Yönetim Merkezi](../urunler/yonetim.md) · [Rebirth AI](rebirth-ai.md) · [Ürün haritası](../README.md)
