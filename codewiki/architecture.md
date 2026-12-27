# Architecture

Classification: single library package (binary distribution), not a service.

```
Partner app
   |  import AbleCredit            import AbleCreditCore (headless)
   v                                    |
Sources/AbleCredit (Swift target) -----+
   |  @_exported import
   +--> AbleCreditCore  (binaryTarget, xcframework zip on GitHub Releases)
   +--> AbleCreditUI    (binaryTarget, xcframework zip on GitHub Releases)
```

## Products and targets (`Package.swift`)

| Name | Kind | Notes |
|---|---|---|
| `AbleCreditCore` (product) | library | Headless API; build your own screens |
| `AbleCredit` (product) | library | Bundled UI + core |
| `AbleCreditCore` | binaryTarget | URL + checksum pinned to release 0.0.3 |
| `AbleCreditUI` | binaryTarget | URL + checksum pinned to release 0.0.3 |
| `AbleCredit` | source target | Path `Sources/AbleCredit`; depends on both binaries; only file is `Exports.swift` |

## Runtime behaviour (from README; binaries not inspectable here)
- Talks to an AbleCredit server given by `baseURL` (origin only; SDK adds the API path).
- First `configure` with a new SDK key needs internet; later launches work offline.
- Photos are compressed, geotagged, stored, and uploaded; uploads continue via background URLSession (host app must forward `handleBackgroundURLSessionEvents`).
- Errors are `AbleCreditError`, with codes matching the Android SDK; Objective-C domain `com.ablecredit.sdk`.
- Ships its own `PrivacyInfo.xcprivacy`.
- Required Info.plist keys: camera, microphone, location when in use; optional `UIBackgroundModes: audio`.

## Release flow
`Package.swift` is overwritten by a release workflow in a private source repo; binary checksums change each release.
