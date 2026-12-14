# 03 - Apache Spark ile Büyük Veri Aggregation ve Performans Analizi

**Öğrenci 3:** Esra Sağdıç  
**Girdi:** `data/clean/weather_clean/` (23.983.762 satır, 3.536 istasyon, 1995–2025, 52 kolon, 188,6 MB) ve `data/clean/stations_metadata_temiz.csv`  
**Çıktı:** `data/aggregated/` (Parquet dosyaları — Öğrenci 4 ve 5 için) ve `03_spark_aggregation/ciktilar/` (özet CSV tabloları ve PNG grafikler)

---

## Bu Modülde Neler Yapılır?

1. **Çok Boyutlu Spark Aggregation:** Bölge, yıl, ay, mevsim ve istasyon bazında ortalama/min/maks sıcaklık, yağış, nem, rüzgâr ve güneşlenme özetleri üretilir. Aylık ortalamalarda WMO standardına uygun olarak ayda en az 20 gün ölçümü olan istasyon-ayları esas alınır.
2. **Kalite Bayrakları ve `kalite_sinifi = A` İstasyon Kontrolü:**
   * 2021 sonrasında değerlerin %44–56'sı model/tahmin kaynaklı (`*_tahmin = True`) olduğu için trendler hem **tüm veriyle** hem **`*_tahmin = False` (yalnızca gerçek gözlem)** ile ayrı ayrı hesaplanır.
   * İstasyon sayısının yıllara göre değişmesinden (1995'te 1.238 → 2025'te ~3.500) kaynaklı yanlılığı önlemek için `stations_metadata_temiz.csv` ile **Broadcast Join** yapılarak Öğrenci 2'nin belirlediği **A Sınıfı uzun ve sürekli istasyonlar (`kalite_sinifi` = `A`, 1.438 istasyon)** üzerinde ek doğrulama yapılır.
3. **İleri Analitik (Window Functions & Ekstrem Olaylar):**
   * Her istasyonun 1995–2014 baz dönem ortalamasına göre **Yıllık İklim Anomalisi ($\Delta T$)**, 5 yıllık hareketli ortalama ve bölge içi sıralama (`dense_rank`) hesaplanır.
   * Aşırı sıcak gün (`tmax >= 35°C`), don günü (`tmin <= 0°C`) ve şiddetli yağış (`prcp >= 30 mm` ve `50 mm`) sayıları `*_aykiri` bayrağı dikkate alınarak ve istasyon başına normalize edilerek analiz edilir.
4. **Spark SQL, Catalyst Optimizer ve RDD Karşılaştırması:**
   * `createOrReplaceTempView("iklim")` ile SQL sorguları çalıştırılır, DataFrame API ile Spark SQL'in aynı fiziksel yürütme planını ürettiği `explain()` ile gösterilir; RDD vs DataFrame hız farkı ölçülür.
5. **Zorunlu Big Data Performans Deneyleri (100K · 1M · 5M · ~24M):**
   * **Pandas vs PySpark** (4 farklı gerçek veri ölçeğinde işlem süresi ve bellek kullanımı).
   * **CSV vs Parquet vs ORC** (disk boyutu, yazma süresi, tam okuma ve Column Pruning + Predicate Pushdown sorgu süresi).
   * **Partition Pruning** (tek yıl okuma vs 31 yıl) ve **`cache()` öncesi/sonrası** süre ölçümü.

---

## Google Colab'da Tek Tıkla Çalıştırma Rehberi

1. **`03_spark_aggregation.ipynb`** dosyasını [Google Colab](https://colab.research.google.com/)'a yükle (veya GitHub üzerinden aç).
2. Notebook'un **0. Kurulum ve Veri Yolu** hücresinde temiz veriyi 3 yoldan biriyle otomatik bağlayabilirsin:
   * **Yöntem A (Önerilen — Google Drive Kısayolu):** Öğrenci 2'nin paylaştığı temiz veri klasörünü ([Drive Linki](https://drive.google.com/drive/folders/1VM-SRVtqG3g6j83D6RXRvurhcOqgSIY6?usp=sharing)) kendi Google Drive'ına *"Drive'ıma Kısayol Ekle"* ile ekle. Colab'da `drive.mount('/content/drive')` çalıştığında notebook klasörü otomatik bulur ve hız için Colab yerel diskine (`/content/local_data/`) kopyalar.
   * **Yöntem B (Otomatik `gdown` İndirmesi):** Drive klasörünü bağlamak istemezsen `OTOMATIK_GDOWN_INDIR = True` bırakarak doğrudan Colab içine indirtebilirsin.
   * **Yöntem C (Yerel Bilgisayar):** Repo kökünde `data/clean/weather_clean/` mevcutsa Windows/Linux ayrımı olmaksızın (`glob` + `basePath`) doğrudan okunur.
3. Üst menüden **Çalışma Zamanı → Tümünü Çalıştır (Run All)** seçeneğine bas.
4. Çalışma sonunda tüm özet CSV'ler, PNG grafikler ve `spark_analiz_raporu.md` otomatik üretilir.

---

## Öğrenci 4 ve Öğrenci 5 İçin Çıktı Sözlüğü (`data/aggregated/`)

Öğrenci 4 (Makine Öğrenmesi) ve Öğrenci 5 (Dashboard & Benchmark), ağır 24 milyon satırı her seferinde baştan gruplamak yerine aşağıdaki hazır Parquet/CSV dosyalarını doğrudan kullanabilir:

| Dosya (`data/aggregated/` ve `ciktilar/`) | Satır Seviyesi | Ana Kolonlar | Kim Kullanır? |
| :--- | :--- | :--- | :--- |
| `bolge_yillik_ozet.parquet` (`ciktilar/bolge_yillik_trend.csv`) | `yil` × `bolge` | `ort_temp_tum`, `ort_temp_olculen`, `ort_tmin_olculen`, `ort_tmax_olculen`, `toplam_prcp_olculen`, `ort_prcp_olculen`, `aktif_istasyon`, `a_sinifi_istasyon`, `a_sinifi_ort_temp` | Öğrenci 4 & 5 |
| `bolge_aylik_mevsimsellik.parquet` (`ciktilar/bolge_aylik_mevsimsellik.csv`) | `bolge` × `ay` | `ay`, `mevsim`, `ort_temp_1995_2004`, `ort_temp_2015_2025`, `sicaklik_farki_c`, `ort_prcp_gunluk`, `gecerli_istasyon_ay` | Öğrenci 5 |
| `istasyon_ozet.parquet` (`ciktilar/istasyon_ozet.csv`) | `station` (3.536 istasyon) | `station_name`, `country`, `bolge`, `latitude`, `longitude`, `elevation`, `ort_temp`, `en_yuksek_tmax`, `en_dusuk_tmin`, `isinma_egimi_10yil_c`, `kalite_sinifi`, `gun_kapsam_yuzde` | Öğrenci 4 & 5 |
| `iklim_anomalisi_yillik.parquet` (`ciktilar/iklim_anomalisi_yillik.csv`) | `yil` × `bolge` | `ort_anomali_c`, `hareketli_5yil_anomali_c`, `onceki_yil_farki_c` | Öğrenci 5 |
| `ekstrem_olaylar_yillik.parquet` (`ciktilar/ekstrem_olaylar_yillik.csv`) | `yil` × `bolge` | `asiri_sicak_gun_35c`, `don_gunu_0c`, `siddetli_yagis_30mm`, `cok_siddetli_yagis_50mm`, `istasyon_basi_sicak_35c`, `istasyon_basi_don_0c`, `istasyon_basi_yagis_30mm` | Öğrenci 4 & 5 |
| `ciktilar/performans_benchmark.csv` | Deney senaryosu | `deney_turu`, `olcek_satir`, `arac_veya_format`, `sure_sn`, `boyut_veya_ram_mb`, `notlar` | Öğrenci 5 |

---

## Klasördeki Dosyalar

| Dosya | Açıklama |
| :--- | :--- |
| `03_spark_aggregation.ipynb` | Ana PySpark ETL, aggregation, Window, Broadcast Join, Spark SQL ve benchmark notebook'u |
| `README.md` | Kullanım rehberi ve Öğrenci 4–5 veri sözlüğü |
| `spark_analiz_raporu.md` | Notebook çalıştırıldığında gerçek sonuçlarla dolan teknik analiz raporu |
| `requirements.txt` | Gerekli Python ve PySpark paketleri |
| `ciktilar/*.csv` | GitHub üzerinden doğrudan görüntülenebilen özet tablolar |
| `ciktilar/grafikler/*.png` | Bölgesel trend, anomali, ekstrem olay ve Spark performans grafikleri |
