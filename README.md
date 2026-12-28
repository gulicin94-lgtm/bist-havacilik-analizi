# BIST Havacılık Analizi (2021–2026)

Türk Hava Yolları (THYAO), Pegasus (PGSUS), TAV Havalimanları (TAVHL) ve Çelebi (CLEBI) hisselerinin son 5 yıldaki getiri ve riskini BIST 100 endeksiyle (XU100) karşılaştıran veri analizi projesi.

**Soru:** Havacılık hisseleri piyasayı yendi mi, bunun karşılığında ne kadar risk aldı?

**Dönem:** 28.12.2021 – 28.12.2026, 1.250 ortak işlem günü

**Canlı grafik:** [Tableau Public'te fiyat performansı](https://public.tableau.com/views/BISTHavaclkAnalizi/FiyatPerformansBalang100)

## Bulgular

| | THYAO | PGSUS | TAVHL | CLEBI | XU100 |
|---|---|---|---|---|---|
| 100 TL'nin son değeri | 1.667 | 920 | 879 | 869 | 597 |
| Yıllık bileşik getiri | %75,6 | %55,9 | %54,5 | %54,1 | %42,9 |
| Yıllık volatilite | %40,5 | %42,6 | %41,5 | %49,6 | %28,3 |
| Getiri / risk | 1,86 | 1,31 | 1,31 | 1,09 | 1,52 |
| En büyük düşüş | -%30 | -%59 | -%33 | -%61 | -%30 |

- **Dört hisse de endeksi geçti,** ama hepsi endeksten daha oynaktı. Risk hesaba katılınca endeksi geçen tek hisse THYAO oldu.
- **Başlangıç tarihi sonucu değiştiriyor.** 2022 çok güçlü bir yıldı. 2022 sonundan bugüne bakınca PGSUS (1,65 kat) endeksin (2,00 kat) gerisinde, CLEBI (2,02 kat) ise endeksle aynı düzeyde.
- **Yüksek getiri büyük düşüşle birlikte geldi.** PGSUS ve CLEBI 2025'teki zirvelerinden yaklaşık %60 geriledi.
- **THYAO ve PGSUS birlikte hareket ediyor** (korelasyon 0,79). İkisini birden tutmak riski sınırlı ölçüde dağıtır.

![Fiyat performansı](images/1_fiyat_performansi.png)
![Risk ve getiri](images/2_risk_getiri.png)
![Yıllık getiri](images/3_yillik_getiri.png)
![Zirveden düşüş](images/4_zirveden_dusus.png)
![Korelasyon](images/5_korelasyon.png)

## Yöntem

1. **Veri çekme:** Günlük kapanış fiyatları `yfinance` ile Yahoo Finance'ten alındı.
2. **Temizleme:** Tekrar eden günler ve hatalı fiyatlar atıldı, beş seri ortak işlem günlerine hizalandı.
3. **Hesaplama:** Normalize fiyat, yıllık bileşik getiri, volatilite (252 işlem günü), zirveden düşüş, beta ve korelasyon.
4. **Görselleştirme:** Python (Matplotlib). Fiyat performansı grafiği Tableau Public ile de hazırlandı.

## Sınırlar

- Getiriler nominaldir, enflasyondan arındırılmamıştır. Bu dönemde Türkiye'de enflasyon yüksek olduğu için reel getiri çok daha düşüktür.
- Hisse fiyatları temettüye göre düzeltilmiştir, XU100 ise temettü içermez. Bu, karşılaştırmada hisseler lehine bir fark yaratır.
- Getiri/risk oranında risksiz faiz düşülmemiştir.
- Geçmiş performans geleceği göstermez. Bu proje yatırım tavsiyesi değildir.

## Çalıştırma

```bash
pip install yfinance pandas openpyxl matplotlib jupyter
```

Önce `1_veri_hazirlama.ipynb`, sonra `2_analiz.ipynb` dosyasını çalıştırın. Veri dosyası depoda yer almaz, ilk notebook onu oluşturur. Yeniden çalıştırınca dönem güncel tarihe kayar, rakamlar değişir.

## Hazırlayan

**Güliçin Aktaş** · [LinkedIn](https://linkedin.com/in/gulicin-aktas-42b7aa160) · [GitHub](https://github.com/gulicin94-lgtm)
