# Dönence-27 v1.2 — Kapalı Çevrim Akıllı Step Motor Sürücüsü

> **50 × 50 mm gövde. Sessiz kapalı çevrim.**  
> NEMA motor arkasına doğrudan oturan; `TMC2209` sessiz sürüş, `ESP32-S3` Wi-Fi/BLE kontrol, alt yüz mil merkezli `AS5600` 12-bit manyetik enkoder ve `20 V USB-C PD` güç girişini tek 2 katmanlı kartta birleştiren açık kaynaklı KiCad 10 tasarımı.

<p align="center">
  <a href="https://tekcanyilmaz42-gif.github.io/?product=donence_stepper">
    <img src="https://tekcanyilmaz42-gif.github.io/assets/products/donence_stepper/renders/hero_studio.png" width="760" alt="Dönence-27 3B Stüdyo Görünümü" />
  </a>
</p>

<p align="center">
  <a href="https://tekcanyilmaz42-gif.github.io/?product=donence_stepper">
    <img src="https://img.shields.io/badge/Kapra%20Robotics-3B%20Etkile%C5%9Fimli%20Vitrin%20%E2%86%92-0071E3?style=for-the-badge" alt="Web Vitrini" />
  </a>
</p>

---

## Teknik Özellikler

| Kategori | Detaylar |
|---|---|
| **Boyut & Kart Yapısı** | `50,0 × 50,0 mm` · 2 Katman · 70 bileşen (51 üst, 19 alt) · 52/52 bağlı ağ · 628 via · **0 DRC hatası** |
| **Motor Sürücü** | `TMC2209-LA-T` (QFN-28, 2 A RMS, StealthChop2, UART) + `2× 0,1 Ω` 1206 şönt + `JST-XH 4P` motor çıkışı |
| **Kapalı Çevrim & Isı** | Alt yüzde motor miline merkezlenmiş `AS5600-ASOM` 12-bit manyetik açı enkoderi + `10 kΩ B3950 NTC` sıcaklık sensörü |
| **Mikrodenetleyici** | `ESP32-S3-MINI-1-N8` (Wi-Fi + BLE, 8 MB Flash) |
| **Güç & Koruma** | `CH224K` USB-C PD alıcı (`5–20 V`) + `SMF24A` 24 V TVS + `TPS54202DDCR` senkron buck (`3,3 V / 2 A`) |
| **Arayüzler** | `Qwiic/STEMMA-QT` I2C (`JST-SH 4P`), `AUX` IO (`JST-SH 3P`), 5× `B3U-1000P` buton, 3× durum LED'i |
| **Doğrulama** | `loopviz`: `TPS54202` sıcak döngü `3,61 nH` (−%51) · `KiTherm` FEA: motor üstünde `65,3 °C` · `kicad-happy`: Termal `100/100`, EMC `98,5/100` · SPICE `9/9` |

---

## Klasör Yapısı

- `donence_27_stepper_driver.kicad_pro` / `.kicad_sch` / `.kicad_pcb` — KiCad 10 ana proje, şema ve PCB dosyaları
- [`3dmodels/`](3dmodels/) — Özel 3B STEP modelleri (`ESP32-S3-MINI-1`, `TMC2209-LA`, `USB-C`)
- [`kütüphane/`](k%C3%BCt%C3%BCphane/) — Proje sembol (`donence27.kicad_sym`) ve kılıf (`donence27.pretty/`) kütüphaneleri
- [`üretim/`](%C3%BCretim/) — JLCPCB/LCSC üretime hazır malzeme listesi (`BOM_LCSC.csv`) ve dizgi yerleşim dosyası (`CPL.csv`)

---

## Görseller

| Üstten Görünüm | Patlayan Görünüm | KiCad 10 İzometrik |
|---|---|---|
| ![Üstten](https://tekcanyilmaz42-gif.github.io/assets/products/donence_stepper/renders/view_top.png) | ![Patlayan](https://tekcanyilmaz42-gif.github.io/assets/products/donence_stepper/renders/hero_exploded.png) | ![İzometrik](https://tekcanyilmaz42-gif.github.io/assets/products/donence_stepper/renders/kicad_iso.png) |
