# Hand Rover: Derin Öğrenme Tabanlı El Hareketleri ile Güvenli İnsansız Kara Aracı Kontrol Sistemi

**Hand Rover**, RF/kablosuz haberleşme tabanlı uzaktan kontrol sistemlerindeki sinyal karıştırma (jamming), müdahale ve yetkisiz erişim risklerini azaltmak amacıyla geliştirilmiş, görüntü işleme ve derin öğrenme tabanlı temassız insansız kara aracı (İKA) kontrol sistemidir.

> **Not — Kaynak Kod Erişimi Hakkında:**  
> Bu proje **TÜBİTAK 2209-A Üniversite Öğrencileri Araştırma Projeleri Destekleme Programı** kapsamında desteklenmeye hak kazanmıştır. Devam eden Ar-Ge süreçleri, proje kapsamındaki gizlilik/akademik yayın takvimi ve olası fikri/sınai mülkiyet (patent / faydalı model) değerlendirmeleri nedeniyle kaynak kodlar ve eğitilmiş model ağırlıkları bu repoda kamuya açık olarak paylaşılmamaktadır. Sistemin çalışma prensibi ve saha/test performansına ilişkin detaylar aşağıda ve demo videosunda sunulmuştur.

---

## Sistem Mimarisi ve Öne Çıkan Özellikler

### 1. İki Aşamalı Güvenlik ve Yetkilendirme Mekanizması
Yetkisiz kişilerin aracı kontrol etmesini önlemek için motor sürücü katmanı yazılım kilidi arkasında tutulur:
- **1. Aşama — Fiziksel Anahtar (ArUco İşaretleyici):** Sistemin bekleme modundan çıkması için kameraya önceden tanımlı ArUco işaretleyicisi gösterilir.
- **2. Aşama — Biyometrik Doğrulama (Face ID):** ArUco doğrulamasının ardından yüz tanıma algoritması operatör kimliğini doğrular. Her iki aşama tamamlanmadan araç el hareketi komutlarını işleme almaz.

### 2. Gerçek Zamanlı El Hareketi Tanıma
- **Model Mimarisi:** Gömülü donanım üzerinde yüksek hız ve düşük gecikme sağlamak için **MobileNetV2** tabanlı sınıflandırma mimarisi kullanılmıştır.
- **Veri Seti ve Ön İşleme:** 9.900 görüntüden oluşan dengeli bir veri seti ile eğitilmiş; yalnızca elin bulunduğu İlgi Alanı (ROI) odaklanılarak farklı ışık ve arka plan koşullarında kararlılık sağlanmıştır.
- **Desteklenen Komutlar:** `STOP` (Dur), `FORWARD` (İleri), `BACKWARD` (Geri), `RIGHT` (Sağ), `LEFT` (Sol).

### 3. Donanım Bileşenleri
- **Görüntü İşleme ve Karar Birimi:** NVIDIA Jetson Nano
- **Kamera:** USB Kamera (Everest SC-HD03)
- **Alt Seviye Kontrol ve Sürücü Katmanı:** Arduino, L298N Motor Sürücü ve 4WD DC Motor Şasi

---

## Deneysel Sonuçlar ve Performans Metrikleri

| Metrik | Değer / Sonuç |
| :--- | :--- |
| **Genel Model Doğruluğu (Accuracy)** | **%98.93** |
| **Ortalama F1-Skoru** | **0.99** |
| **Uçtan Uca Tepki Süresi** | **~85 ms** |
| **Yetkisiz Müdahale Engelleme Oranı** | **%100** (ArUco + Face ID) |

### Sınıf Bazlı Test Performansı (1.980 Test Görüntüsü)
| Komut Sınıfı | Kesinlik (Precision) | Duyarlılık (Recall) | F1-Skoru |
| :--- | :---: | :---: | :---: |
| **Stop (Dur)** | 1.00 | 1.00 | 1.00 |
| **Forward (İleri)** | 1.00 | 1.00 | 1.00 |
| **Backward (Geri)** | 0.98 | 0.97 | 0.97 |
| **Right (Sağ)** | 0.97 | 0.98 | 0.98 |
| **Left (Sol)** | 1.00 | 1.00 | 1.00 |

