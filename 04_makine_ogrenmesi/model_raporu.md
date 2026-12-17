# Makine Öğrenmesi Raporu: Ekstrem Sıcak Gün Tahmini

**Proje 11: Hava Durumu ve İklim Büyük Veri Analizi** · Öğrenci 4: Tuana Ünal (`04_makine_ogrenmesi/`)

---

## 1. Problem ve Araştırma Sorusu

> Geçmiş günlerin hava ölçümlerine bakarak, bir istasyonda **yarın aşırı sıcak bir gün** olacağını büyük veri üzerinde tahmin edebilir miyiz?

* **Aşırı sıcak gün:** Günün en yüksek sıcaklığı, istasyonun o aydaki **1995–2014 baz dönemi 90. persentilini** aşıyorsa (ETCCDI *TX90p* mantığı). Eşik istasyona göre değiştiği için her iklim kendi ölçüsüyle değerlendirilir.
* **Ek görev:** Yarının en yüksek sıcaklığının (°C) regresyonla tahmini.
* **Girdi:** Öğrenci 2'nin temiz verisi (23.983.762 satır, 3.536 istasyon, 1995–2025) ve kalite işaretleri.

## 2. Mimari

![Mimari](ciktilar/grafikler/00_mimari.png)

```
weather_clean/ (31 yıllık Parquet, 24 M satır)
   │  Spark: filtre (~tmax_tahmin, ~tmax_aykiri) + broadcast join (A sınıfı istasyonlar)
   ▼
10,7 M satır ──► percentile_approx (istasyon × ay, 1995–2014) ──► etiket (%11,4 pozitif)
   │
   ▼  Spark Window (lag / lead / rangeBetween, tek sıralama)
Özellik tablosu: 9,82 M satır × 30 özellik  (DISK_ONLY persist)
   │  zamana göre bölme: eğitim 1995–2014 · doğrulama 2015–2017 · test 2018–2020 · ek test 2021–2025
   ▼
MLlib Pipeline: Imputer (eğitim medyanı) → VectorAssembler → [StandardScaler] → LR / RF / GBT
   │  ayar seçimi %10 örnekte, son model 6,17 M satırda; eşik doğrulamada
   ▼
Değerlendirme (PR-AUC, ROC-AUC, F1, bölge/yıl) · açıklama · ölçek deneyi
```

**Ortam:** Windows 11, 12 çekirdek, 15 GB RAM, Java 21, PySpark 4.0.5 (Local Mode). Notebook Google Colab'da da çalışır.

## 3. Veri Hazırlığı

| Adım | Sonuç |
| :--- | :--- |
| Kalite filtreleri + A sınıfı istasyonlar | 23.983.762 → **10.723.113 satır**, 1.100 istasyon |
| Eşik ve etiket | 11.808 istasyon-ay eşiği · 10.062.133 gün · **%11,4 aşırı sıcak** |
| Özellik mühendisliği | **9.823.916 satır × 30 özellik** · 4 Window operatörü, 2 Sort · 13,6 sn |
| Zaman bölmesi | Eğitim 6,17 M (%9,7 pozitif) · doğrulama 1,04 M (%12,2) · test 1,02 M (%15,3) · ek test 1,60 M (%15,4) |

**Isınma bulgusu:** Aynı (1995–2014) eşikle aşırı sıcak gün oranı her bölgede **%9,5'ten 2021–2025'te %15–17'ye** çıktı, yani yaklaşık 1,6 kat arttı. Bu, Öğrenci 3'ün anomali bulgusunu gün düzeyinde doğruluyor.

## 4. Sonuçlar

### 4.1 Sınıflandırma (test 2018–2020)

| Model | PR-AUC | ROC-AUC | Precision | Recall | F1 | Eğitim (6,17 M) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| B0 Rastgele | 0,153 | 0,500 | – | – | – | – |
| B1 Kalıcılık (yarın = bugün) | 0,465 | 0,738 | 0,555 | 0,556 | 0,555 | – |
| B2 Eşiğe yakınlık | 0,559 | 0,876 | 0,513 | 0,651 | 0,574 | – |
| Logistic Regression | 0,579 | 0,884 | 0,518 | 0,675 | 0,586 | 12 sn |
| Random Forest | 0,620 | 0,890 | 0,573 | 0,622 | 0,596 | 168 sn |
| **GBT** | **0,632** | **0,895** | **0,578** | **0,632** | **0,604** | 155 sn |

* **Ek test (2021–2025):** GBT PR-AUC **0,633**. Pozitif oran arttığı ve veri kaynağı değiştiği halde model bozulmadı.
* **Bölgeler (GBT, AP):** Türkiye 0,60 · Akdeniz 0,53 · Balkanlar 0,60 · Orta Avrupa 0,65 · Kuzey Avrupa 0,64.

### 4.2 Regresyon: yarının `tmax` değeri (test)

| Model | MAE (°C) | RMSE (°C) | R² |
| :--- | ---: | ---: | ---: |
| Kalıcılık | 2,26 | 3,02 | 0,891 |
| Linear Regression | 2,12 | 2,75 | 0,910 |
| **GBT Regressor** | **2,03** | **2,65** | **0,917** |

### 4.3 Büyük Veri Deneyi

**Ölçek (Spark MLlib GBT, aynı test kümesi) ve scikit-learn karşılaştırması**

| Eğitim satırı | Spark süre | Spark PR-AUC | scikit-learn süre | scikit-learn AP |
| ---: | ---: | ---: | ---: | ---: |
| 100 bin | 40 sn | 0,601 | 5 sn | 0,618 |
| 1 milyon | 53 sn | 0,628 | 3 sn | 0,625 |
| 5 milyon | 127 sn | 0,630 | çalıştırılmadı* | – |
| 6,17 milyon (tam) | 144 sn | 0,632 | çalıştırılmadı* | – |

\* Spark oturumu açıkken veriyi pandas'a çekmenin tahmini bellek ihtiyacı (~3,7 / ~4,5 GB) boş RAM'in %60'ını aştığı için güvenlik eşiğiyle atlandı.

* **Süre:** Veri 62 kat büyüdü, Spark'ın süresi yalnızca 3,6 kat arttı. Küçük veride sürenin çoğu Spark'ın sabit maliyeti (iş planlama, görev başlatma).
* **Başarı:** 1 milyon satırdan sonra doygunluk var (0,628 → 0,632). Daha fazla veriden yararlanmak için daha zengin özellikler gerekir.
* **Spark vs scikit-learn:** Belleğe sığan veride scikit-learn ~18 kat hızlı ve başarı benzer. Spark'ın değeri, belleği aşan veriyi işleyebilmesi ve yatay ölçeklenebilmesi.

**Önbellek (1 M satır)**

| Model | Önbelleksiz | Önbellekli (`persist`) |
| :--- | ---: | ---: |
| Logistic Regression | 10,1 sn | 4,5 sn (2,2 kat hızlı) |
| GBT | 58,2 sn | 53,5 sn (%8) |

LR her iterasyonda veriyi baştan okuduğu için önbellekten çok kazanıyor. GBT ise girdiyi kendi içinde zaten önbelleğe aldığı için az kazanıyor.

## 5. Neden Böyle Sonuç Verdi?

1. **Basit kurallar güçlü.** Sıcak hava dalgaları birkaç gün sürüyor (kalıcılık), ve "bugün eşiğe ne kadar yakın" bilgisi tek başına PR-AUC 0,56 veriyor. GBT kararlarının %62'si yine bu özellikten (`fark_esik_yarin`) geliyor.
2. **ML'nin kazancı etkileşimlerden geliyor.** Mevsim, enlem, basınç ve nem tek başına hedefle ilişkisiz. Ama ağaç modellerinde birlikte kullanıldıklarında PR-AUC'yi 0,559'dan 0,632'ye çıkarıyorlar. Doğrusal LR bu etkileşimleri yakalayamadığı için ağaçların gerisinde kaldı.
3. **Zayıf nokta dalganın başlangıcı ve bitişi.** GBT dalganın ilk gününün yalnızca %25'ini yakalıyor (kalıcılık %0). Bitiş günlerinin %72'sinde ise yanlış alarm veriyor. Bu geçişler atmosferik dolaşımla ilgili ve tek istasyonun geçmişinde görünmüyor.
4. **Göreli özellikler zamana dayanıklı.** Özellikler eşiğe göreli tanımlandığı için iklim ısınırken başarı korunuyor. Regresyonda ise mutlak sıcaklık tahmin edildiğinden modeller sonraki yılları ~0,2 °C serin tahmin ediyor.
5. **Accuracy yanıltıcı.** Her güne "normal" diyen bir model %84,7 accuracy alır. Bu yüzden ana ölçüt PR-AUC.

## 6. Büyük Veri ve Mühendislik Dersleri

* **Broadcast join:** Küçük istasyon ve eşik tabloları, büyük tabloyu karıştırmadan (shuffle yok) birleştirildi.
* **Tek sıralamalı window:** Tüm lag, lead ve pencere hesapları aynı `partitionBy + orderBy` tanımını kullandı. 4 Window operatörü için yalnızca 2 Sort yapıldı.
* **Takvim kontrollü lag:** Eksik günlerde `lag(1)` "dün" anlamına gelmediği için tarih farkı kontrol edildi.
* **Veri sızıntısı önlendi:** Eşikler ve `Imputer` medyanları yalnızca eğitim döneminden hesaplandı. Model ve eşik seçimi doğrulamada yapıldı. Test kümesi yalnızca bir kez kullanıldı.
* **Bellek:** Random Forest önce `OutOfMemoryError` verdi. Ağaç istatistikleri Spark'ın önbellek belleği dışında tutuluyor. Çözüm: `DISK_ONLY` ara tablolar, `spark.memory.fraction=0.4`, `maxMemoryInMB=128`.

## 7. Sınırlamalar ve Geliştirme Önerileri

* Model **tek istasyon** bilgisi kullanıyor. Komşu istasyonlar, basınç alanları ya da sayısal hava tahmini çıktıları eklenirse dalganın başlangıcı daha iyi yakalanabilir.
* A sınıfı istasyonlar Orta Avrupa ağırlıklı (%63). Türkiye'de yalnızca 28 istasyon var.
* Ayar araması küçük tutuldu (aile başına 2 ayar, %10 örnek). Daha geniş arama ve olasılık kalibrasyonu (ör. isotonic) denenebilir.
* Windows'ta Spark Parquet yazamadığı (winutils) için ara sonuçlar pandas/pyarrow ile kaydedildi. Colab veya Linux'ta doğrudan Spark ile yazılabilir.

## 8. Çıktılar

| Dosya | İçerik |
| :--- | :--- |
| `04_makine_ogrenmesi.ipynb` | Tüm adımlar (çalıştırılmış, çıktılarıyla) |
| `ciktilar/*.csv` | Adım adım sonuç tabloları (03_ … 12_) |
| `ciktilar/grafikler/*.png` | Adım adım grafikler (03_ … 12_) |
