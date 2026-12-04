# GeoPV-Net Studio — Web Edition
Research prototype, AISRG / Universitas Sam Ratulangi.

## Deployment
Only publish after confirming permission to distribute the trained model. Upload the contents of this directory (not the ZIP itself) to the root of a public GitHub repository. Keep the models directory intact. Settings > Pages > Deploy from a branch > main > /(root) > Save. Open the published HTTPS URL and initialize the model. For local testing use `python3 -m http.server 8000` from this directory and open http://localhost:8000.

The model is split losslessly into two files, reconstructed and SHA-256 checked in the browser. ONNX Runtime Web 1.22.0 is loaded from jsDelivr; internet access is required. Media stays local in this implementation. No original dataset images are included. Browser canvas resizing may differ from PIL. Browser equivalence and runtime compatibility have not yet been validated. Video samples independent frames, exports CSV and latest overlay only, not an annotated video. Physical area is not validated. Scientific metrics are prior matched one-epoch pilot results. No license is granted by this package.
