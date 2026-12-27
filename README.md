# NeonDrift v1.2.1

Gerçekçi şehir otoyolu drift yarış oyunu (Android, saf Java + `Canvas`, SHA-256 doğrulamalı HTTPS OTA ve otomatik güncelleme bildirimi destekli).

**Yapan kişi: Enes Sayar**  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonDrift`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 10201`, `versionName 1.2.1`, `minSdk 23`, `targetSdk 34`)

## v1.2.1 Yenilikleri
- **Düzeltilmiş Titreşim (`HapticsHelper`):** Android 12–14 için `VibratorManager`, `AudioAttributes (USAGE_GAME)` ve genlik desteği olmayan motorlar için `DEFAULT_AMPLITUDE` yedeği eklendi. Dokunma, ödül toplama, yakın geçiş, nitro ve kaza için ayrı, belirgin titreşim profilleri çalışır.
- **Gerçek Hayat Asfaltı (`RealisticScene`):** `256×256` çok ölçekli agrega taşlı asfalt dokusu, ziftlenmiş kılcal çatlaklar, yağ izleri, tekerlek aşınma izleri, çift sarı orta şerit, parlayan kedi gözü reflektörler ve kaldırım kenarı yağmur ızgaraları.
- **Gerçekçi Araç Modelleri:** 6 farklı spor otomobil (kokpit içi koltuklar, kapı/kaput çizgileri, plaka, difüzör, modele özel GT kanat / çift veya dörtlü egzoz / orta motor camı) ve trafikte **Sedan, SUV, Polis ve Sarı Taksi**.
- **Yenilenmiş Motorsport Ana Menü:** Metalik başlık ve yarış şeridi, öne çıkan **`Yapan kişi: Enes Sayar`** rozeti, 3 sütunlu özet kartı, 4 parçalı **Gündüz | Sabah | Akşam | Gece** seçicisi ve ikonlu **Garaj / Ayarlar** butonları.

## GitHub Release / OTA Kurulumu
`Elyntr47/NeonDrift` deposunda **Releases → v1.2.1** içine şu **3 dosyayı** isimlerini değiştirmeden yükle:
- `NeonDrift-debug.apk`
- `update-manifest.sample.json`
- `NeonDrift-source.zip`
