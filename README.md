# NeonDrift v1.2.0

Gerçekçi şehir otoyolu drift yarış oyunu (Android, saf Java + `Canvas`, SHA-256 doğrulamalı HTTPS OTA ve otomatik güncelleme bildirimi destekli).

**Yapan kişi:** Enes Sayar  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonDrift`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 10200`, `versionName 1.2.0`, `minSdk 23`, `targetSdk 34`)

## v1.2.0 Yenilikleri
- **Sağda ve Solda 3D Apartmanlar (`RealisticScene`):** Yolun her iki yanında kaldırım dışında perspektifle yaklaşan 2 yüzlü 3D apartman blokları; balkon çıkıntıları, çatılar, dükkan tenteleri, gündüz cam yansıması ve gece sıcak/soğuk ışıklı odalar.
- **Kaldırımlarda Yürüyen Yayalar:** Hem sağ hem sol beton kaldırımda animasyonlu yürüyen yayalar (gölge, farklı kıyafetler ve **Yağmurlu Otoyol** haritasında renkli şemsiyeler!).
- **Gündüz, Sabah, Gün Batımı ve Gece:** Ana menüden tek dokunuşla veya **Ayarlar → Günün saati** satırından değiştirilebilir; gökyüzü, asfalt parlaklığı, sokak lambaları ve araba farları otomatik uyum sağlar.
- **Yeni Güncelleme Bildirimi (`UpdateNotificationHelper` + `UpdateManager.checkSilent`):** Uygulama açılışında arka planda sessizce `Elyntr47/NeonDrift` kontrol edilir. Yeni sürüm varsa Android bildirimi gönderilir ve ana menüde tıklanabilir **Yeni sürüm hazır — Güncelle** şeridi çıkar. Bildirime dokununca doğrudan OTA indirme penceresi açılır.

## GitHub Release / OTA Kurulumu
`Elyntr47/NeonDrift` deposunda **Releases → v1.2.0** içine şu **3 dosyayı** isimlerini değiştirmeden yükle:
- `NeonDrift-debug.apk`
- `update-manifest.sample.json`
- `NeonDrift-source.zip`

## Kontroller
- **Kaydırma:** Parmağını ekranda sağa/sola kaydırarak akıcı drift direksiyonu.
- **Dokunma:** Ekranın sol/sağ yarısına dokunarak şerit değiştirme.
- **Nitro:** %100 dolunca sağ alttaki **NITRO!** düğmesine veya ekrana çift dokun.
