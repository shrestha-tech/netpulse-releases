# NetPulse privacy policy

_Last updated: 15 December 2026_

NetPulse is a network speed and data usage app. It is built to keep your data on your phone.

## What NetPulse reads

- **Network byte counters** from Android, to show your live download and upload speed.
- **Per-app data usage** from Android's own records, only if you grant "Usage access". This tells NetPulse how much data each app used over Wi-Fi and mobile networks.
- **App names** of installed apps, to label the usage list.

## What NetPulse stores

Daily usage totals per app and your speed test results, in a private database on your phone. You choose how long they are kept in Settings, and you can delete them all at any time with **Settings → Clear all history**. Uninstalling the app removes them too.

## What leaves your phone

NetPulse has no accounts, ads, analytics or crash reporting, and never uploads your usage data.

The only network traffic NetPulse creates itself is the speed test, and only when you start one:

- **Automatic** (the default) sends random test data to Cloudflare's speed test service (speed.cloudflare.com) and asks it which data centre answered. See [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/).
- If you choose a server in another country, NetPulse downloads the public server list from librespeed.org (cached for a day) and runs the test against the server you picked. Those servers are run by independent sponsors named in the list.

Like any web request, the server you test against receives your IP address while the test runs. No other information is sent.

## Contact

Questions: open an issue at https://github.com/shrestha-tech/netpulse-releases/issues.
