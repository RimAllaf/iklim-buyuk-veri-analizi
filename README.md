# Proje 11: Hava Durumu ve İklim Büyük Veri Analizi

## Proje Özeti
* **Problem:** Uzun yıllara ait büyük meteorolojik veri üzerinden iklim ve ekstrem olay örüntülerini incelemek.
* **Araştırma Sorusu:** Büyük hacimli tarihsel veri iklim eğilimlerini nasıl görünür kılar?

## Ekip ve Görev Dağılımı
| Rol | Öğrenci | Görev | Klasör |
| :--- | :--- | :--- | :--- |
| Öğrenci 1 | **Rim** | Çok yıllı hava durumu veri setini hazırlar. | `01_veri_hazirlama/` |
| Öğrenci 2 | **Betül** | Eksik istasyon/gün kayıtlarını temizler ve kalite kontrolü yapar. | `02_veri_temizleme/` |
| Öğrenci 3 | **Esra Sağdıç** | Spark ile bölge, yıl, ay ve istasyon bazlı aggregation yapar. | `03_spark_aggregation/` |
| Öğrenci 4 | **Tuana Ünal** | Sıcaklık/yağış tahmini veya ekstrem olay sınıflandırması geliştirir. | `04_makine_ogrenmesi/` |
| Öğrenci 5 | *(Eklenecek)* | Uzun dönem trend görselleştirmesi ve dosya formatı performans karşılaştırması yapar. | `05_gorsellestirme_benchmark/` |

---

## Veri Seti Özeti (Öğrenci 1: Rim)
* **Veri Kaynağı:** Meteostat Açık Meteoroloji Arşivi (`data.meteostat.net` — WMO / NOAA / ulusal meteoroloji istasyonları)
* **Kapsam:** Türkiye, Akdeniz, Balkanlar, Orta Avrupa ve Kuzey Avrupa (35 ülke)
* **Zaman Aralığı:** 1995 – 2025 (**31 yıl, günlük ölçümler**)
* **Toplam Satır Sayısı:** **24.026.971 satır**
* **Ham Parquet Boyutu:** **182,2 MB** (31 adet yıllık Parquet dosyası)

### Bölgelere Göre Satır Dağılımı
| Bölge | Satır Sayısı |
| :--- | ---: |
| Orta Avrupa (`Orta_Avrupa`) | 14.285.082 |
| Kuzey Avrupa (`Kuzey_Avrupa`) | 4.612.725 |
| Akdeniz (`Akdeniz`) | 3.177.453 |
| Balkanlar (`Balkanlar`) | 1.264.532 |
| Türkiye (`Turkiye`) | 687.179 |
| **Toplam** | **24.026.971** |

### Büyük Veri Setine Erişim
* **Google Drive (`raw_parquet/`):** https://drive.google.com/drive/folders/1dD5megAAbOb7hSbtvk_mDvgWNLVfMP9w?usp=sharing
* **Küçük Örnek Veri:** `01_veri_hazirlama/sample_weather.csv` (~15.500 satır)

### Veri Sözlüğü (Kolonlar)
| Kolon | Açıklama | Birim |
| :--- | :--- | :--- |
| `station` | İstasyon ID | Metin |
| `date` | Ölçüm tarihi | YYYY-AA-GG |
| `temp` / `tmin` / `tmax` | Günlük ortalama, min, max sıcaklık | °C |
| `rhum` | Günlük ortalama bağıl nem | % |
| `prcp` | Günlük toplam yağış | mm |
| `snwd` | Kar kalınlığı | mm |
| `wspd` / `wpgt` | Ortalama rüzgar hızı ve maks. rüzgar hamlesi | km/sa |
| `pres` | Deniz seviyesi hava basıncı | hPa |
| `tsun` | Günlük güneşlenme süresi | Dakika |
| `cldc` | Bulutluluk oranı | Okta |
| `*_source` | İlgili ölçümün resmi veri kaynağı (`ghcnd`, `dwd_daily`, `isd_lite` vb.) | Metin |
| `station_name` / `country` / `bolge` | İstasyon adı, ülke kodu ve coğrafi bölge | Metin |
| `latitude` / `longitude` / `elevation` | Enlem, boylam ve rakım | Derece / Metre |

---

## Temiz Veri Seti (Öğrenci 2: Betül)
Ham veri kalite kontrolünden geçirilip temizlendi. **Sonraki adımlar (Spark aggregation, makine öğrenmesi, görselleştirme) bu temiz veriyi kullanmalıdır.** Ayrıntılar: [`02_veri_temizleme/README.md`](02_veri_temizleme/README.md) · Rapor: [`02_veri_temizleme/veri_kalite_raporu.md`](02_veri_temizleme/veri_kalite_raporu.md)

* **Konum:** `data/clean/weather_clean/` (yıl bölümlemeli Parquet: `yil=1995/` … `yil=2025/`)
* **Toplam Satır Sayısı:** **23.983.762 satır** · 3.536 istasyon · 52 kolon · 188,6 MB
* **Google Drive (`weather_clean/` ve `stations_metadata_temiz.csv`):** https://drive.google.com/drive/folders/1VM-SRVtqG3g6j83D6RXRvurhcOqgSIY6?usp=sharing
* **Spark ile okuma:** `spark.read.parquet("data/clean/weather_clean")` (Windows notu ve test: [`02_veri_temizleme/spark_okuma_testi.ipynb`](02_veri_temizleme/spark_okuma_testi.ipynb))
* **Bu veriyi kullanan adımlar:** Spark aggregation ([`03_spark_aggregation/`](03_spark_aggregation/)) ve makine öğrenmesi ([`04_makine_ogrenmesi/`](04_makine_ogrenmesi/)); makine öğrenmesi adımı ayrıca kalite işaretlerini ve `A` sınıfı istasyonları kullanıyor.

### Yapılan Temizlik (Özet)
| İşlem | Etkilenen |
| :--- | ---: |
| Çalışma bölgesi dışındaki 2 istasyon (Pasifik) ve 2 kopya istasyonun satırları silindi | 42.689 satır |
| İmkansız değerler, takılı sensör değerleri ve kopya yağış değerleri boşaltıldı (`tmin > tmax`, %0 nem, −99.9 kodu, haftalarca aynı değer vb.) | 48.847 değer |
| Kopya istasyonda silinen satırların, uzun kayıtlı eşinde boş olan ölçümleri aktarıldı | 4.654 değer |
| En çok 2 günlük sıcaklık boşlukları dolduruldu | 1.265.017 değer |
| Güçlü aykırı değerler ve tek günlük sıcaklık sıçramaları işaretlendi (silinmedi) | 68.520 değer |

### Eklenen Kolonlar
| Kolon | Açıklama |
| :--- | :--- |
| `temp/tmin/tmax_dolduruldu` | Değer ölçülmedi, kısa boşlukta tahmin edilerek dolduruldu |
| `*_aykiri` (7 kolon) | Güçlü aykırı değer (istasyon + ay bazında IQR 3 ve \|z\| > 3) ya da tek günlük sıcaklık sıçraması; hata da olabilir, gerçek ekstrem olay da |
| `*_tahmin` (11 kolon) | Değer hava tahmini / model çıktısı (`dwd_mosmix`, `metno_forecast`) ya da böyle bir değerden doldurulmuş; 2021 sonrasında değerlerin %44–56'sı |
| `yil` | Yıl (klasör adından gelir) |

> **Önemli:** Uzun dönem trend analizlerinde `*_tahmin = False`, ekstrem değer analizlerinde `*_aykiri` filtresi kullanılmalıdır. İstasyon seçimi için `stations_metadata_temiz.csv` içindeki `kalite_sinifi` kolonu kullanılabilir (`A`: ≥ 20 yıl ve ≥ %90 kapsam, 1.438 istasyon).

---

## Spark Aggregation ve Büyük Veri Analizi (Öğrenci 3: Esra Sağdıç)
Temiz veri seti (`data/clean/weather_clean/`) üzerinde **PySpark 3.5 DataFrame API, Window Functions, Broadcast Join ve Spark SQL** kullanılarak büyük ölçekli iklim özetleri ve performans deneyleri hazırlanmıştır. Ayrıntılar: [`03_spark_aggregation/README.md`](03_spark_aggregation/README.md) · Rapor: [`03_spark_aggregation/spark_analiz_raporu.md`](03_spark_aggregation/spark_analiz_raporu.md)

* **Ana Notebook (Colab / Jupyter):** [`03_spark_aggregation/03_spark_aggregation.ipynb`](03_spark_aggregation/03_spark_aggregation.ipynb)
* **Üretilen Özet Parquet Çıktıları (`data/aggregated/`):**
  * `bolge_yillik_ozet.parquet` · `bolge_aylik_mevsimsellik.parquet` · `istasyon_ozet.parquet`
  * `iklim_anomalisi_yillik.parquet` · `ekstrem_olaylar_yillik.parquet`
* **Özet CSV Tabloları ve Grafikler:** `03_spark_aggregation/ciktilar/` ve `03_spark_aggregation/ciktilar/grafikler/`

---

## Makine Öğrenmesi: Ekstrem Sıcak Gün Tahmini (Öğrenci 4: Tuana Ünal)
Temiz veri seti üzerinde **PySpark 4.0 MLlib** ile bir istasyonda **yarın aşırı sıcak gün** (istasyonun o ayki 1995–2014 90. persentilini aşan `tmax`) olup olmayacağı tahmin edildi. Ayrıntılar: [`04_makine_ogrenmesi/README.md`](04_makine_ogrenmesi/README.md) · Rapor: [`04_makine_ogrenmesi/model_raporu.md`](04_makine_ogrenmesi/model_raporu.md)

* **Ana Notebook (Colab / Jupyter):** [`04_makine_ogrenmesi/04_makine_ogrenmesi.ipynb`](04_makine_ogrenmesi/04_makine_ogrenmesi.ipynb)
* **Veri:** A sınıfı 1.100 istasyon · 9,82 M satır × 30 özellik (Spark Window: lag/lead/rangeBetween) · zamana göre bölme (eğitim 1995–2014, test 2018–2020, ek test 2021–2025)
* **Modeller:** Logistic Regression, Random Forest, GBT (sınıflandırma) · Linear Regression, GBT Regressor (yarının `tmax` değeri)

| Sonuç (test 2018–2020) | Değer |
| :--- | :--- |
| En iyi model | **GBT**, PR-AUC **0,632** (en iyi basit kural 0,559, rastgele 0,153) |
| Yakalanan aşırı sıcak gün / uyarı doğruluğu | %63 / %58 |
| 2021–2025 (ek test) | PR-AUC 0,633: ısınmaya rağmen başarı korundu |
| Regresyon (yarının `tmax`) | MAE 2,03 °C, R² 0,917 |
| Ölçek deneyi | 100 B → 6,17 M satır: 40 → 144 sn; başarı 1 M satırdan sonra doyuyor |

* **Bulgu:** Aynı 1995–2014 eşiğiyle aşırı sıcak gün oranı her bölgede %9,5'ten 2021–2025'te %15–17'ye çıktı.
* **Çıktılar:** `04_makine_ogrenmesi/ciktilar/` (CSV tabloları) ve `04_makine_ogrenmesi/ciktilar/grafikler/`
