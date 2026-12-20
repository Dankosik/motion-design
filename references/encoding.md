# Encoding and Delivery

## Color pipeline and alpha parity

- **Convert wide-gamut sources explicitly**: linearize and convert Display P3 captures or wide-gamut CSS/WebGL buffers into SDR Rec.709 primaries and gamut explicitly, not matrix and range alone.
- **Convert range upstream of tagging**: convert full-range RGB into limited-range Rec.709 pixels before tagging, and tag standard Rec.709 (`1-1-1`) for web SDR delivery rather than baking macOS ColorSync gamma workarounds that crush shadows elsewhere.
- **Match transparent video alpha**: on ProRes 4444 or alpha WebM, match encoded pixel alpha (straight vs. premultiplied) explicitly to container metadata and downstream compositing.
- **Verify on the proof.** Compare container color boxes and elementary stream headers independently with the delivery target. Both can agree on unspecified primaries and transfer (`2-2-1`). If FFmpeg loses them, set the converted frame properties explicitly after filtering (`setparams`) and recheck. Tags describe pixels. Check the conversion itself against source neutrals, brand hues and alpha edges.

## 4:2:0 chroma, dithering, and rate control

- **Carry crisp detail with luminance**: under `4:2:0` subsampling (where Rec.709 luma weights blue and red lightly), carry crisp typography, thin strokes, and UI boundaries primarily with luminance contrast rather than saturated hue alone, and align RGB-to-YUV chroma siting with bitstream `chroma_sample_loc_type`.
- **Dither smooth ramps above 8-bit**: compute low-contrast gradients, dark backdrops, and soft glows above 8-bit and apply unbiased dithering (TPDF, high-pass TPDF, or blue noise) before quantizing to 8-bit limited-range (`16-235` luma), paired with bitrate headroom (or subtle grain or 10-bit where players allow).
- **Quality-targeted encoding and scene-cut GOPs**: use quality-targeted or multi-pass rate control (with VBV headroom for streaming) and seekable scene-cut-aligned GOPs (closed at chunk and loop boundaries) instead of 1-pass ABR or multi-second defaults. Keep high-frequency procedural noise disciplined near crisp text.

## Workstation headroom and chunked renders

- **Protect resources and known-good builds.** Check RAM, CPU/GPU load and disk before heavy renders. Serialize competing encodes, cache static layers or shaped text and iterate at preview resolution. Keep the last known-good export until its replacement passes [review](review.md).
- **Split chunks silent and mux once**: cut long renders at scene boundaries, render video segments silent (checking PTS/DTS and grain continuity across joins), and mux one continuous 48 kHz audio track aligned to picture start so per-chunk AAC priming cannot introduce seam clicks or cumulative A/V drift.
