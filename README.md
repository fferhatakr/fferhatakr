# Ferhat Akar

Computer engineering student building **mobile apps with on-device machine learning**:
iOS (Swift, SwiftUI) on the app side, computer vision on the model side.

Open to iOS / mobile engineering internships.

## Selected work

### [fascan](https://github.com/fferhatakr/fascan) · iOS receipt scanner

Scan a Turkish receipt and get the store, date, total and line items, all on the phone.
No account, no server, no analytics.

- On-device OCR with Apple Vision, plus my own row grouping and parsing for real receipts (discounts, unit prices, two-line items)
- Parser covered by Swift Testing unit tests; bugs found on real receipts get a failing test before the fix
- SwiftData persistence, SwiftUI, Swift Charts

### [dermai-vision](https://github.com/fferhatakr/dermai-vision) · Explainable skin lesion analysis (research)

- YOLOv8 lesion detection → EfficientNet-B3 classification → XGBoost fusion with patient metadata
- Melanoma recall raised from 55% to 90% with test-time augmentation and a safety-first decision threshold
- 4.5× faster inference with ONNX Runtime; FastAPI, PostgreSQL, Docker, CI, MLflow
- Grad-CAM heatmaps show where the model looked

## How I work

- **Privacy by default:** user data stays on the device unless there is a reason it can't
- **Tests before fixes:** a bug becomes a failing test first, then the fix
- **Small, readable steps:** Conventional Commits, an issue for every known limitation

## Tech

**iOS:** Swift · SwiftUI · SwiftData · Vision · Swift Charts
**ML:** Python · PyTorch · YOLOv8 · XGBoost · ONNX Runtime · MLflow
**Also:** Flutter · Riverpod · FastAPI · PostgreSQL · Docker

[LinkedIn](https://www.linkedin.com/in/ferhatakar)
