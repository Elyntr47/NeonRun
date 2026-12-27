# NeonDrift v1.3.0

Gerçekçi şehir otoyolu drift yarış oyunu (Android, saf Java + `Canvas`, aynı Wi-Fi'da kod ile çok oyunculu yarış, Siyah/Beyaz tema ve SHA-256 doğrulamalı HTTPS OTA destekli).

**Yapan kişi: Enes Sayar**  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonDrift`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 10300`, `versionName 1.3.0`, `minSdk 23`, `targetSdk 34`)

## v1.3.0 Yenilikleri
- **Aynı Wi-Fi'da Kod ile Lobi & Yarış (`LanRaceManager`):** Ana menüden **Wİ-Fİ YARIŞ → LOBİ OLUŞTUR (KOD AL)** diyerek 4 haneli oda kodu al; arkadaşın aynı Wi-Fi ağında **KOD İLE KATIL** ekranına kodu yazsın (router broadcast engellerse `KOD@IP` şeklinde de bağlanabilir). İki cihaz aynı trafiği paylaşır, rakibin gerçek aracı yolda canlı görünür ve **1.500m** bitiş kemerinde yarış biter.
- **Daha Yakın Kamera Açısı, Bitişik Apartmanlar & Yaya Grupları:** Duvar duvara birleşik 3D apartman sıraları (sıfır boşluk), her iki kaldırımda 2–3'lü gruplar halinde yürüyen yayalar (yağmurda şemsiyeli).
- **Gerçek Spor Araba Modelleri:** `GT-R R35` (4 yuvarlak stop), `M4 GT` (çift güç çıkıntısı), `911 GT3` (tam boy ince LED bar), `Supra MK5` (ducktail), `Huracan` (Y-tipi stop + motor ızgarası), `SF90` (merkezi egzoz + 4'lü kare stop).
- **Siyah / Beyaz Menü Teması:** **Ayarlar → Menü teması** satırından tüm menü, HUD, Garaj, Lobi ve OTA pencerelerini **SİYAH** / **BEYAZ** arasında değiştirebilirsin.
- **Analog + Dijital Hız Göstergesi:** Sol altta ibreli `km/h` kadranı, renkli hız yayı ve otomatik vites (`G1–G6`).
- **Çift Basma & Basılı Tutma Kontrolleri:**
  - **Kaydırma:** Parmağını sağa/sola kaydırarak akıcı direksiyon.
  - **Basılı tutma (Sol / Sağ):** Ekranın sol/sağ yarısına basılı tutarak sürekli şerit değiştirme.
  - **Çift basma:** `%50+` Nitro varken ekrana çift basarak Turbo başlatma.
  - **NITRO basılı tutma:** Sağ alttaki **NITRO / BAS!** düğmesine basılı tuttuğun sürece sürekli boost.
  - **2 parmak basılı tutma:** Fren / odak modu (hızı `%32` yavaşlatıp dar boşluklardan geçme).

## GitHub Release / OTA Kurulumu
`Elyntr47/NeonDrift` deposunda **Releases → v1.3.0** içine şu **3 dosyayı** isimlerini değiştirmeden yükle:
- `NeonDrift-debug.apk`
- `update-manifest.sample.json`
- `NeonDrift-source.zip`
