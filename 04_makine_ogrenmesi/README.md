# 04 - Makine Öğrenmesi: Ekstrem Sıcak Gün Tahmini (Spark MLlib)

**Öğrenci 4:** Tuana  
**Girdi:** `data/clean/weather_clean/` (Öğrenci 2, 23.983.762 satır) ve `data/clean/stations_metadata_temiz.csv`  
**Durum:** 🚧 Çalışma sürüyor. Her adım ayrı bir commit olarak eklenir.

## Araştırma Sorusu
> Geçmiş günlerin hava ölçümlerine bakarak, bir istasyonda **yarın aşırı sıcak bir gün** olacağını büyük veri üzerinde tahmin edebilir miyiz?

**Aşırı sıcak gün (etiket = 1):** Yarının en yüksek sıcaklığı (`tmax`), o istasyonun o aydaki **1995–2014 baz dönemi 90. persentilini** aşıyorsa. Sabit bir eşik (ör. 35 °C) yerine istasyona göre değişen eşik kullanılır. Böylece Norveç'teki ve Türkiye'deki istasyonlar kendi iklimlerine göre değerlendirilir.

Ek olarak yarının `tmax` değeri için bir **regresyon** modeli kurulur.

## Yol Haritası
| Adım | İçerik | Durum |
| :--- | :--- | :---: |
| 1 | Ortam kurulumu, klasör iskeleti | ✅ |
| 2 | Temiz verinin yüklenmesi (Colab / Drive / yerel) | ⏳ |
| 3 | Kaliteli veri seçimi (`~tmax_tahmin`, `~tmax_aykiri`, A sınıfı istasyonlar) | ⏳ |
| 4 | Etiket: istasyon-ay bazlı 90. persentil eşiği | ⏳ |
| 5 | Özellik mühendisliği (Spark Window: lag, hareketli ortalama, mevsim) | ⏳ |
| 6 | Zamana göre bölme (eğitim 1995–2014 · doğrulama 2015–2017 · test 2018–2020 · ek test 2021–2025) | ⏳ |
| 7 | Basit karşılaştırma modeli (baseline) | ⏳ |
| 8 | MLlib modelleri: Logistic Regression, Random Forest, GBT | ⏳ |
| 9 | Ek regresyon modeli: yarının `tmax` tahmini | ⏳ |
| 10 | Değerlendirme: PR-AUC, ROC-AUC, F1, karışıklık matrisi, bölge/yıl kırılımı | ⏳ |
| 11 | Modelin açıklanması: özellik önemi, hata analizi | ⏳ |
| 12 | Büyük veri deneyi: 100K / 1M / 5M / tam veri, `cache()`, Spark vs scikit-learn | ⏳ |
| 13 | Rapor (`model_raporu.md`) | ⏳ |
| 14 | Teslim ve ana README güncellemesi | ⏳ |

## Ortam
* **Yerel:** Windows 11, 12 çekirdek, 15 GB RAM, Java 21, Python 3.12, **PySpark 4.0.5** (Local Mode)
* **Colab:** Notebook, Öğrenci 3'ün notebook'u gibi Google Colab'da da çalışacak şekilde yazılır.

```bash
pip install -r 04_makine_ogrenmesi/requirements.txt
```

## Klasördeki Dosyalar
| Dosya | Açıklama |
| :--- | :--- |
| `04_makine_ogrenmesi.ipynb` | Ana notebook (adım adım genişletilir) |
| `requirements.txt` | Gerekli Python paketleri |
| `ciktilar/` | Metrik tabloları (CSV) |
| `ciktilar/grafikler/` | Model grafikleri (PNG) |
