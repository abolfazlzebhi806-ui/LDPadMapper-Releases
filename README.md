# LDPad Mapper for Android

**LDPad Mapper** is an Android mouse and keyboard utility project. The app includes input-device diagnostics, mouse sensitivity settings, profile import, accessibility permission onboarding, a movable floating quick menu, an editor for up to six configurable utility buttons, Call of Duty Mobile launch shortcuts, an ongoing mapping status notification, and an in-app update checker.

- Current app version: **0.4.0** (version code `4`)
- Release channel: `beta`
- Android package: `com.example.ldpadmapper`
- Platform: Android 9+ (API 28+)
- Release status: build succeeded; public APK asset upload is still pending.

## Download and updates

The app checks this public JSON manifest for the latest version:

`https://raw.githubusercontent.com/abolfazlzebhi806-ui/LDPadMapper-Releases/main/latest.json`

The updater only enables APK download after a public release asset URL and its SHA-256 checksum are published. At the moment, `downloadUrl` and `sha256` are intentionally null because the APK has not yet been attached to a public GitHub Release.

## Search keywords

LDPad Mapper, LDPadMapper APK, Android mouse keyboard mapper, Android mouse sensitivity, Android input device tester, Android keyboard and mouse utility, Android app updater.

## Network availability

GitHub and `raw.githubusercontent.com` availability can vary by network and region. Access from every Iranian ISP is not guaranteed; the update endpoint and APK download should be tested on the intended connections before relying on them.

## Release procedure

1. Attach the APK to a GitHub Release in this repository.
2. Set `downloadUrl` to the direct APK asset URL in `latest.json`.
3. Set `sha256` to the exact SHA-256 digest of that APK.
4. Set `publishedAt` to the UTC publication timestamp.

Do not publish an APK URL or checksum unless the asset is publicly downloadable and the checksum has been verified.
