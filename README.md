# AEROGUARD AI

**Early-warning research for machine faults · Makine arızaları için erken uyarı araştırması**

[![Watch the video / Videoyu izle](medya/ucak.jpg)](medya/aeroguard-ai.mp4)

▶ [Watch the 31-second video / 31 saniyelik videoyu izle](medya/aeroguard-ai.mp4)

[English](#english) · [Türkçe](#türkçe)

## English

AEROGUARD AI reads sensor data from engines and rotating machines and raises an alarm when a machine drifts away from its normal behaviour. It is an independent research project, not a finished product.

| Test | Data | Result | False alarms |
|---|---|---|---|
| Aircraft engines | NASA C-MAPSS FD001, **simulated** | Typical alarm 76 cycles before failure | 8% of engines |
| Compressor | MetroPT-3, one **real** metro compressor | Before 2 of 4 faults, during 1, missed 1 | 12% of healthy days |
| Bearings | IMS, 12 **real** bearings in a lab | 3 of 4 failing bearings, 46 to 107 hours before the end of the run | 3 of 8 bearings that did not fail |
| Pump | SKAB, one **real** lab pump | 24% of faults caught cleanly | 11% of experiments |

**What this does not show:** simple methods did about as well in the real-machine tests, so no advantage has been established. It has not been tested on a real aircraft engine, is not certified, and must not be used for flight or maintenance decisions.

![Engine cutaway, illustration](medya/motor.jpg)

The 3D scenes are illustrations. This repository holds the presentation only; the source code is private.

**Looking for:** teams with historical sensor data from motors, pumps, bearings or compressors for a small offline trial. The software runs on your computer and your data stays with you. Please open an issue to get in touch, without sharing confidential data.

## Türkçe

AEROGUARD AI, motorların ve dönen makinelerin sensör verisini izler ve makine normal davranışından uzaklaşınca alarm verir. Bağımsız bir araştırma projesidir, bitmiş bir ürün değildir.

| Deney | Veri | Sonuç | Yanlış alarm |
|---|---|---|---|
| Uçak motoru | NASA C-MAPSS FD001, **simülasyon** | Tipik olarak arızadan 76 çevrim önce alarm | Motorların %8'i |
| Kompresör | MetroPT-3, tek **gerçek** metro kompresörü | 4 arızanın 2'sinden önce, 1'i sırasında; 1'ini kaçırdı | Sağlıklı günlerin %12'si |
| Rulman | IMS, laboratuvarda 12 **gerçek** rulman | Bozulan 4 rulmanın 3'ünde, çalıştırma bitmeden 46-107 saat önce | Bozulmayan 8 rulmanın 3'ü |
| Pompa | SKAB, tek **gerçek** laboratuvar pompası | Arızaların %24'ü temiz yakalandı | Deneylerin %11'i |

**Bunun göstermediği:** gerçek makine deneylerinde basit yöntemler de benzer sonuç verdi, yani üstünlük kanıtlanmadı. Gerçek uçak motorunda denenmedi, sertifikalı değildir, uçuş veya bakım kararı için kullanılamaz.

3B sahneler canlandırmadır. Bu depoda yalnızca tanıtım vardır; kaynak kod özeldir.

**Aranan:** motor, pompa, rulman veya kompresörden geçmiş sensör verisi olan ekiplerle küçük, çevrimdışı bir deneme. Yazılım sizin bilgisayarınızda çalışır, veriniz sizde kalır. İletişim için "issue" açabilirsiniz; gizli veri paylaşmayın.

## Data sources · Veri kaynakları

- NASA C-MAPSS: Saxena & Goebel, NASA Prognostics Data Repository
- MetroPT-3: Davari et al., UCI, DOI [10.24432/C5VW3R](https://doi.org/10.24432/C5VW3R), CC BY 4.0
- IMS Bearing Data: J. Lee et al., University of Cincinnati, NASA Prognostics Data Repository
- SKAB: Skoltech, DOI [10.34740/KAGGLE/DSV/1693952](https://doi.org/10.34740/KAGGLE/DSV/1693952), GPL-3.0

No affiliation with or endorsement by NASA or any dataset owner. · NASA veya veri sahipleriyle bağlantısı ya da onayı yoktur.

© 2026 bariskaygisizz. All rights reserved. · Tüm hakları saklıdır.
