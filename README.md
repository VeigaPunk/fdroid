# VeigaPunk F-Droid repository

Updates for [Search](https://github.com/VeigaPunk/search-apk), [Minerva](https://github.com/VeigaPunk/minerva-app) and [Bluff Harbour](https://github.com/VeigaPunk/bluff-harbour-online) through F-Droid, Droid-ify or Neo Store.

Page with an "Add to F-Droid" button: https://veigapunk.github.io/fdroid/

## Add the repository

- Address: `https://veigapunk.github.io/fdroid/repo`
- Fingerprint: `6BF33C95EE5656CF6840C68AEC65E0B4C923D622B5D2B6F83B9454FA4375BE2D`
- One-tap link: [fdroidrepos://veigapunk.github.io/fdroid/repo?fingerprint=…](fdroidrepos://veigapunk.github.io/fdroid/repo?fingerprint=6BF33C95EE5656CF6840C68AEC65E0B4C923D622B5D2B6F83B9454FA4375BE2D)

Or scan this with the F-Droid app:

![QR code for the repository](repo-qr.png)

## Apps and anti-features

Every APK is the developer-signed file from the app's GitHub release, so GitHub, Google Play and this repository share one signature per app.

| App | Licence | Anti-features |
|---|---|---|
| Search (`com.searchapk.app`) | MIT | **NonFreeNet**: answers come from Exa, Parallel and Brave Search. **NonFreeDep**: Google ML Kit language identification. |
| Minerva (`com.minervaapk`) | GPL-3.0-or-later | **NonFreeNet**: third-party sources including LibGen and Sci-Hub, legally contested and blocked in some countries. |
| Bluff Harbour (`io.github.veigapunk.bluffharbour`) | none yet (all rights reserved) | **NonFreeNet**: online lobbies use the public PeerJS server. **NonFreeAssets**: no open-source licence for the code, music or sound effects. |

This repository holds only the generated F-Droid index and files; it is rebuilt from the app releases with [fdroidserver](https://gitlab.com/fdroid/fdroidserver).
