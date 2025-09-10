# 04. Resumable Chunked Upload

- Split large video/PDF/diagnostics files into deterministic `1 MB` chunks keyed by upload session ID and SHA-256 chunk checksum.
- Track uploaded chunk offsets locally so interrupted cellular uploads resume from the last `ACK` byte range (`Content-Range`) rather than restarting at `0%`.
