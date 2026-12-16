# Müşteri Segmentasyonu ve Reklam Analizi

Müşteri satın alma davranışlarını RFM ve KMeans ile segmentlere ayıran, ikinci bölümde ise reklam bütçesinin kanal bazlı dağılımının satışlarla ilişkisini inceleyen iki veri bilimi projesi.

## Projeler

### RFM ve KMeans ile müşteri segmentasyonu

[rfm-musteri-segmentasyonu.ipynb](rfm-musteri-segmentasyonu.ipynb) çalışmasında ham sipariş kayıtları müşteri, ürün ve sipariş tablolarına ayrılır, SQLite üzerinde ilişkilendirilir ve temizlenir. Ardından her müşterinin son alışveriş zamanı, alışveriş sıklığı ve toplam harcaması hesaplanarak RFM özeti oluşturulur.

KMeans modeli elbow ve silhouette değerlendirmeleri sonrasında üç segmentte toplanır. Notebooktaki yorumlamaya göre bu gruplar `VIP`, `At Risk` ve `Low Spenders` olarak adlandırılır. Harcama dağılımı oldukça yoğunlaşmıştır. En yüksek harcamaya sahip müşterilerin oluşturduğu ilk `%20`lik dilim toplam gelirin yaklaşık `%63,7`sini karşılar.

### Reklam harcamalarından satış tahmini

[reklam-satis-regresyonu.ipynb](reklam-satis-regresyonu.ipynb) çalışmasında TV, radyo ve gazete reklam harcamaları kullanılarak satış değeri tahmin edilir. Doğrusal regresyonun yanında ağaç tabanlı modeller aynı test düzeniyle karşılaştırılır.

- En yüksek test skoru `R² ≈ 0,988` ile CatBoost modeline aittir. Gradient Boosting `0,984`, Random Forest `0,983`, XGBoost `0,972` ve doğrusal regresyon `0,899` seviyesindedir.
- Reklam kanallarının satış üzerindeki göreli önemi yaklaşık olarak TV için `%54,8`, radyo için `%41,4` ve gazete için `%3,8` şeklindedir. Bütçe planlamasında TV ve radyo baskın, gazete sınırlı etkilidir.

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| [rfm-musteri-segmentasyonu.ipynb](rfm-musteri-segmentasyonu.ipynb) | Tablo ayrıştırma, SQLite, veri temizleme, RFM, KMeans ve segment gelir analizi |
| [reklam-satis-regresyonu.ipynb](reklam-satis-regresyonu.ipynb) | Reklam harcaması özellikleriyle satış regresyonu ve model karşılaştırması |

## Veri Seti

| Beklenen dosya | Kullanıldığı proje |
| --- | --- |
| `PBL5recommendationdata.csv` | RFM ve KMeans ile müşteri segmentasyonu |
| `advertising.csv` | Reklam harcamalarından satış tahmini |

SQLite çalışma dosyaları notebook çalıştırıldığında yeniden üretilir ve depoya eklenmez. Veri dosyalarını depo köküne koyduktan sonra notebookları sırasıyla çalıştırabilirsiniz.

## Kurulum ve Çalıştırma

```powershell
python -m pip install pandas numpy scikit-learn matplotlib seaborn catboost xgboost yellowbrick sqlalchemy jupyter
jupyter notebook
```

Notebook içindeki ek kurulum hücreleri çalışma sırasında ihtiyaç duyulan ek paketleri belirtir.
