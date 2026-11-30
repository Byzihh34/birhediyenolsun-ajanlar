# İşletme ajanları

Bu klasör, işletmeniz için kurulan ajan ekibinin tanımlarını ve ortak bilgilerini tutar.

## Ekip

| Ajan | Görevi |
|------|--------|
| `mudur` | Hedefleri parçalara böler, diğer ajanlara işi dağıtır, haftalık özet çıkarır |
| `kreatif-instagram` | Paylaşım takvimi, metin ve konsept taslakları üretir |
| `reklam-analiz` | Reklam performansını okur, neyin işe yaradığını ve neyin durdurulması gerektiğini söyler |
| `siparis-urun` | Sipariş, stok ve ürün verisini izler, sorunları haber verir |
| `site-analiz` | Web sitesini inceler, eksik ve hatalı yerleri bulur, çözüm önerir (değişiklik yapmaz) |

Ajan tanımları `.claude/agents/` klasöründedir. Claude Code bu klasörü otomatik okur.

## Ortak dosyalar

- `marka-bilgisi.md`: Markanın sesi, hedef kitlesi, kurallar. Tüm ajanlar işe başlamadan bunu okur. **Önce bunu doldurun.**
- `gorev-kaydi.md`: Ajanların yaptığı işlerin ve onay bekleyen işlerin kaydı.

## Telefondan kullanım

1. claude.ai/code üzerinden bu repo ile bir oturum açın. Telefondan da aynı oturuma girebilirsiniz.
2. Hedefi yazın, örneğin: "Bu hafta için Instagram paylaşım planı hazırla."
3. `mudur` ajanı işi dağıtır. Sonuçlar oturumda ve `gorev-kaydi.md` dosyasında görünür.

## Onay kuralları

Rutin işleri ajanlar kendi yapar: taslak, rapor, analiz, takvim, kayıt.

Aşağıdakiler yine sizin onayınızla yapılır:
- Reklam yayınlamak, bütçe artırmak veya düşürmek
- Fiyat değiştirmek
- Sipariş durumunu veya stok bilgisini değiştirmek
- Müşteriye doğrudan mesaj göndermek
- Herkese açık bir paylaşım yayınlamak

Bu kuralları `marka-bilgisi.md` dosyasından değiştirebilirsiniz.

## Öğretme

Bir işi nasıl yapmasını istediğinizi söyleyin, örneğin "Bu tarz metin kısa ve samimi olsun". Bunu `marka-bilgisi.md` dosyasına ekleyerek kalıcı hale getirebilirim. Böylece ajanlar bir sonraki oturumda da bilir.
