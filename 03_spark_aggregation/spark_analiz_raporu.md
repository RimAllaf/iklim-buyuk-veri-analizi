# Spark Aggregation ve İklim Analizi Raporu

**Proje 11: Hava Durumu ve İklim Büyük Veri Analizi** · Öğrenci 3: Esra Sağdıç (`03_spark_aggregation/`)

---

## 1. Veri Seti ve İşleme Özeti
* **Okunan Satır Sayısı:** 23,983,762 satır · 3,536 istasyon · 1995–2025 (31 yıl)
* **Motor:** Apache Spark 4.0.5 (PySpark DataFrame API, Window Functions, Broadcast Join, Spark SQL)
* **Önemli Metodolojik Kontroller:**
  * 2021+ model/tahmin kırılmasını önlemek için trendler `~temp_tahmin` (gerçek gözlemler) üzerinden de doğrulandı.
  * İstasyon sayısı değişiminden kaynaklı yanlılığı önlemek için **A Sınıfı Uzun ve Sürekli İstasyonlar** (`kalite_sinifi = A`, `BroadcastHashJoin`) ve **1995–2014 bazlı İklim Anomalisi (ΔT)** hesaplandı.
  * Aylık mevsimsellik ortalamalarında WMO standardına göre ayda en az 20 gün ölçümü bulunan istasyon-ayları kullanıldı.
  * Ekstrem olaylarda `~*_aykiri` filtresi uygulanarak istasyon başına normalize edildi.

---

## 2. Bölge Bazlı Genel Özet
| bolge        |   satir_sayisi |   istasyon_sayisi |   ort_temp_tum |   ort_temp_olculen |   ort_temp_saf_gozlem |   ort_tmin_olculen |   ort_tmax_olculen |   ort_prcp_olculen |   ort_rhum |   ort_wspd |   ort_tsun_dk |
|:-------------|---------------:|------------------:|---------------:|-------------------:|----------------------:|-------------------:|-------------------:|-------------------:|-----------:|-----------:|--------------:|
| Akdeniz      |        3177053 |               497 |          16.82 |              16.82 |                 16.83 |              12.12 |              21.6  |               1.83 |      69.51 |      12.2  |         389.1 |
| Balkanlar    |        1264437 |               262 |          10.96 |              10.85 |                 10.86 |               6.21 |              16.25 |               2.19 |      74.05 |       9.41 |         339   |
| Kuzey_Avrupa |        4612713 |               753 |           6.54 |               6.44 |                  6.44 |               3.02 |               9.58 |               2.18 |      80.32 |      16.46 |         188.8 |
| Orta_Avrupa  |       14242393 |              1921 |          10.11 |              10.11 |                 10.12 |               5.94 |              14.43 |               2.18 |      78.06 |      13.42 |         281.1 |
| Turkiye      |         687166 |               103 |          14.8  |              14.74 |                 14.75 |               9.03 |              20.4  |               1.96 |      64.29 |      10.55 |         nan   |

---

## 3. Aylık Sıcaklık Artışı Özeti (Türkiye: 2015–2025 vs 1995–2004)
|   ay | mevsim   |   ort_temp_1995_2004 |   ort_temp_2015_2025 |   sicaklik_farki_c |   ort_prcp_gunluk |
|-----:|:---------|---------------------:|---------------------:|-------------------:|------------------:|
|    1 | Kis      |                 3.28 |                 4.26 |               0.98 |              3.08 |
|    2 | Kis      |                 4.15 |                 5.72 |               1.57 |              2.59 |
|    3 | Ilkbahar |                 7.32 |                 8.98 |               1.66 |              2.39 |
|    4 | Ilkbahar |                11.74 |                13.55 |               1.81 |              2.03 |
|    5 | Ilkbahar |                17.16 |                17.99 |               0.83 |              1.86 |
|    6 | Yaz      |                21.74 |                22.86 |               1.12 |              1.45 |
|    7 | Yaz      |                25.21 |                26.29 |               1.08 |              0.74 |
|    8 | Yaz      |                24.75 |                26.58 |               1.83 |              0.68 |
|    9 | Sonbahar |                20.33 |                22.46 |               2.13 |              1.33 |
|   10 | Sonbahar |                15.23 |                16.5  |               1.27 |              2.04 |
|   11 | Sonbahar |                 9.31 |                10.92 |               1.61 |              2.27 |
|   12 | Kis      |                 4.7  |                 6.33 |               1.63 |              3.02 |

---

## 4. Big Data Performans Deneyleri (Ölçülen Gerçek Sonuçlar)
| deney_turu          |   olcek_satir | arac_veya_format             |   sure_sn |   boyut_veya_ram_mb | notlar                                          |
|:--------------------|--------------:|:-----------------------------|----------:|--------------------:|:------------------------------------------------|
| olcek_karsilastirma |        100000 | PySpark                      |     0.566 |                0.49 | Okuma + filtre + groupBy(bolge, yil)            |
| olcek_karsilastirma |        100000 | Pandas                       |     0.298 |               18.31 | Okuma + filtre + groupby(bolge, yil)            |
| olcek_karsilastirma |       1000000 | PySpark                      |     0.723 |                7.75 | Okuma + filtre + groupBy(bolge, yil)            |
| olcek_karsilastirma |       1000000 | Pandas                       |     2.031 |              181.48 | Okuma + filtre + groupby(bolge, yil)            |
| olcek_karsilastirma |       5000000 | PySpark                      |     2.177 |               41.69 | Okuma + filtre + groupBy(bolge, yil)            |
| olcek_karsilastirma |       5000000 | Pandas                       |     6.224 |              907.93 | Okuma + filtre + groupby(bolge, yil)            |
| olcek_karsilastirma |      23983762 | PySpark                      |     5.075 |              188.64 | Okuma + filtre + groupBy(bolge, yil)            |
| olcek_karsilastirma |      23983762 | Pandas                       |   nan     |              nan    | Tek makine RAM sınırı (boş RAM: 4.2 GB)         |
| format_boyut_yazma  |       1000000 | CSV                          |     7.265 |               54.35 | Disk boyutu ve yazma süresi                     |
| format_tam_sorgu    |       1000000 | CSV                          |     3.586 |               54.35 | Tam tarama groupBy(bolge)                       |
| format_secili_sorgu |       1000000 | CSV                          |     1.835 |               54.35 | Column Pruning + Predicate Pushdown (adet=1069) |
| format_boyut_yazma  |       1000000 | Parquet (Snappy)             |     2.049 |                7.7  | Disk boyutu ve yazma süresi                     |
| format_tam_sorgu    |       1000000 | Parquet (Snappy)             |     0.724 |                7.7  | Tam tarama groupBy(bolge)                       |
| format_secili_sorgu |       1000000 | Parquet (Snappy)             |     0.522 |                7.7  | Column Pruning + Predicate Pushdown (adet=1069) |
| format_boyut_yazma  |       1000000 | ORC (Snappy)                 |     7.937 |               14.4  | Disk boyutu ve yazma süresi                     |
| format_tam_sorgu    |       1000000 | ORC (Snappy)                 |     1.256 |               14.4  | Tam tarama groupBy(bolge)                       |
| format_secili_sorgu |       1000000 | ORC (Snappy)                 |     0.544 |               14.4  | Column Pruning + Predicate Pushdown (adet=1069) |
| partition_pruning   |      23983762 | Tek Yıl (yil=2020 Partition) |     0.915 |              nan    | Yalnızca yil=2020 klasörü okundu                |
| partition_pruning   |      23983762 | Tüm 31 Yıl (1995-2025)       |     3.213 |              nan    | Tüm 31 klasör tarandı                           |
| cache_etkisi        |       5000000 | Cache Yok (2 Sorgu)          |     1.639 |              nan    | Her sorgu diskten tekrar okudu                  |
| cache_etkisi        |       5000000 | Cache İlk Sorgu (Isıtma)     |    17.238 |              nan    | Okuma + belleğe yazma                           |
| cache_etkisi        |       5000000 | Cache İkinci Sorgu (RAM)     |     1.329 |              nan    | Disk I/O olmadan bellekten okuma                |
| rdd_vs_dataframe    |        729288 | DataFrame API                |     0.686 |              nan    | Catalyst Optimizer + Tungsten                   |
| rdd_vs_dataframe    |        729288 | RDD (reduceByKey)            |     7.189 |              nan    | Python SerDe maliyeti                           |

### Temel İklim Bulguları ve Metodolojik Yorumlar
1. **Türkiye'de Net Isınma ve Ekstrem Artışı:** Türkiye genelinde ortalama sıcaklık **1995–2004 (13,88 °C)** → **2005–2014 (14,56 °C)** → **2015–2025 (15,31 °C)** şeklinde istikrarlı biçimde yükselmiştir (**+1,43 °C**). 12 ayın tamamında ısınma görülmüş; en yüksek artış **Eylül (+2,13 °C)**, **Ağustos (+1,83 °C)** ve **Nisan (+1,81 °C)** aylarında ölçülmüştür. İstasyon başına düşen aşırı sıcak gün sayısı (`Tmax ≥ 35 °C`, `~tmax_aykiri`) 1995'te **9,61 gün/istasyon** iken 2024'te **24,84** ve 2025'te **28,02 gün/istasyon** düzeyine çıkmıştır.
2. **İstasyon Kompozisyonu Yanılgısı (Simpson Paradoksu) ve Window Anomalisinin Önemi:** Dönem farkı tablosunda Kuzey Avrupa'da basit ortalama düşmüş görünse de bunun nedeni 2005 sonrasında veri setine yeni eklenen yüksek enlem / soğuk istasyonlardır. Her istasyonu kendi 1995–2014 bazıyla kıyaslayan **Window Function İklim Anomalisi (ΔT)** ve **A Sınıfı (`kalite_sinifi = A`) Broadcast Join** analizi, Kuzey Avrupa dâhil **5 bölgenin tamamında (+0,7 °C ile +1,35 °C arası) gerçek ısınma** olduğunu ortaya koymuştur.
3. **Aykırı Değer İşaretinin Etkisi:** `~tmax_aykiri` filtresi uygulandığında `35 °C+` gün sayısı `208.607`'den `207.238`'e inmiş, böylece `1.369` şüpheli ölçüm ekstrem istatistiklerinden ayrıştırılmıştır.

### Mimari ve Performans Yorumları ("Neden Böyle Çıktı?")
1. **Pandas vs PySpark (Ölçeklenme Kırılma Noktası):** Küçük ölçekte (**100K satır**) Pandas (`0,30 sn`), Spark'ın görev planlama ve JVM başlangıç maliyeti nedeniyle daha hızlıdır. Ancak **1M satırda (`0,72 sn` vs `2,03 sn`)** ve **5M satırda (`2,18 sn` vs `6,22 sn`)** PySpark yaklaşık **2,8–2,9 kat** öne geçer. Tam veri setinde (**23.983.762 satır**) PySpark işlemi **5,08 saniyede** tamamlarken, Pandas Colab'ın tek makine bellek sınırı (`4,2 GB` boş RAM kaldığı için güvenlik kontrolü devrede) nedeniyle ölçeklenemez.
2. **CSV vs Parquet vs ORC (1M Satır):** Parquet (Snappy) diskte CSV'ye göre **7,1 kat daha az yer** kaplar (`7,70 MB` vs `54,35 MB`), tam taramada **5,0 kat** (`0,72 sn` vs `3,59 sn`) ve seçici sorguda (**Column Pruning + Predicate Pushdown**) **3,5 kat** (`0,52 sn` vs `1,83 sn`) daha hızlıdır.
3. **RDD vs DataFrame & Catalyst Optimizer:** `explain()` planları DataFrame API ile Spark SQL'in Catalyst Optimizer tarafından birebir aynı fiziksel plana indirgendiğini doğrular. 2020 yılı (`729.288` satır) üzerinde DataFrame API (`0,69 sn`), Python SerDe maliyeti taşıyan RDD'den (`7,19 sn`) **10,5 kat daha hızlıdır**.
4. **Partition Pruning & `persist()` Maliyeti:** Hive `yil=YYYY` bölümlemesi tek yıl sorgusunu (`0,92 sn`) tüm 31 yıl taramasına (`3,21 sn`) göre **3,5 kat** hızlandırır. Buna karşılık 5M satırda `persist(MEMORY_AND_DISK)` ilk sorguyu `17,24 sn`'ye çıkarmıştır; çünkü Parquet doğrudan yalnızca 2 sütunu okuyabiliyorken `persist()` 9 sütunun tamamını belleğe açar. Dolayısıyla önbellekleme yalnızca aynı DataFrame üzerinde çok sayıda iteratif işlem (ör. ML eğitimi) yapılacaksa avantajlıdır.

---

## 5. Üretilen Grafikler
* ![Bölgesel Sıcaklık Trendi](ciktilar/grafikler/01_bolgesel_sicaklik_trendi.png)
* ![İklim Anomalisi](ciktilar/grafikler/02_iklim_anomalisi_trendi.png)
* ![Aylık Mevsimsellik Kayması](ciktilar/grafikler/03_aylik_mevsimsellik_kaymasi.png)
* ![Ekstrem Olaylar](ciktilar/grafikler/04_ekstrem_olaylar_trendi.png)
* ![Pandas vs PySpark](ciktilar/grafikler/05_olcek_performans_pandas_vs_spark.png)
* ![Format ve Optimizasyon](ciktilar/grafikler/06_format_ve_optimizasyon_benchmark.png)
