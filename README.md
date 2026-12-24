# Medical Imaging AI Hub — Research Pilot

A mobile-first, static prototype for internal evaluation of CT, MRI and PET/CT research workflows.

## Deploy free with GitHub Pages

1. Create a new **public** GitHub repository, for example `medical-imaging-ai-hub`.
2. Upload `index.html` to the repository root (and optionally this README).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The URL will appear in Settings → Pages, typically `https://YOUR-USERNAME.github.io/medical-imaging-ai-hub/`.

## What works

- Responsive dashboard and navigation.
- CT / MRI / PET-CT modality selection.
- Browser-local file selection and filename/size display.
- Temporary demo task creation, simulated completion, task history.
- Clearly labelled illustrative result viewer with working demo controls.
- External links to TotalSegmentator and MHubSkill.
- Local-only feedback display.

## Important limitations

- No backend, database, authentication, access control, server-side upload, DICOM parsing, anonymization, PACS/DICOMweb integration, or audit log.
- No AI inference, segmentation, diagnosis, measurements, or PET SUV calculations. The result viewer is an illustration only.
- Files are selected by the browser but are not uploaded. Task metadata exists only in page memory and is cleared on reload.
- The site is public and has no login. Do not use identifiable patient data or real patient studies.
- External tools are independent services. Review their privacy policies, data handling, modality support, and terms before any external upload.

## Next steps before handling clinical data

Implement access control, secure Korean-region hosting, TLS, encrypted object storage, DICOM de-identification with burned-in text review, consent/legal basis, retention/deletion controls, audit logging, threat modelling, validated DICOMweb/PACS integration, and separately validated inference workers for each modality. PET/CT requires correct series pairing and validated quantitative calibration. Complete applicable Korean PIPA and medical-device/regulatory review before clinical use.