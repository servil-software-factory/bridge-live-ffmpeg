# Live `bolt-bridge` Mirror: `FFmpeg/FFmpeg` (`master`)

Continuously synced SHA-1 <-> native SHA-256 Git mirror verified by canonical 256-bit BLAKE3 ([`git-bolt`](https://github.com/servil-software-factory/git-bolt) + [`bolt-bridge`](https://github.com/servil-software-factory/bolt-bridge)).

| Metric | Value |
|---|---|
| Updated (UTC) | `2027-01-02T12:59:40Z` |
| Upstream | `https://github.com/FFmpeg/FFmpeg.git` (`master`) |
| Total Commits Bridged | **131,329** (+16 this run in 1.15 s) |
| SHA-1 Tip | `27540abbd6681f3ba95daeaf0f4d0a883d01601b` |
| Native SHA-256 Tip | `3216d9dec12755ccac6e5e1fc9fd27f2232a54447024481ed561b11113e2319e` |
| Canonical 256-bit BLAKE3 (`git-bolt` 6) | `gv3djx2xxm8dtfnfxxdqyrskecqd1q6paqmdwpv5vem81v62g061` |
| Parity Verified (`bolt-bridge verify`) | **PASS** (60.67 s) |

## Native SHA-256 Git Bundle

- File: `ffmpeg-sha256.bundle` (235.7 MiB)
- SHA-256: `9feaf3d4304b61363a86b72f45ab19e56e6b5484a656c9b8fca46500506a15ca`
- Clone natively as SHA-256: `git clone --branch master ffmpeg-sha256.bundle repo && cd repo && git rev-parse --show-object-format`
