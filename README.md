# Lastik Fabrikası Büyük Veri Analizi

PySpark ile 5 milyon satırlık sensör verisini analiz ederek normalden sıcak çalışan makineyi bulan küçük bir büyük veri projesi.

> **Not:** Veri tamamen simülasyondur, gerçek bir fabrikaya ait değildir. Makine 3'ün sıcaklığına bilerek 4 °C eklenmiştir; amaç bu sapmayı analizle ortaya çıkarmaktır.

## Amaç

Bir lastik fabrikasında 8 makineden sıcaklık ölçümü geldiğini varsayıyoruz. Cevaplanan soru: **Hangi makine normalden sıcak çalışıyor?**

Proje, büyük verinin temel kavramlarını uygulayarak öğrenmek için hazırlandı.

## Kullanılan teknolojiler

- Python
- PySpark (DataFrame API ve Spark SQL)
- Parquet
- Matplotlib
- Google Colab

## Proje adımları

1. **Veri üretimi:** 8 makine için 5 milyon sıcaklık ölçümü oluşturuldu (ortalama 170 °C, standart sapma 5 °C).
2. **Depolama:** Veri CSV ve Parquet olarak kaydedildi, dosya boyutları karşılaştırıldı.
3. **Özetleme:** `groupBy` ile makine başına ölçüm sayısı, ortalama ve en yüksek sıcaklık hesaplandı.
4. **SQL sorgusu:** Spark SQL ile 180 °C üstündeki ölçümler makine bazında sayıldı.
5. **Görselleştirme:** Makine ortalamaları sütun grafiğiyle gösterildi.

## Bulgular

| Makine | Ortalama sıcaklık (°C) | En yüksek (°C) | 180 °C üstü ölçüm |
|:---:|---:|---:|---:|
| 1 | 170,00 | 193,3 | 13.783 |
| 2 | 170,00 | 195,5 | 13.904 |
| **3** | **173,99** | **197,5** | **70.290** |
| 4 | 170,01 | 193,1 | 13.759 |
| 5 | 170,01 | 192,5 | 13.894 |
| 6 | 170,00 | 194,5 | 13.950 |
| 7 | 169,99 | 192,8 | 13.864 |
| 8 | 170,00 | 194,6 | 13.756 |

**Dosya boyutu:** Aynı veri CSV olarak 76 MB, Parquet olarak yaklaşık 27 MB yer kapladı.

## Sonuç

Makine 3, diğer makinelerden ortalama 4 °C daha sıcak çalışıyor. Ortalamadaki fark küçük görünse de 180 °C üstündeki ölçüm sayısı diğer makinelerin yaklaşık 5 katı. Yani yalnızca ortalamaya değil, sınırı aşan ölçümlere de bakmak sorunu daha belirgin hale getiriyor.

## Öğrenilen kavramlar

| Kavram | Projedeki karşılığı |
|---|---|
| Partition | Verinin parçalara bölünüp paralel işlenmesi |
| DataFrame | Verinin sütunlu tablo olarak tutulması |
| Parquet | Sütun bazlı ve sıkıştırılmış dosya formatı |
| MapReduce mantığı | `groupBy` ile önce parçalarda, sonra genelde özet alınması |
| Spark SQL | Aynı veriye SQL ile soru sorulması |

## Çalıştırma

1. `lastik-buyuk-veri.ipynb` dosyasını Google Colab'da açın.
2. Menüden **Çalışma zamanı → Tümünü çalıştır** seçeneğini kullanın.

## Hazırlayan

Mustafa Necati Ölmez · [github.com/mustafaaolmez](https://github.com/mustafaaolmez)
