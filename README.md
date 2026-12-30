<div align="center">

  <img src="src/welle-gui/icons/256x256/welle-io.png" alt="welle.io" width="140">

  # welle.io · Türkçe (tr_TR) Çatalı

  **DAB / DAB+ dijital radyo dinlemek için açık kaynak SDR alıcısı — tam Türkçe arayüz desteğiyle.**  
  **Open-source SDR receiver for DAB / DAB+ digital radio — with complete Turkish interface support.**

  <img src="https://img.shields.io/github/stars/ptmy53/welle.io?style=flat&label=stars&labelColor=555555&color=dfb317&logo=github&logoColor=white" alt="stars">
  <img src="https://img.shields.io/github/downloads/ptmy53/welle.io/total?style=flat&label=downloads&labelColor=555555&color=4c1" alt="downloads">
  <img src="https://img.shields.io/github/v/release/ptmy53/welle.io?style=flat&label=latest&labelColor=555555&color=007ec6" alt="latest release">
  <img src="https://img.shields.io/github/forks/ptmy53/welle.io?style=flat&label=forks&labelColor=555555&color=007ec6&logo=github&logoColor=white" alt="forks">
  <img src="https://img.shields.io/badge/licence-GPL--2.0-007ec6?style=flat&labelColor=555555" alt="licence GPL-2.0">
  <img src="https://img.shields.io/badge/platform-Windows%20%C2%B7%20Linux-2eb851?style=flat&labelColor=555555" alt="platform Windows · Linux">

  <img src="https://img.shields.io/badge/made%20by-ptmy53-ff69b4?style=flat&labelColor=555555" alt="made by ptmy53">
  <a href="https://github.com/ptmy53"><img src="https://img.shields.io/github/followers/ptmy53?label=Follow%20@ptmy53&style=social" alt="Follow @ptmy53 on GitHub"></a>

  <br>

  <a href="https://github.com/ptmy53/welle.io/releases/latest"><b>⬇️ Windows Türkçe test derlemesini indir / Download the Windows Turkish test build</b></a>

</div>

---

## 🇹🇷 Türkçe

### welle.io nedir?

**welle.io**, yazılım tanımlı radyo (SDR) cihazlarıyla **DAB ve DAB+** dijital radyo yayınlarını dinlemek için geliştirilmiş açık kaynak bir masaüstü uygulamasıdır. İstasyon listesi, sinyal gücü göstergesi, program bilgileri, slayt gösterisi (slideshow) ve DAB veri servislerini görüntüleyen modern bir Qt arayüzü sunar. welle.io ayrıca komut satırından kullanılabilen `welle-cli` aracıyla birlikte gelir.

Bu depo, [AlbrechtL/welle.io](https://github.com/AlbrechtL/welle.io) projesinin **ptmy53 tarafından bakımı yapılan Türkçe çatalıdır (fork)**. Amaç, uygulamanın arayüzünü eksiksiz Türkçe kullanılabilir hale getirmektir.

### Türkçe dil desteği

- Arayüzdeki **429 kaynak metnin tamamı** Türkçeye çevrildi: ana ekran, tüm ayar sayfaları, uzman ayarlar, DAB program türleri, dil adları listesi ve tüm cihaz hata mesajları.
- Yeni çeviri dosyası: `src/welle-gui/i18n/tr_TR.ts` (Qt Linguist kaynağı). `tr_TR.qm` derleme sırasında `lrelease` ile üretilir.
- Dil seçimi: **Ayarlar → Genel → Dil → Türkçe**. *Auto* seçiliyken Türkçe işletim sistemlerinde uygulama otomatik olarak Türkçe açılır.
- Ayarlar Windows'ta `%APPDATA%\io.welle.welle-gui` yolunda saklanır.
- Değişiklikler upstream'e [PR #992](https://github.com/AlbrechtL/welle.io/pull/992) ile önerilmiştir (önceki PR #962 kapatılmıştır).

### Özellikler

- DAB ve DAB+ dijital radyo alma ve oynatma
- İstasyon listesi, ensemble (paket) bilgisi, sinyal kalitesi göstergesi
- Program bilgisi (DLS), slayt gösterisi (MOT slideshow) ve EPG verileri
- Çoklu dil arayüzü (Türkçe dahil); Qt 6 tabanlı modern QML arayüz
- `welle-cli`: komut satırı alıcısı, HTTP akışı ve DAB veri servisleri
- RTL-SDR, Airspy, SoapySDR ve I/Q RAW dosya girdisi desteği

### Windows test derlemesi

Releases sayfasındaki `welle-io-2.7-tr_TR-win64.zip` dosyası, **welle.io 2.7 + tam Türkçe arayüz** ile Qt 6.5 (MinGW, x86_64) kullanılarak derlenmiş taşınabilir bir test derlemesidir:

1. ZIP içeriğini bir klasöre çıkarın.
2. `welle.io.exe` dosyasına çift tıklayın.
3. ☰ menü → **Settings → Global settings → Language → Türkçe** seçin (Auto ise Türkçe Windows'ta otomatik Türkçe açılır).
4. DAB alıcı cihaz (RTL-SDR vb.) bağlayın; cihaz olmadan arayüzü denemek için "Null device" modunu kullanabilirsiniz.

> Bu derleme resmî bir dağıtım değildir; kurulum gerektirmez ve taşınabilir olarak çalışır.

### Desteklenen donanım

- **RTL2832U** (`rtl-sdr`, `rtl_tcp`)
- **Airspy R2 / Airspy Mini** (Airspy HF+ bant genişliği nedeniyle desteklenmez)
- **SoapySDR** üzerinden desteklenen cihazlar (LimeSDR, USRP, gr-osmosdr / uhd cihazları vb.)
- **I/Q RAW dosyası** girdisi

Cihazın DAB/DAB+ frekanslarına ayarlanabilir olması gerekir.

### Kaynaktan derleme

Gereksinimler ve ayrıntılı derleme adımları için upstream [README](https://github.com/AlbrechtL/welle.io#building) dosyasına bakın. Kısaca:

- CMake, C++17 derleyici, Qt 6.8+ (Quick, QML, Multimedia, Websockets), FFTW3, FAAD, RTL-SDR / Airspy / SoapySDR kütüphaneleri
- Çeviri dosyası `lrelease` ile `tr_TR.qm` olarak derlenir

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### Sürüm notları

Sürüm değişiklikleri **[Releases](https://github.com/ptmy53/welle.io/releases)** sayfasında yayınlanır.

### Lisans ve teşekkür

- Orijinal proje: [AlbrechtL/welle.io](https://github.com/AlbrechtL/welle.io) — GPL-2.0 ([COPYING](./COPYING))
- Bu çatal: [ptmy53](https://github.com/ptmy53)
- Katkıda bulunanlar ve teşekkür listesi: [AUTHORS](./AUTHORS), [THANKS](./THANKS)

---

## 🇬🇧 English

### What is welle.io?

**welle.io** is an open-source desktop application for listening to **DAB and DAB+** digital radio broadcasts with software-defined radio (SDR) devices. It offers a modern Qt interface with a station list, signal strength meter, programme information, slideshow and DAB data services. welle.io also ships with `welle-cli`, a command-line receiver tool.

This repository is the **Turkish fork of [AlbrechtL/welle.io](https://github.com/AlbrechtL/welle.io) maintained by ptmy53**. The goal is to make the application interface fully usable in Turkish.

### Turkish language support

- **All 429 UI source strings** were translated into Turkish: main view, all settings pages, expert settings, DAB programme types, language names and all device error messages.
- New translation source: `src/welle-gui/i18n/tr_TR.ts` (Qt Linguist source). `tr_TR.qm` is generated by `lrelease` during the build.
- Language selection: **Settings → Global settings → Language → Türkçe**. With *Auto*, the app opens in Turkish automatically on Turkish operating systems.
- Settings are stored under `%APPDATA%\io.welle.welle-gui` on Windows.
- The changes are proposed upstream in [PR #992](https://github.com/AlbrechtL/welle.io/pull/992) (the earlier PR #962 was closed).

### Features

- DAB and DAB+ digital radio reception and playback
- Station list, ensemble information, signal quality indicator
- Programme information (DLS), MOT slideshow and EPG data
- Multi-language interface (including Turkish); modern Qt 6 QML interface
- `welle-cli`: command-line receiver, HTTP stream and DAB data services
- RTL-SDR, Airspy, SoapySDR and I/Q RAW file input support

### Windows test build

`welle-io-2.7-tr_TR-win64.zip` on the Releases page is a portable test build of **welle.io 2.7 + complete Turkish interface**, built with Qt 6.5 (MinGW, x86_64):

1. Extract the ZIP to a folder.
2. Double-click `welle.io.exe`.
3. Go to ☰ menu → **Settings → Global settings → Language → Türkçe** (with Auto, Turkish Windows opens in Turkish automatically).
4. Connect a DAB receiver (RTL-SDR, etc.); you can use the "Null device" mode to try the interface without hardware.

> This build is unofficial, requires no installation and runs as a portable app.

### Supported hardware

- **RTL2832U** (`rtl-sdr`, `rtl_tcp`)
- **Airspy R2 / Airspy Mini** (Airspy HF+ is not supported due to limited bandwidth)
- **SoapySDR**-supported devices (LimeSDR, USRP, gr-osmosdr / uhd devices, etc.)
- **I/Q RAW file** input

The device must be tunable to DAB/DAB+ frequencies.

### Building from source

See the upstream [README](https://github.com/AlbrechtL/welle.io#building) for requirements and detailed build steps. In short:

- CMake, C++17 compiler, Qt 6.8+ (Quick, QML, Multimedia, Websockets), FFTW3, FAAD, RTL-SDR / Airspy / SoapySDR libraries
- The translation source is compiled to `tr_TR.qm` with `lrelease`

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### Release notes

Version changes are published on the **[Releases](https://github.com/ptmy53/welle.io/releases)** page.

### License and credits

- Original project: [AlbrechtL/welle.io](https://github.com/AlbrechtL/welle.io) — GPL-2.0 ([COPYING](./COPYING))
- This fork: [ptmy53](https://github.com/ptmy53)
- Contributors and thanks: [AUTHORS](./AUTHORS), [THANKS](./THANKS)
