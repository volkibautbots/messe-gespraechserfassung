# Mitgelieferte Bibliotheken und Daten

Alle Dateien liegen lokal in diesem Ordner und werden nicht von einem CDN geladen.

| Komponente | Version | Lizenz | Dateien |
|---|---|---|---|
| Tesseract.js | 7.0.0 | Apache-2.0 | `tesseract/tesseract.min.js`, `tesseract/worker.min.js` |
| tesseract.js-core (Tesseract OCR als WebAssembly) | 7.0.0 | Apache-2.0 | `tesseract/core/*.wasm.js` |
| Tesseract-Sprachdaten deu, eng (tessdata, 4.0.0_best_int) | 4.0.0 | Apache-2.0 | `tessdata/deu.traineddata.gz`, `tessdata/eng.traineddata.gz` |
| transformers.js (Hugging Face) | 4.3.2 | Apache-2.0 | `transformers/transformers.min.js` |
| ONNX Runtime Web (Microsoft) | 1.31.0-dev | MIT | `ort/ort-wasm-simd-threaded.asyncify.*` |
| jsQR | 1.4.0 | Apache-2.0 | eingebettet in `index.html` |

Optional, nur auf Knopfdruck: Sprachmodell **Whisper tiny** (OpenAI, MIT; ONNX-Fassung `onnx-community/whisper-tiny`, quantisiert q8, ca. 41 MB) wird einmalig von huggingface.co geladen und im Browser-Cache gehalten.

Lizenztexte: Ordner `licenses/`.
