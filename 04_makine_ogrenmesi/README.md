# 04 - Makine Öğrenmesi: Ekstrem Sıcak Gün Tahmini (Spark MLlib)

**Öğrenci 4:** Tuana Ünal  
**Girdi:** `data/clean/weather_clean/` (Öğrenci 2, 23.983.762 satır) ve `data/clean/stations_metadata_temiz.csv`  
**Durum:** ✅ Tamamlandı. Her adım ayrı bir commit olarak eklendi.  
**Rapor:** [`model_raporu.md`](model_raporu.md) · **Notebook:** [`04_makine_ogrenmesi.ipynb`](04_makine_ogrenmesi.ipynb)

### Özet sonuç
* **En iyi model GBT:** Test (2018–2020) PR-AUC **0,632**. En güçlü basit kural 0,559, rastgele tahmin 0,153.
* **Yakalanan aşırı sıcak gün:** %63. Uyarıların %58'i doğru.
* **Zamana dayanıklı:** 2021–2025'te PR-AUC 0,633. Aynı eşikle aşırı sıcak gün oranı %9,5'ten %15–17'ye çıkmasına rağmen başarı düşmedi.
* **Regresyon:** Yarının en yüksek sıcaklığı ±2,0 °C hatayla tahmin ediliyor (R² 0,917).
* **Ölçek:** Spark GBT 6,17 milyon satırda 144 sn sürdü. Başarı 1 milyon satırdan sonra doyuyor.

## Araştırma Sorusu
> Geçmiş günlerin hava ölçümlerine bakarak, bir istasyonda **yarın aşırı sıcak bir gün** olacağını büyük veri üzerinde tahmin edebilir miyiz?

**Aşırı sıcak gün (etiket = 1):** Yarının en yüksek sıcaklığı (`tmax`), o istasyonun o aydaki **1995–2014 baz dönemi 90. persentilini** aşıyorsa. Sabit bir eşik (ör. 35 °C) yerine istasyona göre değişen eşik kullanılır. Böylece Norveç'teki ve Türkiye'deki istasyonlar kendi iklimlerine göre değerlendirilir.

Ek olarak yarının `tmax` değeri için bir **regresyon** modeli kurulur.

## Yol Haritası
| Adım | İçerik | Durum |
| :--- | :--- | :---: |
| 1 | Ortam kurulumu, klasör iskeleti | ✅ |
| 2 | Temiz verinin yüklenmesi (Colab / Drive / yerel) | ✅ |
| 3 | Kaliteli veri seçimi (`~tmax_tahmin`, `~tmax_aykiri`, A sınıfı istasyonlar) | ✅ |
| 4 | Etiket: istasyon-ay bazlı 90. persentil eşiği | ✅ |
| 5 | Özellik mühendisliği (Spark Window: lag, hareketli ortalama, mevsim) | ✅ |
| 6 | Zamana göre bölme (eğitim 1995–2014 · doğrulama 2015–2017 · test 2018–2020 · ek test 2021–2025) | ✅ |
| 7 | Basit karşılaştırma modeli (baseline) | ✅ |
| 8 | MLlib modelleri: Logistic Regression, Random Forest, GBT | ✅ |
| 9 | Ek regresyon modeli: yarının `tmax` tahmini | ✅ |
| 10 | Değerlendirme: PR-AUC, ROC-AUC, F1, karışıklık matrisi, bölge/yıl kırılımı | ✅ |
| 11 | Modelin açıklanması: özellik önemi, hata analizi | ✅ |
| 12 | Büyük veri deneyi: 100K / 1M / 5M / tam veri, `cache()`, Spark vs scikit-learn | ✅ |
| 13 | Rapor (`model_raporu.md`) | ✅ |
| 14 | Teslim ve ana README güncellemesi | ✅ |

## Ortam
* **Yerel:** Windows 11, 12 çekirdek, 15 GB RAM, Java 21, Python 3.12, **PySpark 4.0.5** (Local Mode)
* **Colab:** Veri bulunamazsa notebook temiz veriyi Drive'dan otomatik indirir. Notebook yerel bilgisayarda çalıştırıldı, Colab'da denenmedi.
* **Tekrar çalıştırma:** Eğitilmiş modellerin sonuçları `data/ml/` klasöründe tutulur (GitHub'a gönderilmez). Bu klasör yoksa notebook tüm modelleri baştan eğitir; bu yüzden ilk çalıştırma uzun sürer.

```bash
pip install -r 04_makine_ogrenmesi/requirements.txt
```

## Klasördeki Dosyalar
| Dosya | Açıklama |
| :--- | :--- |
| `04_makine_ogrenmesi.ipynb` | Ana notebook: 12 bölüm, çalıştırılmış hali ve çıktılarıyla |
| `model_raporu.md` | Kısa teknik rapor: sonuçlar ve yorumları |
| `requirements.txt` | Gerekli Python paketleri |
| `ciktilar/` | Adım adım sonuç tabloları (CSV) |
| `ciktilar/grafikler/` | Mimari şema ve model grafikleri (PNG) |

## Mimari
![Mimari](ciktilar/grafikler/00_mimari.png)

## Adım Adım Sonuçlar

### Adım 2 · Veri yükleme
* 31 yıllık Parquet dosyası Spark ile okundu: **23.983.762 satır · 52 kolon · 3.536 istasyon** (Öğrenci 2'nin raporuyla birebir aynı).
* Tüm verinin okunup sayılması yerel Spark'ta **3,5 saniye** sürdü (12 çekirdek, 8 GB driver belleği).

### Adım 3 · Kaliteli veri seçimi
| Filtre | Kalan satır | Kalan % |
| :--- | ---: | ---: |
| Ham temiz veri | 23.983.762 | 100,0 |
| `tmax` dolu | 19.888.276 | 82,9 |
| Gerçek ölçüm (`~tmax_tahmin`) | 16.696.497 | 69,6 |
| Aykırı değil (`~tmax_aykiri`) | 16.691.443 | 69,6 |
| A sınıfı istasyon (broadcast join) | **10.723.113** | **44,7** |

* Modelde **1.100 istasyon** kaldı: Orta Avrupa 693, Kuzey Avrupa 182, Akdeniz 164, Balkanlar 33, Türkiye 28.
* Fiziksel planda `BroadcastHashJoin` doğrulandı.
* Tablolar: `ciktilar/03_filtre_ozeti.csv`, `ciktilar/03_bolge_filtre.csv` · Grafik: `ciktilar/grafikler/03_filtre_hunisi.png`

![Filtre hunisi](ciktilar/grafikler/03_filtre_hunisi.png)

### Adım 4 · Etiket (istasyon-ay bazlı 90. persentil)
* **11.808 istasyon-ay eşiği** hesaplandı (1.022 istasyon, yalnızca 1995–2014 verisinden; Spark'ta `percentile_approx`, 2,8 sn).
* Etiketli veri: **10.062.133 gün**, bunların **1.150.920'si (%11,4) aşırı sıcak gün**. Sınıflar dengesiz olduğu için PR-AUC, recall ve F1 kullanılacak.
* **Isınma bulgusu:** Aynı eşikle aşırı sıcak gün oranı her bölgede artıyor.

| Bölge | 1995–2014 (baz) | 2015–2020 | 2021–2025 |
| :--- | ---: | ---: | ---: |
| Türkiye | %9,5 | %11,2 | %15,2 |
| Akdeniz | %9,5 | %12,8 | %16,7 |
| Balkanlar | %9,5 | %13,5 | %16,9 |
| Orta Avrupa | %9,7 | %14,5 | %15,2 |
| Kuzey Avrupa | %9,6 | %12,0 | %15,0 |

* Tablolar: `ciktilar/04_istasyon_ay_esikleri.csv`, `ciktilar/04_sinif_dagilimi_yil_bolge.csv`, `ciktilar/04_sinif_dagilimi_donem.csv`

![Sınıf dağılımı](ciktilar/grafikler/04_sinif_dagilimi_yillik.png)

### Adım 5 · Özellik mühendisliği (Spark Window)
* **9.823.916 satır × 30 özellik.** Hedef: yarının etiketi (`lead`). Özellikler yalnızca bugün ve öncesine ait.
* **Takvim kontrolü:** `lag`/`lead` sonucu yalnızca tarih farkı tam *k* gün ise kullanılır. Hareketli ortalamalar `rangeBetween` ile takvim günü aralığına göre hesaplanır.
* **Spark planı:** 4 `Window` operatörü, yalnızca 2 `Sort` (aynı partition ve sıralama paylaşılıyor). Süre 13,6 sn.
* **En güçlü özellikler** (hedefle korelasyon): `ekstrem_0` +0,45 (sıcak hava dalgası kalıcılığı), `fark_esik_yarin` +0,42, `fark_ort30` +0,32, `ekstrem_say7` +0,30. Nem ve yağış negatif yönde.
* Basınç (%41), rüzgâr (%33) ve yağış (%23) kolonlarında eksik değer var. 8. adımda eğitim verisinin medyanı ile doldurulacak.
* Tablo: `ciktilar/05_ozellik_ozeti.csv`

![Özellik korelasyonu](ciktilar/grafikler/05_ozellik_korelasyon.png)

### Adım 6 · Zamana göre bölme
| Küme | Yıllar | Satır | Pozitif oran |
| :--- | :--- | ---: | ---: |
| Eğitim | 1995–2014 | 6.169.442 | %9,65 |
| Doğrulama | 2015–2017 | 1.039.603 | %12,19 |
| Test | 2018–2020 | 1.016.639 | %15,32 |
| Ek test | 2021–2025 | 1.598.232 | %15,42 |

* **Rastgele bölme yapılmadı.** Komşu günlerin özellikleri neredeyse aynı olduğu için rastgele bölmede test verisinden bilgi sızar ve başarı olduğundan yüksek çıkar.
* Pozitif oran zamanla artıyor (*prior shift*). Karar eşiği doğrulama kümesinde seçilecek, ana ölçüt eşikten bağımsız PR-AUC olacak.
* Tablolar: `ciktilar/06_zaman_bolmesi.csv`, `ciktilar/06_bolge_kume.csv`

![Zaman bölmesi](ciktilar/grafikler/06_zaman_bolmesi.png)

### Adım 7 · Baseline (test kümesi 2018–2020)
| Baseline | Kural | PR-AUC | ROC-AUC | F1 |
| :--- | :--- | ---: | ---: | ---: |
| B0 Rastgele | Bilgi kullanmaz | 0,153 | 0,500 | – |
| B1 Kalıcılık | Yarın = bugün | 0,465 | 0,738 | 0,555 |
| B2 Eşiğe yakınlık | `tmax_0 − esik_yarin ≥ −0,5 °C` (eşik doğrulamada seçildi) | **0,559** | **0,876** | **0,574** |

* **Accuracy yanıltıcı:** Her güne "normal" diyen kural bile test kümesinde %84,7 accuracy alır. Ana ölçüt bu yüzden PR-AUC.
* **ML modellerinin geçmesi gereken çıta:** PR-AUC > 0,56 ve F1 > 0,57.
* Ortak değerlendirme fonksiyonu (`degerlendir`): Spark `BinaryClassificationEvaluator` + dağıtık karışıklık matrisi. Karar eşiği yalnızca doğrulama kümesinde seçiliyor (`esik_sec`).
* Tablo: `ciktilar/07_baseline_sonuclari.csv`

![Baseline](ciktilar/grafikler/07_baseline.png)

### Adım 8 · MLlib modelleri
Pipeline: `Imputer` (medyan, yalnızca eğitimde öğrenilir) → `VectorAssembler` → [`StandardScaler`, yalnızca LR] → model. Pozitif sınıfa 9,4 kat ağırlık (`weightCol`). Ayarlar eğitimin %10 örneğinde seçildi, son modeller **6,17 M satırın tamamında** eğitildi.

| Model (test 2018–2020) | PR-AUC | ROC-AUC | Precision | Recall | F1 | Eğitim süresi |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| B2 Eşiğe yakınlık (çıta) | 0,559 | 0,876 | 0,513 | 0,651 | 0,574 | – |
| Logistic Regression | 0,579 | 0,884 | 0,518 | 0,675 | 0,586 | 12 sn |
| Random Forest (40 ağaç, derinlik 12) | 0,620 | 0,890 | 0,573 | 0,622 | 0,596 | 168 sn |
| **GBT (50 iterasyon, derinlik 7)** | **0,632** | **0,895** | **0,578** | **0,632** | **0,604** | 155 sn |

* **En iyi model GBT:** PR-AUC'de çıtaya göre +0,073. Ek testte (2021–2025) de PR-AUC 0,633, yani iklim ısınırken model bozulmuyor.
* **Bellek:** Random Forest önce `OutOfMemoryError` verdi. Çözüm: ara tablolar `DISK_ONLY`, `spark.memory.fraction=0.4`, `maxMemoryInMB=128`.
* **Önbellek:** Eğitim sonuçları `data/ml/adim8/` klasöründe (GitHub'a gönderilmez). Sıfırdan eğitmek için `YENIDEN_EGIT = True`.
* Tablolar: `ciktilar/08_model_sonuclari.csv`, `ciktilar/08_egitim_sureleri.csv`

![Model karşılaştırma](ciktilar/grafikler/08_model_karsilastirma.png)
![Eğitim süreleri](ciktilar/grafikler/08_egitim_sureleri.png)

### Adım 9 · Regresyon: yarının `tmax` değeri
| Model (test 2018–2020) | MAE (°C) | RMSE (°C) | R² | Ortalama sapma (°C) |
| :--- | ---: | ---: | ---: | ---: |
| R0 Kalıcılık | 2,26 | 3,02 | 0,891 | +0,00 |
| R1 Linear Regression | 2,12 | 2,75 | 0,910 | −0,21 |
| **R2 GBT Regressor** | **2,03** | **2,65** | **0,917** | −0,21 |

* **GBT kalıcılığa göre daha iyi:** MAE %10, RMSE %12 azaldı. Model özellikle büyük hataları azaltıyor.
* **Sistematik sapma:** Modeller sonraki yılları 0,2 °C serin tahmin ediyor, çünkü 1995–2014 ile eğitildiler. Bu, ısınmanın regresyondaki izi.
* **Kuyruk sorunu:** R² 0,92 yüksek olmasına rağmen sınıflandırmada PR-AUC 0,63'te kalıyor. Aşırı sıcak gün dağılımın kuyruğu; ortalamayı iyi tahmin etmek kuyruğu ayırt etmeye yetmiyor.
* Tablolar: `ciktilar/09_regresyon_sonuclari.csv`, `ciktilar/09_regresyon_bolge.csv`

![Regresyon](ciktilar/grafikler/09_regresyon.png)

### Adım 10 · Ayrıntılı değerlendirme (test 2018–2020)
* **PR eğrisi:** GBT ve Random Forest her recall seviyesinde LR ve B2'nin üzerinde. GBT'nin en emin olduğu günlerde precision %80–90.
* **Karışıklık matrisi (GBT, eşik 0,80):** 155.708 aşırı sıcak günün 98.359'u yakalandı (recall %63,2). Uyarıların %57,8'i doğru. Normal günlerin %8,3'ünde yanlış alarm.
* **Bölgeler (AP):** Türkiye 0,60 · Akdeniz 0,53 · Balkanlar 0,60 · Orta Avrupa 0,65 · Kuzey Avrupa 0,64. GBT 5 bölgenin hepsinde B2'yi geçiyor. Az verili Türkiye ve Balkanlar'da da başarılı, çünkü özellikler istasyonun kendi eşiğine göreli.
* **Yıllar:** 2015–2025 arasında 11 yılın hepsinde GBT en iyi model. AP 0,56–0,67 arasında, zamanla düşüş yok.
* Tablolar: `ciktilar/10_bolge_basari.csv`, `ciktilar/10_yil_basari.csv`, `ciktilar/10_karisiklik_matrisi_gbt_test.csv`

![PR ve ROC](ciktilar/grafikler/10_pr_roc_egrileri.png)
![Karışıklık matrisi](ciktilar/grafikler/10_karisiklik_matrisi.png)
![Bölge ve yıl](ciktilar/grafikler/10_bolge_yil_basari.png)

### Adım 11 · Modelin açıklanması
* **Özellik önemi:** GBT kararlarının %62'si `fark_esik_yarin` özelliğinden geliyor. Ardından mevsim (`doy_cos`, `doy_sin`), enlem ve basınç geliyor. Bu özellikler tek başına hedefle ilişkisiz, ama etkileşim içinde değerli. ML'nin basit kurallara göre kazancı buradan geliyor.
* **Hata analizi (sıcak hava dalgasının evreleri):**

| Durum | GBT "aşırı" dedi | Kalıcılık "aşırı" dedi |
| :--- | ---: | ---: |
| İlk gün (normal → aşırı) | **%25** | %0 |
| Devam (aşırı → aşırı) | %94 | %100 |
| Bitiş (aşırı → normal, yanlış alarm) | %72 | %100 |

* **Zayıf nokta:** Dalganın başlangıcı ve bitişi. Bunlar atmosferik dolaşımdaki değişimlerden kaynaklanıyor ve tek istasyonun geçmişinde görünmüyor. Geliştirmek için mekânsal özellikler (komşu istasyonlar, hava tahmini modeli çıktıları) eklenebilir.
* **Aylar:** Recall Nisan–Ekim arasında %66–70, kışın %49–53.
* Tablolar: `ciktilar/11_ozellik_onemi.csv`, `ciktilar/11_hata_analizi_dalga.csv`, `ciktilar/11_hata_analizi_aylik.csv`

![Özellik önemi](ciktilar/grafikler/11_ozellik_onemi.png)
![Hata analizi](ciktilar/grafikler/11_hata_analizi.png)

### Adım 12 · Büyük veri deneyi: ölçek, Spark vs scikit-learn, önbellek
| Eğitim satırı | Spark GBT süre | Spark PR-AUC | scikit-learn süre | scikit-learn AP |
| ---: | ---: | ---: | ---: | ---: |
| 100 bin | 40 sn | 0,601 | 5 sn | 0,618 |
| 1 milyon | 53 sn | 0,628 | 3 sn | 0,625 |
| 5 milyon | 127 sn | 0,630 | çalıştırılmadı* | – |
| 6,17 milyon | 144 sn | 0,632 | çalıştırılmadı* | – |

\* Veriyi pandas'a çekmenin tahmini bellek ihtiyacı boş RAM'in %60'ını aştığı için güvenlik eşiğiyle atlandı.

* **Ölçek:** Veri 62 kat büyüdü, Spark'ın süresi 3,6 kat arttı. Küçük veride sürenin çoğu Spark'ın sabit maliyeti. Başarı 1 milyon satırdan sonra doyuyor.
* **Spark vs scikit-learn:** Belleğe sığan veride scikit-learn çok daha hızlı. Spark'ın değeri, belleği aşan veriyi işleyebilmesi ve yatay ölçeklenebilmesi.
* **Önbellek (1 M satır):** LR 10,1 → 4,5 sn (2,2 kat). GBT 58,2 → 53,5 sn (%8), çünkü GBT girdiyi zaten kendi içinde önbelleğe alıyor.
* Tablolar: `ciktilar/12_olcek_deneyi.csv`, `ciktilar/12_cache_deneyi.csv`

![Ölçek ve önbellek](ciktilar/grafikler/12_olcek_cache.png)
