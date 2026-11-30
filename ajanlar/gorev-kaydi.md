# Görev kaydı

Her ajan yaptığı işi buraya bir satır olarak yazar. Onay bekleyen işler "Onay bekliyor" durumunda kalır.

| Tarih | Ajan | İş | Durum | Not |
|-------|------|----|-------|-----|
| 2026-11-30 | site-analiz | Dikey model sayfası (product-preview.html?id=32264&template=dikey) URL'de "dikey" diyor, ama sayfada Yatay 5'li model ve 1.250 ₺ görünüyor | Onay bekliyor | Kanıt: sayfa metni. Kaynak kodda şablon eşleşmesini kontrol et |
| 2026-11-30 | site-analiz | Ana sayfada "Bugün 120 kişi sipariş verdi", "45 kişi şu anda bu ürünü inceliyor" ve geri sayan "29:59" sayacı | Onay bekliyor | Sayılar gerçek veriye dayanmıyorsa kaldırılmalı (tüketici mevzuatı riski) |
| 2026-11-30 | site-analiz | Kargo ücreti, ödeme yöntemleri ve iade koşulları ana sayfada net değil (legal.html okunamadı) | Onay bekliyor | legal.html ve ödeme sayfasını doğrula |
| 2026-11-30 | site-analiz | Kategori sayfasındaki ürün listesi metin olarak okunamadı (JavaScript ile yükleniyor olabilir) | Onay bekliyor | Tarayıcıda kontrol gerekli. Ürün sayısı sitemap'ten yaklaşık 183 |
| 2026-11-30 | site-analiz | Footer'daki "magento", "whmcs", "WORLD Pay" ifadelerinin ne olduğu belirsiz | Onay bekliyor | Platform ve ödeme sağlayıcısı bilgisi lazım |
| 2026-11-30 | site-analiz | Sipariş verisinin nerede tutulduğu bilinmiyor | Onay bekliyor | Codex projesinin repo adı ve sunucu erişimi gerekli |
