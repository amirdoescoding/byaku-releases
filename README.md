# byaku downloads

Release builds of [byaku](https://byaku-eight.vercel.app), a macOS menu-bar app that warns you when someone
else is looking at your screen. This repo holds downloads only, no source.

**Latest:** [`Byaku-arm64.zip`](https://github.com/amirdoescoding/byaku-releases/releases/latest/download/Byaku-arm64.zip)
(Apple silicon, macOS 14 or later). Install steps are on the [site](https://byaku-eight.vercel.app).

Verify a download against the checksum published with each release:

```sh
shasum -a 256 -c Byaku-<version>-arm64.zip.sha256
```

Releases are immutable: once published, their files can't be replaced.
