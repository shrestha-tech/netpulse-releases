# NetPulse for Android

A lightweight app that shows your network speed and keeps a local history of your data usage.

This repository holds **releases only**. The source code is private.

<p>
<img src="screenshots/live-dark.png" width="200" alt="Live speed, dark theme">
<img src="screenshots/test-dark.png" width="200" alt="Speed test, dark theme">
<img src="screenshots/usage-light.png" width="200" alt="Usage, light theme">
<img src="screenshots/settings-light.png" width="200" alt="Settings, light theme">
</p>

## Features

- **Live speed** in the status bar and in the app, with a 60-second graph, today's usage and your last test. Show download and upload together or just one of them. Measured only while the screen is on.
- **Usage history** per day and per app, split into Wi-Fi and mobile data, read from Android's own records.
- **Speed test** with a live gauge: ping, jitter, download and upload, with saved results. Asks first before testing on mobile data. Shows which server it is testing against. Choose **Automatic** (the nearest Cloudflare data centre) or a public LibreSpeed server in another country.
- **Dark mode**: System (follows your phone), Light or Dark.
- **Settings**: show both speeds, download only or upload only; show speeds in Mbps or MB/s; choose how long history is kept, or clear it all.

Requires **Android 10 or newer**.

## Install

1. Open [Releases](https://github.com/shrestha-tech/netpulse-releases/releases/latest) on your phone and download the `.apk` file.
2. Open it. If Android asks, allow your browser or file manager to **install unknown apps**.
3. On first run, grant **Usage access** when asked, so NetPulse can show per-app usage.

Each release lists the SHA-256 checksum of its APK, so you can check the download.

| Version | File | SHA-256 |
| --- | --- | --- |
| 0.5.1 (latest) | NetPulse-v0.5.1.apk | `c842ee8ca0c6443be93c1810d07629ea477e080ba0260f8ae321f228c3c21294` |
| 0.5.0 | NetPulse-v0.5.0.apk | `1be54f8a0b29f882e1bff20a906a8119c0f2e8edd970160b33dc40b68e7a844e` |
| 0.4.0 | NetPulse-v0.4.0.apk | `cf02742f633f79f263dad1e9ed43a85383bc670bc6e12debfd0cc832ad4e9079` |
| 0.3.0 | NetPulse-v0.3.0.apk | `769b5468f555f3bed5e6103c46a47b0410e3c5bc271650cf982835a83dbeba30` |

## Privacy

No accounts, ads, analytics or crash reporting. Usage data stays on your phone. The only traffic NetPulse creates is the speed test you start, against Cloudflare or the LibreSpeed server you choose. See [PRIVACY.md](PRIVACY.md).

## Feedback

Open an [issue](https://github.com/shrestha-tech/netpulse-releases/issues).
