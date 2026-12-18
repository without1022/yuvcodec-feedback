# YUVCodec — Public Feedback & Format Requests

**[Launch YUVCodec → https://yuvcodec.com](https://yuvcodec.com)**

**YUVCodec** is a **100% client-side (zero-upload)** raw image, YUV, Bayer RAW, and H.264/HEVC bitstream workbench powered by a **49 KB Rust/WebAssembly engine**. Every file stays strictly inside your browser memory — safe for confidential camera HAL dumps, ISP tuning frames, and internal encoder streams.

> This repository is the public issue tracker for bug reports, raw pixel layout requests, and feature discussions.

---

## Core Tools on [yuvcodec.com](https://yuvcodec.com)

| Tool | Direct Link | Highlights |
|---|---|---|
| **Raw YUV / RGB / Bayer Viewer** | [yuvcodec.com/yuv-viewer](https://yuvcodec.com/yuv-viewer) | 28 pixel formats (`NV21`, `NV12`, `I420`, `YV12`, `YUYV`, `P010`, `RGB565`, `MIPI RAW10/12`, etc.), Rust/WASM acceleration, 60fps multi-frame sequence playback, hardware `Stride × Scanlines` auto-detection (`64×64`, `128×32`, `512×512`), `BT.601/709/2020`, 11×11 pixel magnifier & byte offsets |
| **Compare, PSNR, SSIM & 16×16 Block MSE** | [yuvcodec.com/yuv-diff-psnr](https://yuvcodec.com/yuv-diff-psnr) | Split-curtain comparison, amplified pixel diff heatmap (up to ×32), 16×16 macroblock MSE error map with worst-block locator, 8×8 Y-channel SSIM + Y/RGB PSNR, and 1-click Markdown quality report export |
| **MIPI RAW10 / Bayer ISP Pipeline** | [yuvcodec.com/mipi-raw10-viewer](https://yuvcodec.com/mipi-raw10-viewer) | CSI-2 packed 10-bit & 12-bit Bayer decoding, `RGGB/BGGR/GRBG/GBRG` bilinear demosaicing, black level (OB), digital gain, 4096-entry sRGB Gamma 2.2 LUT & Auto WB |
| **H.264 / HEVC Bitstream & GOP QA** | [yuvcodec.com/h264-bitstream-analyzer](https://yuvcodec.com/h264-bitstream-analyzer) | `.mp4`, `.mov`, `.qt`, `.ts`, `.h264`, `.h265` — I/P/B frame-size chart, 1s bitrate & per-frame Slice QP curves, VPS/SPS/PPS/SEI & MP4 box trees, GOP breakdown, automated I-frame pumping / QP / bitrate anomaly diagnostics, CSV & Markdown QA reports |
| **Image → Raw YUV & HEIC Inspector** | [yuvcodec.com/png-to-yuv](https://yuvcodec.com/png-to-yuv) | Local `HEIC/HEIF/JPG/PNG/WebP` inspection (EXIF, markers, HEIF grid tiles) + export to custom stride-aligned `NV21`, `NV12`, `I420`, `RGB565` |
| **Visual FFmpeg Command Generator** | [yuvcodec.com/ffmpeg-command-generator](https://yuvcodec.com/ffmpeg-command-generator) | 8 engineering presets (Raw YUV ↔ MP4, CRF/QP, PSNR/VMAF, resize/crop, frame extraction) with Bash/PowerShell output and flag-by-flag breakdown |

---

## Request a Format or Report a Bug

- **Missing a pixel layout / packing / alignment?** [Open a Format Request](https://github.com/without1022/yuvcodec-feedback/issues/new?template=format-request.yml)
- **Found a decoding or bitstream parsing bug?** [Open a Bug Report](https://github.com/without1022/yuvcodec-feedback/issues/new?template=bug-report.yml)
- **Private inquiries:** `support@yuvcodec.com`

## Technical Guides

- [YUV Row Stride & Scanline Alignment Guide](https://yuvcodec.com/guides/yuv-stride-and-scanline-alignment)
- [BT.601 vs BT.709 & Limited vs Full Range](https://yuvcodec.com/guides/bt601-vs-bt709-limited-full-range)
- [MIPI CSI-2 RAW10 Packed Bit Layout](https://yuvcodec.com/guides/mipi-raw10-packed-bit-layout)
- [Understanding H.264 GOP, POC, Slice QP & B-Frame Reordering](https://yuvcodec.com/guides/h264-gop-idr-p-b-frames-qp)
- [FFmpeg Raw YUV & Bitstream Verification Cheatsheet](https://yuvcodec.com/guides/ffmpeg-dump-raw-yuv-commands)
