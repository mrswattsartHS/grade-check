# Grade Check

Canvas grade checker. Load one or more Canvas grade screenshots (choose, drag/drop, or paste an image), preview them, read them with on-device OCR, review/fix the extracted text, then check. Pasting Canvas Grades text also works. It flags missing, past-due no-grade, zeros and low scores, drafts a professor email, and has a clean screenshot view.

Privacy: screenshots and grades stay on the device and are never uploaded or saved. OCR runs in the browser; the first screenshot read downloads the Tesseract.js reader/program files from a CDN, but no image or grade text is sent. Optional local storage only for class/name details, with a shared-device warning and an Erase everything button that also clears loaded screenshots.

## Publish (GitHub Pages)
- Repo: `grade-check` (public, free)
- Files: `index.html` (same as `grade-check.html`)
- Settings → Pages → Deploy from branch `main`, folder `/ (root)`
- Live at `https://mrswattsarths.github.io/grade-check/`
