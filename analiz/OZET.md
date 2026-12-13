# Dönence-27 v1.2: son doğrulama özeti

Sıra: loopviz → KiTherm → kicad-happy. Kart 2 katman, 50x50 mm. DRC'de 0 hata ve 0 bağlanmamış pad var. Yolların hepsi 45° ya da 90° açılı.

## 1. loopviz (akım döngüsü endüktansı)
| Döngü | v1.1 | v1.2 |
|---|---|---|
| TPS54202 sıcak döngü (Cin–VIN–SW–GND) | 7.39 nH, 7.9 mm², düşey 4.66 mm² | **3.61 nH** (-51 %), 5.9 mm², düşey 0.27 mm² |
| TMC2209 A köprüsü (C2–OA–Rsense) | 6.40 nH | 6.37 nH |
| TMC2209 B köprüsü (C3–OB–Rsense) | 6.16 nH | 6.25 nH |

Buck bölgesinde yapılanlar:
- U4 180° döndürüldü.
- C15, C13 ve C14 U4'ün yanına tek sıra halinde dizildi. Üstte VIN rayı (y=18.05), altta GND rayı (y=19.95) var.
- SW çıkışı kapasitör padlerinin arasından L1'e gidiyor.
- C15 üst yüze alındı.

Sonuçta sıcak döngü artık iki katman arasında dolaşmıyor ve tamamen üst katmanda kalıyor.

## 2. KiTherm (sonlu eleman ısıl analizi, SPARTA)
Varsayılan güçler:
- TMC2209: 1.3 W (1.26 A RMS)
- TPS54202: 0.15 W
- ESP32-S3: 0.4 W
- Rsense: 2 x 0.16 W
- L1: 0.04 W

| Durum | TMC2209 | Rsense | TPS54202 | ESP32 |
|---|---|---|---|---|
| Serbest hava, 25 °C, soğutucu yok | 95.6 °C | 81 °C | 52 °C | 45 °C |
| Motor üstünde: alt HS penceresi, 1 mm gap pad (3 W/mK), motor gövdesi 50 °C | 65.3 °C | 58 °C | 56 °C | 50 °C |

Yapılan iyileştirme: TMC, Rsense, buck ve giriş kapasitörlerinin GND padleri artık zone'a termal kabartma kolları olmadan, dolu bağlanıyor. 50x50 mm kartta doğal konveksiyon asıl sınırı belirliyor, bu yüzden kazanç küçük kaldı (yaklaşık 0.5 K).

Öneriler:
- Kart motorun üstüne monte edilecekse alttaki açık bakır penceresine gap pad kullanın.
- Kapalı kutuda 40 °C ve üstündeki ortamlarda ya TMC üstüne 9x9 mm soğutucu ekleyin ya da akımı UART ile 1.0 A RMS'e düşürün. TMC'nin aşırı ısınma ön uyarısı 120 °C'de devreye giriyor.

## 3. kicad-happy (şematik, PCB, EMC ve SPICE denetimi)
Düzeltilenler:
- VBUS üzerinde ESD/TVS koruması yoktu. **D3 SMF24A** (SOD-123FL, LCSC C123810) alt yüze, VBUS ana hattının hemen yanına eklendi.
- C13 ve C14 25 V değerliydi; 20 V PD gerilimi altında hem DC bias kaybı hem de derating sorunu vardı. **CL21A106KBYQNNE 10 µF 50 V 0805** (LCSC C2932476) ile değiştirildi.
- Fiducial yoktu. Her yüze 3 adet asimetrik fiducial eklendi (1 mm pad, 2 mm maske, BOM ve CPL dışında).
- CH224K EP altında 1 via vardı. 4 via eklenerek 5'e çıkarıldı.
- ERC'de güç bayrağı eksikti. VBUS, +3V3 ve GND için PWR_FLAG eklendi.
- 0.15 mm genişliğindeki yol daralmaları: 106 segmentin 96'sı 0.2 mm'ye genişletildi. Kalan 10 segment QFN pad aralıklarında olduğu için daraltılmak zorunda.

SPICE sonuçları: 11 alt devrenin 9'u geçti, 2'si bilgi amaçlı.
- FB bölücüsü: 0.595 V, yani Vout yaklaşık 3.30 V.
- VREF: 1.65 V, yani Irms yaklaşık 1.26 A.
- VBUS_SENSE: 1/11 oranı, 20 V'ta 1.82 V.
- VBUS ve 3V3 dekuplaj empedansı 1 MHz'de 10 mΩ'un altında.

EMC skoru 98.5/100. Tek uyarı buck'ın 500 kHz harmoniklerine ait genel bir not; sıcak döngü bu yüzden küçültüldü.

Yanlış alarm olarak kabul edilenler:
- "CC1/CC2 hatlarında 5.1k pull-down yok": CC hatlarını CH224K PD denetleyicisi sürüyor.
- "CH_VBUS kaynaksız": bu bir ray değil, CH224K'nin VBUS algılama girişi.
- "SW1-3 kenara 0.65 mm": butonlar bilerek kenara konuldu, kenardan basılıyor.
- "Test noktası yok": bilgi niteliğinde.
