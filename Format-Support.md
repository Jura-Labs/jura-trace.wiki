# Format Support

Jura Trace 1.2.0 is explicit about what it can and cannot meaningfully analyse. This page sets out which file formats are supported, based on the April 2026 audit that compared the pipeline's actual detector paths against the formats marketed as supported, and checked against the 1.2.0 source.

In the app, a file type not listed under "Supported formats" is refused at the file picker rather than given a trust score with no underlying signal. A score unsupported by analysis is worse than no score at all. The REST API and the `jura` command line behave slightly differently; see [The API and the command line](#the-api-and-the-command-line) below.

Jura Trace 1.2.0 runs on macOS (Apple Silicon), Windows (x64) and Linux (x86_64: AppImage, `.deb`, and a server tarball for machines without a desktop). Format support is the same on all three.

---

## Supported formats

### Photographs (JPEG, PNG, TIFF)

**Protect (sign):** Content Credentials (C2PA manifest), perceptual fingerprint (aHash, dHash, pHash), full metadata extraction.

**Verify:** EXIF anomaly analysis, C2PA provenance, the AI-detection ensemble (GBM v4 + UnivFD v10onnx) and CLIP Detection in Standard mode. Deep mode adds noise analysis, copy-move detection and colour temperature. Error Level Analysis (ELA), segmented ELA and JPEG Ghost run on JPEG only: they rely on JPEG compression blocks, so they are switched off for PNG and TIFF. On-demand tools (NPR, shadow consistency, splice boundary) are available in Expert View.

Jura Trace signs JPEG, PNG, TIFF and WebP. These are the four image formats covered by its C2PA Validator Conformant award (record ID `019d8d83-ed1c-787c-920c-8fad67b55cbe`, awarded 6 May 2026 against C2PA specification 2.2).

---

### Modern codecs (WebP, HEIC/HEIF, AVIF)

**Protect (sign):** Content Credentials and perceptual fingerprint for WebP. HEIC/HEIF and AVIF are not offered for signing in 1.2.0. The underlying `c2pa-rs` library can sign them, but they are outside the scope of the Validator Conformant award, so they are left out of the Protect file picker.

**Verify:** EXIF anomaly analysis, C2PA provenance, the AI-detection ensemble and CLIP Detection in Standard mode; Deep mode adds noise analysis, copy-move detection and colour temperature. ELA, segmented ELA and JPEG Ghost are switched off for these formats because all three rely on JPEG compression blocks.

**Note for iPhone users.** iPhone photos arrive as HEIC by default. HEIC is read with the `pillow-heif` library and AVIF with `pillow-avif-plugin`. Both ship inside the analysis engine on macOS, Windows and Linux, so nothing extra needs installing.

---

## Detector availability by format

The table below shows which automatic detectors run on each supported format. ✗ means the detector is switched off for that format. The three on-demand investigation tools (NPR, Shadow Consistency, Splice Boundary) are left out because they do not contribute to the trust score.

| Detector | Mode | JPEG | PNG | TIFF | WebP | HEIC/HEIF | AVIF |
|---|---|---|---|---|---|---|---|
| EXIF Anomaly | Standard, Deep | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| C2PA Provenance | Standard, Deep | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Error Level Analysis (ELA) | Standard, Deep | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| AI Generation Detection (GBM + UnivFD) | Standard, Deep | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| CLIP Detection | Standard, Deep | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Noise Analysis | Deep | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Copy-Move Detection | Deep | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| JPEG Ghost | Deep | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Segmented ELA | Deep | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Colour Temperature | Deep | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

Notes:
- ELA, segmented ELA and JPEG Ghost rely on JPEG compression blocks and give no meaningful reading on other formats, so their scores are dropped before they reach the trust score.
- C2PA Provenance reads Content Credentials in every supported format. Signing is a separate question: see Protect above.
- The GBM classifier's confidence is calibrated for JPEG. On PNG, TIFF, WebP and AVIF its contribution is held to a wider uncertainty band and the UnivFD probe carries the main signal, so AI images in those formats may land in Moderate Trust rather than Low Trust.
- CLIP Detection uses the CLIP ViT-B/32 vision encoder (about 350 MB), which ships with every installer. It is skipped without error if the model is missing.

---

## Not supported in 1.2.0

These formats are left out of the app's file pickers because they have no working detector path in this release. The decision to exclude rather than return an unsupported score was confirmed during user testing on 28 April 2026.

### Video (MP4, MOV, WebM, MKV, AVI)

Not supported. Jura Trace 1.2.0 analyses still images only.

Video deepfake analysis (per-frame GBM/UnivFD ensemble plus temporal consistency signals) is written but switched off. It was withdrawn before v1.0 on 2 May 2026 because it had not been calibrated on phones widely used outside Europe and North America (Tecno, Infinix, Samsung A series, Xiaomi). Shipping a detector with known gaps on the devices most of the world's journalists and researchers use would not meet the project's standard for honesty. It is still switched off in 1.2.0 and has no release date.

### Audio (WAV, MP3, FLAC, OGG, AAC, M4A)

Not supported. The audio deepfake model was withdrawn before v1.0 because its training data covered only two speakers and one text-to-speech engine. An honest detector needs retraining on ASVspoof and WaveFake with held-out speakers first. It is still switched off in 1.2.0 and has no release date.

### Documents (PDF)

Not offered in the app's Verify file picker. The pixel-level checks (ELA, noise analysis, AI detection) need a raster image. Through the API and the command line, a PDF is accepted and scored from its Content Credentials alone (see Document Scoring on the [[Methodology]] page). Signing PDFs is not supported.

### Office documents (DOCX, ODT, EPUB, TXT)

No detector path. Excluded from the app's file picker.

### Animated images (GIF)

No Content Credentials, watermark or fingerprint path for animated GIF. Excluded from the app's file picker.

### 3D models (STL, OBJ, GLTF, GLB)

Out of scope. No detector path.

---

## The API and the command line

The local REST API and the `jura` command line, both new in 1.2.0, use the same analysis as the app, but they do not use the app's file pickers.

- A file whose type Jura Trace cannot recognise at all (a 3D model, for example) is refused with `422 UnsupportedFormat`. Before 1.2.0 it came back with a score no detector stood behind.
- Documents (PDF, DOCX, ODT, EPUB, TXT and similar) are accepted and scored from Content Credentials alone. Most carry none, so they score 50%, which means no analysis was possible, not that the file is clean.
- GIF, BMP, SVG and ICO are classed as images and are not refused, but they are outside the tested formats above. Treat any result on them with caution.
- Video and audio are not refused at the door, but their analysis is switched off; only Content Credentials and basic metadata are read.

The [API reference](https://github.com/Jura-Labs/jura-trace-dev/blob/main/docs/API_WRAPPER.md) has the full rules.

---

## Why exclusion is more honest than an "unknown" result

A trust score that does not reflect a working detector is a worse outcome than no score at all. In testing before v1.0, a DOCX file dropped onto the pipeline returned 50% trust with zero underlying analysis. Users read that as "clean" when the system had not checked anything. The same principle applies to audio and video: models trained on narrow data cannot defensibly assess voice notes or video clips submitted as evidence. It is better to refuse the file than to ship false confidence.

---

*Last updated 2026-10-26 for Jura Trace 1.2.0.*
