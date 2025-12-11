# 🛒 Satış Tahmini – Linear Regression & LSTM Karşılaştırması

Bu proje, zaman serisi satış verisini hem klasik makine öğrenmesi (Linear Regression) hem de derin öğrenme (LSTM) modelleri ile tahmin ederek performanslarını karşılaştırır.

Veri seti gerçek değildir; trend, mevsimsellik, kampanya etkileri ve rastgele gürültü kullanılarak **simüle edilmiştir**. Bu yöntem, veri gizliliği olmadan model karşılaştırması yapmayı mümkün kılar.

---

## 🎯 Amaç

- Zaman serisi veri oluşturma (synthetic dataset)  
- Feature engineering (lag & rolling özellikleri)  
- Linear Regression ile temel tahmin modeli  
- LSTM ile sekans tabanlı derin öğrenme modeli  
- Modellerin RMSE ve MAE metrikleriyle karşılaştırılması  
- LSTM eğitim sürecinin loss grafiği

---

## 📁 Proje Yapısı

```text
07_sales_forecasting_lstm_vs_linear/
├── notebooks/
│   └── sales_forecasting_lstm_vs_linear.ipynb
├── figures/
│   └── lstm_loss_curve.png
├── requirements.txt
└── README.md
````

---

## 🧪 Analiz Adımları

### 1️⃣ Synthetic Satış Verisi Oluşturma

Proje, 2019–2023 arası günlük veri üretir:

* Trend (artan talep)
* Haftalık mevsimsellik
* Yıllık mevsimsellik
* Kampanya etkisi (%10 gün)
* Gürültü

### 2️⃣ Feature Engineering

Zaman serisi özellikleri eklenmiştir:

* `day_of_week`, `month`, `year`
* `sales_lag_1`, `sales_lag_7`
* `sales_roll_7`, `sales_roll_30`

### 3️⃣ Linear Regression

* Zaman bazlı train/test bölünmesi
* RMSE ve MAE hesaplama
* “Gerçek vs Tahmin” grafiği

### 4️⃣ LSTM (CPU uyumlu)

* 30 günlük pencere ile sekans oluşturma
* MinMaxScaler normalizasyon
* Hafif LSTM mimarisi (CPU için optimize)
* 8 epoch eğitim
* Validation loss eğrileri
* Gerçek vs Tahmin grafiği

### 5️⃣ Model Karşılaştırması

Her iki model test setinde değerlendirilmiştir:

* Linear Regression
* LSTM

---

## 📊 LSTM Loss Eğrisi

Aşağıdaki grafik, LSTM modelinin eğitim sürecini göstermektedir:

![LSTM Loss Curve](figures/lstm_loss_curve.png)

---

## 🔧 Kullanılan Teknolojiler

* Python
* NumPy, Pandas
* Matplotlib
* Scikit-learn
* TensorFlow (CPU)

---

## 🚀 Çalıştırma

### 1. Bağımlılıkları yükle:

```bash
pip install -r requirements.txt
```

### 2. Notebook'u aç:

```bash
jupyter notebook
```

### 3. Şu dosyayı çalıştır:

```
notebooks/sales_forecasting_lstm_vs_linear.ipynb
```

Her hücreyi sırayla çalıştırarak Linear Regression ve LSTM modellerinin tahmin performanslarını görebilirsiniz.

