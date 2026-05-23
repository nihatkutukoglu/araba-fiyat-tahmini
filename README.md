# 🚗 2. El Araç Fiyat Tahmini: Uçtan Uca Makine Öğrenmesi Projesi

**Geliştirici:** Nihat KÜTÜKOĞLU  
**Proje Konusu:** İkinci El Otomobil Piyasa Fiyatı Tahmini  
**Kullanılan Algoritma:** AdaBoost Regressor  
**Optimizasyon:** Optuna (Hiperparametre Ayarlaması)

---

### 📌 Projenin Amacı
Bu projenin temel amacı; araçların markası, modeli, üretim yılı, kilometresi, yakıt ve şanzıman tipi gibi çeşitli teknik ve geçmiş verilerini kullanarak **piyasa satış fiyatlarını yüksek doğrulukla tahmin edebilen** akıllı bir Makine Öğrenmesi (Yapay Zeka) modeli geliştirmektir.

### 📊 Veri Seti Hakkında
Modelin eğitiminde kullanılan `cardekho.csv` veri seti, binlerce 2. el aracın piyasa bilgilerini içermektedir. Başlıca özellikler:
- **Araç Bilgileri:** Marka (Brand), Model, Araç Yaşı (Vehicle Age)
- **Kullanım Geçmişi:** Yapılan Kilometre (Km Driven)
- **Teknik Detaylar:** Yakıt Tipi (Fuel Type), Şanzıman Tipi (Transmission), Motor Hacmi (Engine), Motor Gücü (Max Power)
- **Hedef Değişken:** Satış Fiyatı (Selling Price)

---

### 🛠️ Proje İş Akışı ve Geliştirme Aşamaları

#### 1. Keşifçi Veri Analizi (EDA) ve Görselleştirme
- Sütunların anlamları çıkarıldı ve veri tipleri incelendi.
- Araç fiyatlarının, kilometrenin ve yaşın dağılımları histogramlar ve Boxplotlar ile incelenerek devasa ölçekteki **aykırı değerler (outliers)** tespit edildi.
- Korelasyon Isı Haritası (Heatmap) çizilerek fiyat üzerinde en çok etkisi olan parametreler (Motor gücü, Hacim, Yaş) saptandı.

#### 2. Veri Temizliği ve Özellik Mühendisliği (Feature Engineering)
- `ISUZU` ve `Isuzu` gibi veri giriş hataları standartlaştırılarak temizlendi.
- Modele değer katması için **'Yıllık Ortalama Kilometre'**, **'Lüks Marka Sınıflandırması (is_premium)'** ve **'Performans Puanı (Güç/Motor Oranı)'** gibi yeni sentetik özellikler türetildi.
- Modeli yanıltmaması için en üstteki %1'lik aşırı uç noktalar mantıklı bir tavan değere çekildi (Winsorization).

#### 3. Veri Sızıntısını (Leakage) Önleme ve Hedef Kodlama (Target Encoding)
- Modelin test verisinden kopya çekmesini (Data Leakage) engellemek adına, **Target Encoding** işlemi Train-Test Split adımından **SONRA** uygulandı.
- Onlarca farklı Marka ve Model verisi, kendi eğitim setindeki ortalama pazar değerleri ile sayısallaştırılarak modele "marka prestiji" matematiksel olarak öğretildi.

#### 4. Modelleme ve Hiperparametre Optimizasyonu
- Topluluk (Ensemble) algoritmalarından olan **AdaBoost Regressor** (tabanında DecisionTreeRegressor ile) kullanıldı.
- Manuel denemeler yerine, **Optuna** kütüphanesi kullanılarak en iyi Ağaç Derinliği, Tahminci Sayısı ve Öğrenme Oranı parametreleri otomatik olarak bulduruldu.

---

### 🏆 Nihai Model Performansı ve Sonuçlar

| Metrik | Değer | Durum |
| :--- | :--- | :--- |
| **R² Skoru** | ~ %95.6 (Varyans açıklama oranı) | **Mükemmel** ✅ |
| **MAE** | ~ 80,000 ₺ (Ortalama sapma) | **Piyasaya Göre Çok Başarılı** ✅ |
| **Overfit Kontrolü** | Train ve Test skorları tutarlı. | **Ezber (Overfit) Yok** ✅ |

> **Sonuç:** Bu proje, baştan sona profesyonel standartlarda (Data Leakage koruması, Outlier yönetimi ve Optuna destekli ayarlama) tasarlanmış olup; bir aracın verileri girildiğinde piyasa değerini **%95.6** oranında bir tutarlılıkla tahmin edebilen endüstriyel kalitede bir Makine Öğrenmesi projesidir.
