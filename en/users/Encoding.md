# Encoding

> 🌐 **English** · [Deutsch](Encoding-DE)

The **Encoding** page (`/encoding`, admin only) controls whether downloads are **re-encoded** when saved. The default is `copy` — the stream is taken over 1:1 without quality loss or CPU load (recommended).

![Screenshot: encoding page](assets/encoding-seite.png)

## Modes

| Mode | Description |
|---|---|
| `copy` | Keep video untouched (default); optionally convert audio to AAC/AC3 |
| `h264` | Re-encode to H.264 |
| `h265` | Re-encode to H.265/HEVC (smaller files, more compute) |
| `expert` | Custom FFmpeg flags for video and audio (e.g. `-c:v libx265 -preset slow -crf 18`) |

## Hardware acceleration

For `h264`/`h265` you can choose per mode:

| Option | Encoder |
|---|---|
| `cpu` | libx264 / libx265 |
| `nvenc` | h264_nvenc / hevc_nvenc (NVIDIA) |
| `vaapi` | h264_vaapi / hevc_vaapi (Intel/AMD, Linux) |
| `videotoolbox` | h264_videotoolbox / hevc_videotoolbox (macOS) |

The **Detect hardware** button tests the FFmpeg encoders available on your system. Quality is controlled via **CRF** (default: 23 for H.264, 28 for H.265) plus **preset** (`ultrafast` … `veryslow`); for NVENC, CRF maps to the `cq` mode, for VAAPI to `global_quality`.

## Audio

Selectable per mode: `copy` (default), `aac` or `ac3`.

## Encoding timing & queue

The **Encoding timing** setting decides *when* the transcode happens:

- **`during download`** (default) — the stream is transcoded inline while it is being downloaded, as before.
- **`after download (own queue)`** — for `h264`/`h265`, the download itself becomes a fast stream copy; the actual transcode is deferred to a separate **Encoding Queue**. `copy` and `expert` modes are unaffected.

Encoding starts **per episode**: as soon as one episode finishes downloading it is queued for encoding — so episode 1 can already be encoding while episode 2 is still downloading.

The Encoding Queue has its own worker and its own queue modal in the sidebar (with a badge); entries can be cancelled or removed. The **replace original** setting (default: on) controls whether the encoded file replaces the downloaded one.

## Scope

- These settings affect the **download** (FFmpeg muxing).
- The **in-browser player** ([Library](Library)) has its own automatic encoder selection for live HLS transcoding.
- **Upscaling** has its own output codec settings ([Anime4K Upscaling](Anime4K-Upscaling)).
