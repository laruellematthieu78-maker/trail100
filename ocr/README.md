# Lecteur de captures

Ce dossier contient le lecteur de texte qui lit une capture d’écran d’activité directement sur le téléphone, sans rien envoyer.

| Fichier | Origine | Licence |
| --- | --- | --- |
| `tesseract.min.js`, `worker.min.js` | tesseract.js 7.0.0 | Apache-2.0 (`LICENSE-tesseract.js.md`) |
| `tesseract-core-simd-lstm.wasm.js` | tesseract.js-core 7.0.0 | Apache-2.0 (`LICENSE-tesseract.js-core`) |
| `fra.traineddata.gz` | @tesseract.js-data/fra 1.0.0 (modèle 4.0.0_best_int de tessdata) | paquet MIT, modèle Apache-2.0 |

L’appli ne charge ces fichiers qu’au moment d’importer une capture.
