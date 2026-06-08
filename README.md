# PI Metal Detector Data Acquisition System

ESP32 tabanlı bir Pulse Induction (PI) metal dedektörü için geliştirilmiş veri toplama yazılımı.

Bu proje, makine öğrenmesi modellerinin eğitilmesinde kullanılabilecek yüksek kaliteli PI dedektör verileri üretmek amacıyla tasarlanmıştır. Sistem, çevresel gürültüyü azaltmak ve daha kararlı sönümleme (decay) eğrileri elde etmek için yüksek örnekleme (10× oversampling) ve kısa darbe süresi (50 μs pulse width) tekniklerini kullanır.

## Features

* ESP32 tabanlı veri toplama sistemi
* Pulse Induction (PI) algılama yöntemi
* 50 μs darbe süresi
* 10× oversampling desteği
* Otomatik ortam kalibrasyonu
* Gerçek zamanlı metal algılama
* CSV formatında veri çıktısı
* Makine öğrenmesi veri seti üretimine uygun yapı

---

## Hardware Configuration

| ESP32 Pin | Mode          | Description                       |
| --------- | ------------- | --------------------------------- |
| GPIO32    | Output        | MOSFET Gate tetikleme pini        |
| GPIO33    | Analog Input  | Bobin sönümleme eğrisi ölçümü     |
| GPIO0     | Input Pull-Up | Veri kaydı başlatma butonu (BOOT) |
| GPIO25    | Output        | Metal algılama durum LED'i        |

### Connection Overview

* **GPIO32** → MOSFET Gate
* **GPIO33** → Coil Signal / ADC Input
* **GPIO0** → On-board BOOT Button
* **GPIO25** → Detection LED

---

## Installation

### 1. Arduino IDE Installation

Arduino IDE'yi kurun:

https://www.arduino.cc/en/software

### 2. ESP32 Board Package

Arduino IDE içerisinde:

**File → Preferences**

Aşağıdaki URL'yi *Additional Board Manager URLs* alanına ekleyin:

```text
https://dl.espressif.com/dl/package_esp32_index.json
```

Ardından:

```text
Tools → Board → Boards Manager
```

menüsünden **ESP32 by Espressif Systems** paketini yükleyin.

### 3. Upload Firmware

1. Projeyi klonlayın veya indirin.
2. `.ino` dosya adı ile klasör adının aynı olduğundan emin olun.
3. ESP32'yi USB ile bağlayın.
4. Kart olarak **ESP32 Dev Module** seçin.
5. Doğru COM portunu seçin.
6. Upload butonuna basın.

Yükleme sırasında bağlantı sorunu yaşanırsa:

* BOOT tuşuna basılı tutun.
* Upload işlemi başlayınca bırakın.

---

## Usage

### Serial Monitor

Arduino IDE Serial Monitor ayarları:

```text
Baud Rate: 115200
Line Ending: None
```

---

## Startup Calibration

Sistem açıldığında otomatik olarak ortam kalibrasyonu gerçekleştirir.

Kalibrasyon süresi yaklaşık:

```text
3 - 4 saniye
```

Bu süreçte bobine herhangi bir metal yaklaştırılmamalıdır.

---

## Detection Mode

Kalibrasyon tamamlandıktan sonra sistem normal çalışma moduna geçer.

Metal algılandığında:

* GPIO25 üzerindeki LED aktif olur.
* Sistem gerçek zamanlı tepki verir.

---

## Data Recording Mode

Makine öğrenmesi veri seti oluşturmak için:

1. Hedef metali sabit bir konumda tutun.
2. BOOT butonuna kısa süre basın.
3. Sistem veri kaydını başlatacaktır.

Kayıt süresi:

```text
5 saniye
```

Çıktı formatı:

```csv
sample,raw_signal,delta_signal
0,1234,18
1,1228,12
2,1219,9
...
```

Veriler Serial Monitor üzerinden CSV formatında aktarılır.

Bu veriler:

* Edge Impulse
* TensorFlow
* Scikit-Learn
* TinyML platformları

gibi makine öğrenmesi araçlarında kullanılabilir.

---

## Typical Output Rate

Yaklaşık veri üretim hızı:

```text
12 - 15 samples/second
```

Kullanılan donanım ve seri haberleşme yapılandırmasına bağlı olarak değişebilir.

---

## Applications

* Metal sınıflandırma
* Hedef tanımlama
* TinyML projeleri
* Gömülü yapay zeka sistemleri
* PI dedektör araştırmaları
* Veri seti oluşturma çalışmaları

---

## License

This project is provided for research, educational and experimental purposes.
