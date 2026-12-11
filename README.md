# at-analiz-public

At Analiz uygulamasının okuduğu yayın dosyaları (GitHub Pages). Otomatik üretilir, elle düzenlenmez.

- `v1/manifest.json`: mevcut günler, sürüm
- `v1/days/{tarih}/`: günün koşu listesi, ücretsiz analizler, şifreli premium dosya
- `v1/results/{tarih}.json`: sonuçlanmış günlerin model değerleri ve sonuçları
- `v1/track_record/`: model doğruluğu (yalnızca yayınlanmış analizler)

Değerler istatistiksel model çıktısıdır; sonuçlar her zaman değişkendir. Veri kaynağı: TJK kamuya açık PDF yayınları.
