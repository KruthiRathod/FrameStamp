# FrameStamp v0.1.0

Create a **new, independently verified review MOV** with visible shot identifier, per-frame SMPTE-style or relative timecode and optional review watermark text. Nothing is removed from the source. The original media file remains unchanged. This is a review utility, not a mastering or watermark-removal tool.

## Run

Python 3.10+, Pillow 10+, modern FFmpeg and ffprobe on PATH. Install Pillow if needed; source checkout commands:

    python -m framestamp --version
    python -m framestamp clip.mov review.mov --shot-id S143 --start-tc 01:06:45:28 --watermark "PRIVATE REVIEW"
    python -m framestamp clip.mp4 review.mov --shot-id S003
    python -m framestamp ntsc.mov review.mov --shot-id S048 --start-tc "00:00:59;28" --drop-frame

Windows:

    py -m framestamp "D:\Shots\S143.mov" "D:\QC\S143-review.mov" --shot-id S143 --watermark "PENDING QC"

Select a new .mov path in an existing directory. Output is RGB24 PNG lossless video in MOV (audio stream-copied); **not** a small WhatsApp H.264 delivery, DCP or grading master. It may be much larger than compressed camera originals. The source picture is converted to 8-bit RGB for the review, not claimed color-identical to the native format. The original picture is padded horizontally only if the label is wider and a black text band is added below it; no text obscures original picture. Supported players vary.

Only printable ASCII, no newlines/control characters; shot ID required (max 64 characters), optional watermark max 100. Pillow's bundled default font is rasterized directly, integer nearest-neighbor scaled. No external font paths, shells or FFmpeg text interpolation; quotes, percent signs and colons are literal visible characters. If no start timecode supplied, use a visible relative label starting from zero (REL); otherwise visible TC follows the exact director-supplied label. Embedded source timecode is not inferred or authenticated.

Optional --max-frames default 1000, up to 10000; **refuses rather than truncating** longer shots. --timeout 300 seconds default, max 3600 per probe/encode/verification process. --ffmpeg / --ffprobe allow explicit trusted executables. A conservative disk-space estimate and max 10-million-pixel total canvas limit apply. Result JSON printed only after verification and safe publication. Exit 1 for unsupported input, collision, or failed verification; exit 130 interruption.

## Supported input

Exactly one non-cover-art video stream with explicit supported CFR, zero-origin decoded timestamps and exact cadence throughout: integer 1–60 fps, 24000/1001, 30000/1001, 48000/1001, 60000/1001. Drop-frame only 30000/1001 or 60000/1001, semicolon labels with proper skipped frame numbers. Non-drop uses colon; labels cannot wrap past 24 hours. Timecode rate is derived from validated rational source fps; no manual override to invent a cadence.

8-bit-or-less known non-alpha non-palette SDR video, progressive or unsignaled field order, square or unsignaled pixel aspect, no rotation. Signaled HDR, alpha, mixed format/dimensions, variable frame rate, nonzero video PTS origin, exact timestamp discontinuities, discontinuous audio or unsupported codec/mux combinations are refused. It does not infer tone mapping or silently transcode audio.

All audio streams are stream-copied if supported in MOV, and validated exactly. Other streams, container metadata and chapters are not copied to review output; omitted-stream count reported. This is not a metadata-preservation tool. Common local media demuxers and local file protocol allowlisted; links/reparse points refused. Trusted inputs/decoders required; not a hostile media sandbox. Read-only access only.

## Verification

Before exposing an output:

1. Compute original source SHA-256, probe all actual decoded video frames and audio sample frames, validate exact rational video PTS/cadence and continuous audio timelines.
2. Generate each exact expected shot/timecode/watermark text band in memory; FFmpeg losslessly encodes RGB PNG review frames into a private temporary MOV.
3. Re-probe output; verify decoded frame count and every decoded video timestamp exactly match source, expected dimensions and RGB PNG codec.
4. Decode every actual output band and compare its SHA-256 to the per-frame expected raster, byte-for-byte; this verifies all band pixels (not merely the encoder's success or an expected label calculation). Independently decode the source into the same RGB conversion/padding and compare every review top-picture frame hash against it as well.
5. Decode source and review audio streams canonically as native-rate/channel PCM float64 little-endian; compare hashes, sample counts, sample rates, layouts and exact continuous start/end timestamps. Audio codec must remain unchanged. No resampling/channel remix requested. Source audio absent is reported as zero verified streams.
6. Rehash original source and compare with initial bytes/metadata. Publish complete verified MOV with atomic no-clobber hard-link (or no-clobber rename on Windows). Unsupported destination filesystems refuse publication rather than expose a partial copy. Failed temporary review copy is removed; existing user files are never deleted.

The verification does not establish artistic performance, subjective quality, native source pixel-format/color equality, or the authenticity of a director-supplied timecode. Use FrameProof/other tools for different integrity questions.

## Tests

    python -m unittest discover -s tests -v

Actual synthetic CFR video with PCM and AAC audio, real drop-frame review crossing minute-label skips, per-frame decoded band verification, unsupported inputs and no-clobber tests; synthetic FFmpeg cases skip only when required tools/encoders are unavailable. Hosted Windows/Linux CI is configured; local Linux tests do not certify native Windows/macOS, NLE import, playback interoperability or production footage.

Initial functional CLI, no GUI/installer. Copyright retained by project owner; repository visibility grants no redistribution license.
