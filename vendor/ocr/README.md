# vendor/ocr

- `tesseract.min.js`, `worker.min.js`: tesseract.js 6.0.1 (Apache-2.0, LICENSE-tesseract.js.md)
- `tesseract-core-*.wasm.js`: tesseract.js-core 6.0.0 (Apache-2.0, LICENSE-tesseract-core.txt)
- `tur.traineddata`: @tesseract.js-data/tur 1.0.0, 4.0.0_best_int (gunzip edilmiş)

Değişiklik: `worker.min.js` içinde, dil verisi nesne olarak verildiğinde
başlatmada dil adı yerine verinin kullanılması hatası düzeltildi
(`t.data` yerine `t.code`, worker-script/index.js `initialize`).
