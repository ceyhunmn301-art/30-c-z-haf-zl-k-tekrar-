# 30 Cüz Hafızlık Tekrarı

Android uygulaması: 30 cüz ve her cüzde 20 sayfa için hafızlık tekrar takibi.

## Özellikler
- 600 sayfalık takip: boş → zayıf → sağlam → boş
- Cüz bazında dinlendi/dinlenmedi durumu
- Dinlenen ve dinlenmeyen cüz filtreleri
- Sayfa ve dinleme istatistikleri
- Cihaz içinde otomatik kayıt
- JSON yedek dışa/içe aktarma

## APK derleme
GitHub Actions içindeki **Build Android APK** iş akışı, `main` dalına her gönderimde veya manuel çalıştırıldığında debug APK üretir. Başarılı derleme sonunda `30-cuz-takip-apk` adlı artifact oluşur.

## Veri notu
Bu sürüm verileri cihazda saklar. İki cihaz arasında otomatik bulut eşitlemesi henüz dahil değildir.
