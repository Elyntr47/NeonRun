# NeonDrift v2.1.0

Gerçek 3D motorlu, virajlı şehir otoyolu drift yarış oyunu (Android, saf Java + `Canvas`, 54 gerçek 3D araç modeli, aynı Wi-Fi'da kod ile çok oyunculu yarış, Siyah/Beyaz tema ve SHA-256 doğrulamalı HTTPS OTA destekli).

**Yapan kişi: Enes Sayar**  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonDrift`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 20100`, `versionName 2.1.0`, `minSdk 23`, `targetSdk 34`)

## v2.1.0 Yenilikleri & Düzeltmeleri
- **Alçaltılmış Takip Kamerası (`horizonY = %40`):** Göz hizasına indirilen kamera sayesinde gökyüzü, uzak siluet ve 7–9 katlı bitişik apartman çatıları ferah biçimde görünür; oyuncu ve trafik araçları alçak **`9°`** açıyla yola oturur.
- **Baş Döndürmeyen Akıcı Asfalt & Ufuk Sisi:** Göz yoran keskin asfalt noktaları tamamen kaldırıldı; düşük kontrastlı yumuşak boyuna şerit dokusu, `%18` ufuk sisi ve yumuşatılmış virajlar (`±0.32`) eklendi.
- **Bozulmayan / Titreşmeyen 7–9 Katlı Apartmanlar:** Bitişik kesintisiz slot sınırları ve sabit 2 sütunlu dış cephe sayesinde hareket ederken pencere sütunu atlaması ve çakışma tamamen giderildi.
- **9 Kesitli Yumuşak 3D Quad Araç Motoru (`CarMesh3D` + `ObjLoader`):** Çapraz üçgen çizgileri kaldırıldı; metalik clearcoat boya geçişi, gökyüzü yansımalı camlar, 16 köşeli tekerlekler ve 5 kollu alaşım jantlarla **54 araç** hem yolda hem `14°` vitrin açılı **3D Garajda** akıcı görünür.
- **Reklam Panoları:** 8 parodi markalı tabela (`KOLA-KOKA`, `NİKEZ`, `ADİDASZ`, `STARBOKS`, `MAK-DONALD`, `RED-BÖL`, `PÜMA-X`, `SAMSÜNG`) apartmanların önünde net ve kesintisiz çizilir.

## GitHub Release / OTA Kurulumu
`Elyntr47/NeonDrift` deposunda **Releases → v2.1.0** içine şu **3 dosyayı** isimlerini değiştirmeden yükle:
- `NeonDrift-debug.apk`
- `update-manifest.sample.json`
- `NeonDrift-source.zip`
