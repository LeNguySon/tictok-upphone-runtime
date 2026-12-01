# TikTok UpPhone — runtime packages

Runtime components downloaded automatically by the TikTok UpPhone app on first run.
Each GitHub Release contains the package archives and a `runtime_manifest.json`
listing their download URLs and SHA-256 checksums. The app verifies every archive
against that checksum before installing it.

| Package | Archive |
|---|---|
| Protocol CLI | `tup-core-cli-win64.zip` |
| Device signer | `tup-unidbg-signer.zip` |
| Java runtime (OpenJDK) | `tup-jre-win64.zip` |
| FFmpeg | `tup-ffmpeg-win64.zip` |
| Orbita 139 browser | `tup-orbita-139-win64.zip` |

These files are not meant to be used on their own.
