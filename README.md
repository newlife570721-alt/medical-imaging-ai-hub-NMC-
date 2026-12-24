# Medical Imaging AI Hub — Research Pilot

A mobile-first, static prototype for internal evaluation of CT, MRI and PET/CT research workflows.

## Deploy with GitHub Pages

The `main` branch includes a GitHub Actions workflow that publishes this static site.
For the first deployment, open **Settings → Pages**, set **Build and deployment → Source**
to **GitHub Actions**, and save. Then run the **Deploy static site to GitHub Pages**
workflow from the Actions tab. GitHub will show the public URL in **Settings → Pages**,
typically `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## What works

- Responsive dashboard and navigation.
- CT / MRI / PET-CT modality selection.
- Standalone browser-based DICOM viewer at [`dicom-viewer.html`](dicom-viewer.html), supporting uncompressed, single-frame monochrome DICOM images and local ZIP extraction.
- Browser-local file selection and filename/size display.
- Temporary demo task creation, simulated completion, task history.
- Clearly labelled illustrative result viewer with working demo controls.
- External links to TotalSegmentator and MHubSkill.
- Local-only feedback display.

## Important limitations

- No backend, database, authentication, access control, server-side upload, DICOM anonymization, PACS/DICOMweb integration, or audit log. The standalone viewer parses only the limited DICOM subset listed above.
- No AI inference, segmentation, diagnosis, measurements, or PET SUV calculations. The result viewer is an illustration only.
- Files are selected by the browser but are not uploaded. Task metadata exists only in page memory and is cleared on reload.
- The standalone viewer loads `dicom-parser` and `JSZip` from jsDelivr; access to those libraries requires a network connection.
- The site is public and has no login. Do not use identifiable patient data or real patient studies.
- External tools are independent services. Review their privacy policies, data handling, modality support, and terms before any external upload.

## Next steps before handling clinical data

Implement access control, secure Korean-region hosting, TLS, encrypted object storage, DICOM de-identification with burned-in text review, consent/legal basis, retention/deletion controls, audit logging, threat modelling, validated DICOMweb/PACS integration, and separately validated inference workers for each modality. PET/CT requires correct series pairing and validated quantitative calibration. Complete applicable Korean PIPA and medical-device/regulatory review before clinical use.