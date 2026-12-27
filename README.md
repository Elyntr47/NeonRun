# NeonDrift v1.1.0

Gerçekçi yüksek çözünürlüklü gece otoyolu drift yarış oyunu (Android, saf Java + `Canvas`, SHA-256 doğrulamalı HTTPS OTA güncelleme destekli).

**Yapan kişi:** Enes Sayar  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonDrift`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 10100`, `versionName 1.1.0`, `minSdk 23`, `targetSdk 34`)

## v1.1.0 Yenilikleri
- **Gerçekçi Native Çözünürlüklü Grafik Motoru (`RealisticScene`):** Piksel motoru tamamen kaldırıldı; doğrudan cihazın tam çözünürlüğünde anti-aliased çizim yapılır.
- **Gerçekçi Asfalt & Yol:** Prosedürel `128×128` agrega dokulu asfalt (`BitmapShader`), lastik aşınma izleri, ıslak yol yansımaları, çelik bariyerler ve perspektif şerit çizgileri.
- **Çok Katmanlı Apartmanlar & Şehir Silueti:** Balkonlu kat çizgileri, çatı korkulukları, asansör kuleleri, yanıp sönen kırmızı ikaz lambalı antenler, sıcak/amber/mavi yanan oda pencereleri ve ufuk sisi.
- **Hacimsel Işıklandırma:** Asfalta düşen sokak lambası ışık havuzları, uzun far huzmeleri, LED stop parıltısı ve polis aracında dönüşümlü kırmızı/mavi çakar yansıması (Ayarlar'dan **Dinamik ışıklandırma** aç/kapa yapılabilir).
- **Metalik Gövdeli Araçlar:** Eğimli drift fiziği, kavisli cam yansımaları, karbon spoiler, çift krom egzoz, Nitro plazma alevleri, saydam kalkan küresi ve lastik dumanı.
- **4 Gerçekçi Ortam:** `Gece Şehri`, `Yağmurlu Otoyol`, `Gün Batımı Sahili`, `Şafak Otoyolu`.

## GitHub Release / OTA Kurulumu
`Elyntr47/NeonDrift` deposunda **Releases → v1.1.0** içine şu **3 dosyayı** isimlerini değiştirmeden yükle:
- `NeonDrift-debug.apk`
- `update-manifest.sample.json`
- `NeonDrift-source.zip`

## Kontroller
- **Kaydırma:** Parmağını ekranda sağa/sola kaydırarak akıcı drift direksiyonu.
- **Dokunma:** Ekranın sol/sağ yarısına dokunarak şerit değiştirme.
- **Nitro:** %100 dolunca sağ alttaki **NITRO!** düğmesine veya ekrana çift dokun.
