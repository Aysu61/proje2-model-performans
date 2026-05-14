# Proje 2: Model Performans Değerlendirme

**Ders:** Veri Bilimi için İstatistik  
**Bölüm:** Yapay Zeka ve Makine Öğrenmesi — 2. Sınıf  
**Dönem:** 2025-2026 Bahar  

---

## Proje Özeti

Bu projede, kalp hastalığı teşhisi için eğitilen bir **Lojistik Regresyon** modelinin performansı istatistiksel yöntemlerle değerlendirilmektedir. Temel amaç; modelin doğruluğunun şans ötesinde istatistiksel olarak anlamlı olduğunu kanıtlamak ve güven aralıkları ile hipotez testleri kullanarak sonuçları yorumlamaktır.

### Uygulanan İstatistiksel Yöntemler

| Yöntem | Amaç |
|--------|------|
| Bernoulli Dağılımı | Her test örneğini bağımsız bir deneme olarak modelleme |
| Binom Dağılımı | Toplam doğru tahmin sayısının dağılımı, E[X] ve Var(X) |
| Wald Güven Aralığı | Accuracy için %95 güven aralığı |
| Z-Testi (Tek Oran) | H₀: p=0.5 hipotezini test etme |
| 5-Fold Cross-Validation | Genelleşebilirlik değerlendirme |
| Shapiro-Wilk & Q-Q Plot | CV skorlarının normalliği (MLT doğrulaması) |
| ROC-AUC | Eşik bağımsız sınıflandırma performansı |

---

## Veri Seti

**Heart Disease Dataset**  
- Kaynak: [Kaggle](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)  
- Boyut: 1024 hasta, 13 özellik  
- Hedef: `target` (0: Sağlıklı, 1: Kalp hastalığı var)  
- Eksik veri: Yok  

### Özellikler

| Özellik | Açıklama |
|---------|----------|
| age | Yaş |
| sex | Cinsiyet (1=erkek, 0=kadın) |
| cp | Göğüs ağrısı tipi (0-3) |
| trestbps | Dinlenme kan basıncı (mmHg) |
| chol | Serum kolesterol (mg/dl) |
| fbs | Açlık kan şekeri > 120 mg/dl |
| restecg | Dinlenme EKG sonuçları |
| thalach | Maksimum kalp atış hızı |
| exang | Egzersizle oluşan anjina |
| oldpeak | ST depresyonu |
| slope | ST segmentinin eğimi |
| ca | Fluoroskopi ile renklenen damar sayısı |
| thal | Talasemi (3=normal, 6=sabit hata, 7=tersinir hata) |

---

## Kurulum ve Çalıştırma


### Çalıştırma

```bash
jupyter notebook main_analysis.ipynb
```

Notebook sırayla çalıştırıldığında tüm grafikler ve sonuçlar otomatik olarak üretilir.

### Dosya Yapısı

```
proje2-model-performans/
│
├── main_analysis.ipynb   # Ana analiz notebook'u
├── report.pdf            # Notebook'tan export edilen rapor
├── README.md             # Bu dosya
│
└── data/
    └── heart.csv         # Veri seti
```

---

## Temel Sonuçlar

- **Test Accuracy:** ~%80
- **AUC Skoru:** ~0.88
- **CV Ortalama:** ~%83
- **Hipotez Testi:** p < 0.05 → H₀ reddedildi (model şanstan anlamlı derecede iyi)
- **%95 Güven Aralığı:** Accuracy, hesaplanan aralık içinde

---

