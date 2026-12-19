# Raf sayımı

Depo raf sayımı için telefonda çalışan tek sayfalık uygulama.

- **Etiket yazısı okuma:** barkodu olmayan ürün etiketlerindeki yazıyı (ürün kodu, ürün adı) telefonda okur ve ürün listesiyle eşleştirir. Liste yoksa okunan yazıya dokunarak ürünü tanıtırsın, uygulama onu öğrenir.
- **Canlı tara:** kamera açık kalır, tanınan her üründe DIIT sesi çıkar ve ürün seçili rafa kaydedilir (ya da seçip kaydedersin).
- **Foto çek, okut:** fotoğraftaki etiketleri ya da barkodları okur; birden çok ürün varsa seçerek kaydedersin.
- **El terminali:** Bluetooth/USB barkod okuyucu doğrudan çalışır.
- **Raflar:** sayım raflara göre gruplanır; raf adı barkod gibi okutulursa o rafa geçilir.
- **Excel:** Raf Detay, Ürün Toplam ve Raf Özet sayfalarıyla .xlsx indirir. Ürün listesi (barkod, ad) yüklenebilir.

Veriler bu sürümde açıldığı tarayıcıda (telefonda) saklanır; sayım bitince Excel'i indir.

Uygulama `index.html` dosyasıdır ve GitHub Pages ile yayınlanır. Yazı okuma için Tesseract.js (Apache 2.0) ve Türkçe dil verisi `vendor/ocr/` klasöründedir; okuma internete gönderilmeden telefonda yapılır.
