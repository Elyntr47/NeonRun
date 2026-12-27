# NeonDrift v2.0.0

Gerçek 3D motorlu, virajlı şehir otoyolu drift yarış oyunu (Android, saf Java + `Canvas`, 54 gerçek 3D araç modeli, aynı Wi-Fi'da kod ile çok oyunculu yarış, Siyah/Beyaz tema ve SHA-256 doğrulamalı HTTPS OTA destekli).

**Yapan kişi: Enes Sayar**  
**GitHub Deposu (varsayılan OTA kaynağı):** `https://github.com/Elyntr47/NeonDrift`  
**Paket adı (debug):** `com.enes.neondrift.debug` (`versionCode 20000`, `versionName 2.0.0`, `minSdk 23`, `targetSdk 34`)

## v2.0.0 Yenilikleri
- **Gerçek 3D Motor (`CarMesh3D` + `ObjLoader`) — 54 Farklı Gerçek Araç:** Şasi, eğimli kaput, cam kabin, 4 ayrı 3D tekerlek/jant, spoyler tipleri, modele özel LED stoplar, egzoz ve aynalarla gerçek zamanlı ışıklandırılmış 3D poligon motoru. İlk 4 araç ücretsiz (`GT-R R35`, `BMW M4 GT`, `911 GT3 RS`, `Supra MK5`), toplam **54 model** (`Huracan`, `SF90`, `Bugatti Chiron`, `McLaren 720S`, `Challenger SRT`, `Corvette C8`, `RX-7 FD`, `AE86 Trueno`, `G63 AMG`, `Urus`, `Ferrari F40`, `Jesko`, `Cybertruck`, `Tofaş Şahin Turbo`, `Togg T10X Sport` ve daha fazlası).
- **İsteğe Bağlı CC0 `.obj` Model Desteği:** İnternetten indirdiğin ücretsiz (CC0) Wavefront `.obj` araç modellerini `NeonDrift/app/src/main/assets/models/car_<id>.obj` (ör. `car_0.obj`) yoluna bırakarak ilgili aracın yerleşik 3D modelini doğrudan değiştirebilirsin.
- **Canlı 360° Döner 3D Garaj:** Görünmeyen araç sorunu tamamen çözüldü; seçilen her araç üst bölümde **parmakla 360° döndürülebilen** 3D sahne üzerinde anında gösterilir. Alt kısımda **ARAÇLAR (54) | HARİTALAR (4)** sekmeleri ve 3 sütunlu kaydırılabilir liste yer alır.
- **Çapraz 3/4 Takip Kamerası & Virajlı Yol:** Araç arkadan hafif çapraz açıyla (`~16°`) takip edilir; otoyol ve 7–9 katlı bitişik apartman sıraları virajlarda (`curveOffsetAt`) akıcı biçimde kıvrılır.
- **3D Zıplama Rampaları & Parodi Reklam Panoları:** Şeritlerde beliren ışıklı metal rampalardan havalanıp trafiğin üzerinden uçabilir (`+250 × çarpan` + `+22` Nitro), kaldırım kenarlarında 8 parodi markanın çizimli tabelalarını görebilirsin (`KOLA-KOKA`, `NİKEZ`, `ADİDASZ`, `STARBOKS`, `MAK-DONALD`, `RED-BÖL`, `PÜMA-X`, `SAMSÜNG`).
- **3D Araç Görselli Yarış Bildirimleri:** `BigPictureStyle` ile seçili 3D aracının özel kartpostal görseliyle hatırlatma bildirimi (`RaceReminderReceiver`, uygulama arka plandayken 3 saatte bir). **Ayarlar → Test bildirimi (GÖNDER)** ile anında test edebilirsin.
- **Önceki Tüm Özellikler Korundu:** Aynı Wi-Fi'da 4 haneli oda kodlu lobi (`LanRaceManager`), Siyah/Beyaz menü teması, Gündüz/Sabah/Akşam/Gece, ibreli hız göstergesi (`G1–G6`), çift basma Nitro (`%50+`), basılı tutarak sürüş/Nitro, 2 parmak Fren, düzeltilmiş titreşim (`HapticsHelper`) ve SHA-256 OTA güncelleyici.

## GitHub Release / OTA Kurulumu
`Elyntr47/NeonDrift` deposunda **Releases → v2.0.0** içine şu **3 dosyayı** isimlerini değiştirmeden yükle:
- `NeonDrift-debug.apk`
- `update-manifest.sample.json`
- `NeonDrift-source.zip`
