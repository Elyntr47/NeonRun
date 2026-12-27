# NeonRun v3.0.0

Yüksek çözünürlüklü piksel sanat (`240×426` Hi-Bit, aşırı neon yok) insan çatı ve duvar parkur oyunu (Android, saf Java + `Canvas`, aynı Wi-Fi'da kod ile **300m** yarış, Siyah/Beyaz tema ve SHA-256 doğrulamalı HTTPS OTA destekli).

**Yapan kişi: Enes Sayar**  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonRun`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 30000`, `versionName 3.0.0`, `minSdk 23`, `targetSdk 34`)

## v3.0.0 Özellikleri
- **Hi-Bit Piksel Sanat & Sade Şehir Paleti:** Göz yormayan doğal gündüz/sabah/akşam/gece tonları, dokulu 7–9 katlı tuğla apartman duvarları, çerçeveli pencereler ve 8 parodi reklam panosu (`KOLA-KOKA`, `NİKEZ`, `ADİDASZ`, `STARBOKS`, `MAK-DONALD`, `RED-BÖL`, `PÜMA-X`, `SAMSÜNG`).
- **İnsan Parkur & Duvar Hareketleri:**
  - Sağ ve sol duvarda kısa süreli yukarı koşma (**Wall-Run**) ve kontrollü kayma (**Wall-Slide**).
  - Duvardan ters tarafa sıçrama ve **360° takla** (**Wall-Kick Flip**), havada çift zıplama taklası.
  - Klima kutusu üzerinden atlama (**Vault**), çizgili tente zıplama rampası (**Super Bounce**), kırılan tuğla çıkıntılar.
  - `%40+` Akış (**Flow**) ile **Air-Dash** atılması (droneları parçalayıp yükseğe sıçrama).
- **16 Karakter & 4 Bölge:** `Kaan`, `Elif`, `Mert`, `Zeynep` (ücretsiz) + 12 açılabilir koşucu ve 4 şehir bölgesi.
- **Aynı Wi-Fi'da Yarış (Korundu):** 4 haneli oda kodu (`KOD` veya `KOD@IP`) ile **300m** kafa kafaya canlı parkur yarışı.
- **Özel Piksel Logo & Bildirimler:** 5 yoğunlukta yenilenmiş `NeonRun` uygulama ikonu + seçili piksel karakterli `640×360` parkur bildirimi.
- **OTA Geçişi:** Varsayılan kaynak `Elyntr47/NeonRun` olarak güncellendi; eski `Elyntr47/NeonDrift` adresi kayıtlı cihazlarda otomatik olarak yeni depoya yönlendirilir.

## GitHub Release / OTA Kurulumu
`Elyntr47/NeonRun` deposunda **Releases → v3.0.0** içine şu **3 dosyayı** isimlerini değiştirmeden yükle:
- `NeonRun-debug.apk`
- `update-manifest.sample.json`
- `NeonRun-source.zip`
