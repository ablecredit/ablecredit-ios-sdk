# AbleCredit iOS SDK

Swift Package for integrating AbleCredit into iOS apps: create cases, capture business photos and
audio, and generate reports. This repository hosts the package manifest and release binaries.

> **Early access.** Versions below `1.0.0` are pre-release and may change between releases.

## Requirements

- iOS 15 or later
- Xcode 15 or later

## Integration steps

You need three values from AbleCredit before you start: an **SDK key**, a **user id** and the
**base URL** of the AbleCredit server.

1. **Add the package.** In Xcode choose **File → Add Package Dependencies…**, enter
   `https://github.com/ablecredit/ablecredit-ios-sdk`, and add the **AbleCredit** product to your
   app target. See [Installation](#installation).
2. **Add the permission texts to `Info.plist`:** `NSCameraUsageDescription`,
   `NSMicrophoneUsageDescription` and `NSLocationWhenInUseUsageDescription`. See
   [App setup](#app-setup).
3. **Configure the SDK once, at app start.** Call `AbleCreditCore.shared.configure(sdkKey:userId:baseURL:)`.
   The first configure with a new key needs internet. See [Quick start](#quick-start).
4. **Forward background uploads.** Implement `handleEventsForBackgroundURLSession` in your app
   delegate and pass the event to the SDK, so uploads finish after the app is closed. See
   [App setup](#app-setup).
5. **Start the flow.** Build an `AbleCreditFlowConfig` with a case target and the steps you want
   (`.recordAudio`, `.allPhotos`, `.generateReport`), then call
   `AbleCreditScreens.startCaseFlow(from:config:)`. See
   [Bundled screens](#bundled-screens-product-ablecredit). To build your own screens, use the
   headless `AbleCreditCore` API from [Quick start](#quick-start) instead.
6. **Test on a real device.** The simulator has no camera, so photo capture falls back to the photo
   library, and audio recording needs a device.
7. **On logout,** call `clearSdkData()` before configuring a different user.

A complete working app is in the
[sample project](https://github.com/ablecredit/manual-sdk-ios-client).

## Installation

### Xcode

1. **File → Add Package Dependencies…**
2. Enter `https://github.com/ablecredit/ablecredit-ios-sdk`
3. Dependency rule: **Up to Next Major Version**, from the latest release.
4. Add one product to your app target:
   - **AbleCredit** — bundled screens + core (most apps)
   - **AbleCreditCore** — headless only, if you build your own screens

### Package.swift

```swift
dependencies: [
    .package(url: "https://github.com/ablecredit/ablecredit-ios-sdk", from: "0.0.1"),
],
targets: [
    .target(name: "YourApp", dependencies: [
        .product(name: "AbleCredit", package: "ablecredit-ios-sdk"),
    ]),
]
```

### Manual

Download `AbleCreditCore.xcframework.zip` (and `AbleCreditUI.xcframework.zip` for the bundled
screens) from [Releases](https://github.com/ablecredit/ablecredit-ios-sdk/releases), unzip, and
drag the frameworks into your target with **Embed & Sign**.

## Quick start

```swift
import AbleCreditCore

// Base URL is the origin only. The SDK adds the API path itself.
try await AbleCreditCore.shared.configure(
    sdkKey: "<sdk-key>",
    userId: "<user-id>",
    baseURL: "https://<your-host>"
)

let response = try await AbleCreditCore.shared.createNewCase([
    "reference_id": "REF-1001",          // required
    "applicant_id": "CUST-20251017-1234", // required
    "applicant_type": "primary",
    "persona": "Trading",
    "user": ["mobile": "9999999999"],
    "branch": ["id": "ML1348", "name": "Main branch"],
])
let applicationId = try response.data.resolvedApplication().id

// Photo sections configured for this case.
let sections = try await AbleCreditCore.shared.getPhotoForms(caseApplicationId: applicationId)

// Capture a photo with your own camera, then hand the file to the SDK.
// It compresses, geotags, stores and uploads it, and returns the photo's unique id.
let uniqueId = try await AbleCreditCore.shared.processPhoto(AbleCreditPhotoRequest(
    applicationId: applicationId, sectionName: "<section>", tag: "<tag>", photo: fileURL))

// When the visit is done (all files uploaded, required audio and photos present):
try await AbleCreditCore.shared.requestReportGeneration(caseApplicationId: applicationId)
```

Every API throws `AbleCreditError`, whose `code` matches the Android SDK's error codes.

### Recording audio

```swift
AbleCreditCore.shared.startRecording(caseApplicationId: applicationId, callback: self)
// ...
AbleCreditCore.shared.stopRecording()
```

`self` adopts `AbleCreditRecordingCallback` (`onRecordingStarted`, `onRecordingStopped`, `onError`,
and optionally `onAmplitude`). Follow uploads with `setUploadStatusListener(_:)` or
`for await event in AbleCreditCore.shared.uploadEvents()`.

### Bundled screens (product `AbleCredit`)

```swift
import AbleCredit

let config = try AbleCreditFlowConfig(
    target: .existingCase(referenceId: "REF-1001", applicantId: "CUST-20251017-1234"),
    steps: [.recordAudio, .allPhotos, .generateReport],
    listener: self)          // AbleCreditFlowListener
AbleCreditScreens.startCaseFlow(from: viewController, config: config)
```

Targets: `.newCase(payload:)` creates the case first, `.existingCase(referenceId:applicantId:)`
looks it up, `.knownCase(applicationId:)` uses a case already on the device. Single screens:
`AbleCreditScreens.recordAudio(from:caseApplicationId:)` and
`AbleCreditScreens.capturePhotos(from:caseApplicationId:sectionName:)`.

### Objective-C

```objc
@import AbleCreditCore;

ACAbleCredit *sdk = [ACAbleCredit shared];
[sdk configureWithSdkKey:@"<sdk-key>" userId:@"<user-id>" baseURL:@"https://<your-host>"
              completion:^(NSError *error) { /* error.code is the SDK error code */ }];
[sdk createNewCaseWithPayload:@{ @"reference_id": @"REF-1001", @"applicant_id": @"CUST-1" }
                   completion:^(ACCase *c, NSError *error) { NSLog(@"%@", c.applicationId); }];
```

Errors use the domain `com.ablecredit.sdk`. The bundled screens are Swift-only.

### Rules

- The first `configure` with a new SDK key needs internet. Later launches work offline.
- `configure` runs once per app session. Call `clearSdkData()` (e.g. on logout) before
  configuring a different user.
- `referenceId`, `applicantId` and `applicationId` are different identifiers. Store all three.
- A case's photo sections and questions come from the forms stored with that case.
- Report generation is refused while a recording is running or files are still uploading, and
  when required audio or photos are missing.

## App setup

Add to your app's `Info.plist` as needed:

| Key | Why |
|---|---|
| `NSCameraUsageDescription` | Capturing business photos |
| `NSMicrophoneUsageDescription` | Recording the field visit audio |
| `NSLocationWhenInUseUsageDescription` | Geotagging photos and recordings |
| `UIBackgroundModes` → `audio` | Keep recording when the app goes to the background (optional) |

Uploads continue in the background. Forward the system's wake-up to the SDK:

```swift
func application(_ application: UIApplication,
                 handleEventsForBackgroundURLSession identifier: String,
                 completionHandler: @escaping () -> Void) {
    if !AbleCreditCore.shared.handleBackgroundURLSessionEvents(identifier: identifier,
                                                               completionHandler: completionHandler) {
        completionHandler()
    }
}
```

The SDK ships its own privacy manifest (`PrivacyInfo.xcprivacy`); Xcode merges it into your
app's privacy report.

## Versioning

Releases follow semantic versioning. Within a major version no public API is removed or changed
incompatibly, and the minimum iOS version does not change. From `1.0.0` on, published versions are never modified. Versions below `1.0.0` are early access and may change.

## License

Proprietary. See [LICENSE](LICENSE).
