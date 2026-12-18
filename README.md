<p align="center">
  <img src="icon.png" width="112" alt="Tossling">
</p>

<h1 align="center">Tossling for Android and iOS</h1>

<p align="center">
  One clipboard for your phone and your computers, through your own server.<br>
  Copy on the computer, paste on the phone, and the other way round. Everything is encrypted on the devices.
</p>

| | Android | iPhone and iPad |
| --- | --- | --- |
| Install | [Google Play](https://play.google.com/store/apps/details?id=com.kopylovis.tossling) or [the APK](https://github.com/Tossling/tossling-mobile-releases/releases/latest) | [App Store](https://apps.apple.com/app/id6820647520) |
| Needs | Android 13 or newer | iOS 17 or newer |
| What's new | [Releases](https://github.com/Tossling/tossling-mobile-releases/releases) | In the App Store |

This repository holds the signed Android APKs, questions and security reports. The source code of the phone apps is
private. The [desktop apps](https://github.com/Tossling/tossling-desktop), the
[server](https://github.com/Tossling/tossling-server) and the [protocol](https://github.com/Tossling/tossling-protocol)
they all speak are open.

<p align="center">
  <img src="screenshots/android-home.png" width="260" alt="The room and the recent items">
  &nbsp;&nbsp;
  <img src="screenshots/android-alerts.png" width="260" alt="Project notifications">
</p>

## What it does

- Text, links, images and files up to 500 MB in both directions.
- All devices share one room: a phone and any number of computers. Every device has its own key, and disconnecting
  one moves the rest of the room to a new key.
- History with search and pins, a home screen widget, Share to Tossling.
- Project notifications: services publish events to channels of your server, and every device shows them.

It works with your own [Tossling Server](https://github.com/Tossling/tossling-server); the server only relays
ciphertext. No computer at hand? Tap Try without a computer on the first screen. The
[documentation](https://tossling.github.io/docs/) explains setup and pairing.

## Checking the APK yourself

Each release has the APK and its SHA-256.

```bash
shasum -a 256 -c Tossling-<version>.apk.sha256
apksigner verify --print-certs Tossling-<version>.apk
```

The SHA-256 of the signing certificate is always the same:

```
84e3bae99cede588b6331450588134330b0591c239bc971ec783fa6b55e1aab3
```

The Google Play build is signed by Google Play, so its certificate differs. Android doesn't install an APK over the
Google Play build or the other way round; remove the app first.

## Problems and ideas

Write in [issues](https://github.com/Tossling/tossling-mobile-releases/issues) and say which phone, system version and
app version you have. Remove keys, pairing codes and private text from screenshots first. Security problems go to
[private vulnerability reporting](https://github.com/Tossling/tossling-mobile-releases/security/advisories/new), see
[SECURITY.md](SECURITY.md).

## License

The phone apps are proprietary; this repository gives the right to install and use the published builds. Versions up to
0.5.0 were published under GPL-3.0 and stay under it for those who received them.
