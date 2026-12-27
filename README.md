# NeonDrift v1.0.0

Retro synthwave piksel sanatlı sonsuz drift yarış oyunu (Android, saf Java + `Canvas`, SHA-256 doğrulamalı HTTPS OTA güncelleme destekli).

**Yapan kişi:** Enes Sayar  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonDrift`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 10000`, `versionName 1.0.0`, `minSdk 23`, `targetSdk 34`)

## Özellikler
- **El yapımı piksel-art synthwave grafikler (`PixelSprites`):** `180×PH` sanal piksel tuvalde keskin nearest-neighbor ölçekleme, 20:9'a kadar tam ekran ve isteğe bağlı CRT tarama çizgileri.
- **4 farklı harita / biyom:** `Gece Otoyolu`, `Yağmurlu Neo-Tokyo`, `Kızıl Çöl`, `Hiper Izgara`.
- **6 seçilebilir piksel araç (`DriftData`):** `RX-88 Pulse`, `Kuro-V8`, `Solar GT`, `Ghost-X`, `Viper-09`, `Omega-99`.
- **Oynanış:** Yakın geçiş kombosu (`x8`), `%100` dolunca **Nitro Overdrive** (araç patlatarak geçme), **Kalkan**, her satırda en az 1 ulaşılabilir güvenli şerit.
- **Prosedürel synthwave sesler (`SoundSynth`):** Harici ses dosyası olmadan sentezlenen ses efektleri.
- **OTA Güncelleyici (`UpdateManager` + `LocalApkProvider`):**
  - **Ayarlar → OTA güncelleme** satırından yeni sürüm kontrolü.
  - GitHub API `403` hız sınırı veya eski etiket durumunda önbelleksiz raw `update.json` yedeklerini dener.
  - HTML/geçersiz dosya reddi (`Content-Type` + ZIP başlık kontrolü), akış sırasında SHA-256 doğrulama, paket adı / `versionCode` / imza kontrolü ve `ACTION_INSTALL_PACKAGE` yedeği.
  - **Ayarlar → Manifest adresi** üzerinden özel HTTPS URL girilebilir.

## GitHub Release / OTA Kurulumu
Yeni repo adını `Elyntr47/NeonDrift` olarak açtıysan **Releases → Draft a new release** (`v1.0.0` etiketi) içine şu **3 dosyayı** yükle:
- `NeonDrift-debug.apk`
- `update-manifest.sample.json`
- `NeonDrift-source.zip`

Farklı bir repo adı kullanırsan **Ayarlar → Manifest adresi** kısmına `https://api.github.com/repos/<KULLANICI>/<REPO>/releases/latest` adresini yazabilirsin.

## Kontroller
- **Kaydırma:** Parmağını ekranda sağa/sola kaydırarak drift direksiyonu.
- **Dokunma:** Ekranın sol/sağ yarısına dokunarak şerit değiştirme.
- **Nitro:** %100 dolunca sağ alttaki **NITRO!** düğmesine veya ekrana çift dokun.
