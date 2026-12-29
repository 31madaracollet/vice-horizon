# Vice Horizon 🌴

GTA VI / Leonida & Vice City atmosferinden esinlenen, **Three.js**, **özel GLSL shader'lar** ve **Web Audio API** ile geliştirilmiş açık kaynak 3B açık dünya tarayıcı oyunu.

**Canlı Demo:** [vice-horizon-flax.vercel.app](https://vice-horizon-flax.vercel.app)

## Özellikler
- **5 Bölge:** Ocean Beach, Downtown Vice, Port Vice City, Peacock Estates ve Grassrivers
- **Özel GLSL Shader'lar:** Canlı gün batımı / gece / güneşli Miami gökyüzü ve dalgalı, güneş yansımalı okyanus shader'ı
- **Gelişmiş Çevre & Modeller:** Art Deco oteller, cam gökdelenler, neon çatı tabelaları, sahil iskelesi, dalgada sallanan sürat teknesi, rüzgârla salınan palmiyeler, konteyner limanı ve vinç
- **Araç & Yaya Fiziği:** Drift (`Space`), nitro (`Shift`), far ışık huzmeleri, korna (`H`), süspansiyon eğimi, çarpışma kıvılcımları, hasar dumanı ve araçtan inme/binme (`F`)
- **4 Aşamalı Hikâye Modu & Polis Kovalamacası:** Altın görev işaretçisi, canlı dairesel minimap, yapay zeka trafik, sirenli VCPD devriyeleri (1–5★) ve **Pay 'n' Spray** garajı
- **Prosedürel Ses:** Web Audio API motor sesi, siren, korna, çarpışma, görev fanfarı ve **Synthwave radyo** (`R`)
- **Mobil Uyumlu:** Dokunmatik ekran kontrolleri dahil

## Kontroller
| Tuş | İşlev |
| --- | --- |
| `W A S D` / Oklar | Sür / Yürü |
| `Shift` | Nitro / Koş |
| `Space` | Drift / Zıpla |
| `F` / `E` | Araçtan İn / Bin |
| `H` | Korna |
| `T` | Zamanı Değiştir (Gün Batımı / Gece / Miami) |
| `R` | Synthwave Radyo |
| `M` | Sesi Aç / Kapat |

## Lisans
MIT License — katkılara ve fork'lara tamamen açıktır.

## 9 Terim Yükseltmesi
- **Collision:** Katı zemin, iskele yüksekliği (`getGroundY`) ve bina çarpışma çözümü
- **Gravity Scale:** Gerçek yerçekimi ölçeğiyle (`2.6x`) tok zıplama/düşüş hissi
- **Coyote Time:** İskele kenarından düştükten sonra `0.14s` affedici zıplama penceresi
- **Squash and Stretch:** Zıplama anında uzama ve inişte esnek sıkışma animasyonu
- **Tileset:** Prosedürel asfalt, kum ve ahşap iskele doku haritaları
- **Parallax:** Uzak ufukta çok katmanlı silüet adalar ve gökdelen derinliği
- **Global Illumination:** Sıcak gün batımı, cyan sahil ve magenta şehir sıçrama ışıkları
- **Screen Shake:** Çarpışma, ağır iniş ve nitro anlarında kamera sarsıntısı
- **Inverse Kinematics (IK):** Oyuncu karakteri için iki eklemli analitik bacak/diz IK ve kıyıda yürüyen dev neon robot
