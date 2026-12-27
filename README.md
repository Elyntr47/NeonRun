# NeonDrift v2.0.1

Gerçek 3D motorlu, virajlı şehir otoyolu drift yarış oyunu (Android, saf Java + `Canvas`, 54 gerçek 3D araç modeli, aynı Wi-Fi'da kod ile çok oyunculu yarış, Siyah/Beyaz tema ve SHA-256 doğrulamalı HTTPS OTA destekli).

**Yapan kişi: Enes Sayar**  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonDrift`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 20001`, `versionName 2.0.1`, `minSdk 23`, `targetSdk 34`)

## v2.0.1 Görsel Düzeltmeleri
- **3D Araç Motoru Baştan Düzeltildi:** Ters pitch açısı düzeltildi (artık tüm **54 araç** alttan değil, üstten çapraz 3/4 açıyla tavan, camlar, kaput, 12 kollu jantlar, spoyler ve stoplarıyla net görünüyor). Dışa dönük back-face culling, parça bazlı derinlik bias'ı ve 3 bölümlü sculpted gövde eklendi.
- **7–9 Katlı Gerçek Perspektif Apartmanlar:** Kaldırımlardaki gürültülü asfalt dokusu kaldırıldı; her iki yanda tek kaçış noktalı perspektifle ufka bağlanan, opak camlı, balkonlu, zemin kat dükkan tenteli **7–9 katlı bitişik apartman blokları** kuruldu.
- **Kesintisiz Reklam Panoları:** 8 parodi markalı tabela (`KOLA-KOKA`, `NİKEZ`, `ADİDASZ`, `STARBOKS`, `MAK-DONALD`, `RED-BÖL`, `PÜMA-X`, `SAMSÜNG`) apartmanların önünde kesintisiz ve net çizilir.
- **Şerit Hizalama & 3D Garaj:** Oyuncu ve trafik araçları şeritlerine tam hizalandı, trafik derinlik sıralaması düzeltildi, Garajdaki podyum 4 tekerleğin tam altına ortalandı ve `MIKNATIS` yazı çakışması giderildi.
- **Nitro & Kalkan Hizası:** Nitro alevleri egzoz çıkışına, kalkan küresi tüm 3D gövde etrafına oturtuldu.

## GitHub Release / OTA Kurulumu
`Elyntr47/NeonDrift` deposunda **Releases → v2.0.1** içine şu **3 dosyayı** isimlerini değiştirmeden yükle:
- `NeonDrift-debug.apk`
- `update-manifest.sample.json`
- `NeonDrift-source.zip`
