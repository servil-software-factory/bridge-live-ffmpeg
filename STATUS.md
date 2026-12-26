# Live `bolt-bridge` Mirror: `FFmpeg/FFmpeg` (`master`)

Continuously synced SHA-1 <-> native SHA-256 Git mirror verified by canonical 256-bit BLAKE3 ([`git-bolt`](https://github.com/servil-software-factory/git-bolt) + [`bolt-bridge`](https://github.com/servil-software-factory/bolt-bridge)).

| Metric | Value |
|---|---|
| Updated (UTC) | `2026-12-26T12:58:02Z` |
| Upstream | `https://github.com/FFmpeg/FFmpeg.git` (`master`) |
| Total Commits Bridged | **130,957** (+23 this run in 1.27 s) |
| SHA-1 Tip | `65a7c554fe200af5911f90c19c1ee06717434cf1` |
| Native SHA-256 Tip | `4067e0004c30c8d350aefc33d9e95a7b67847f096f11b427e9584a705201f08f` |
| Canonical 256-bit BLAKE3 (`git-bolt` 6) | `nexcphnyye2dvf0bfmkj6e6t8mwhxx2vkxs53nk7rqrvngjeq981` |
| Parity Verified (`bolt-bridge verify`) | **PASS** (43.13 s) |

## Native SHA-256 Git Bundle

- File: `ffmpeg-sha256.bundle` (233.3 MiB)
- SHA-256: `97b1a0e00022d8741523d8a9686e2a79557d0741f24fb82507ba7f95cc6941a6`
- Clone natively as SHA-256: `git clone --branch master ffmpeg-sha256.bundle repo && cd repo && git rev-parse --show-object-format`
