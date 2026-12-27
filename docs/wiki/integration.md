# Integration guide

Condensed from `README.md`.

1. Obtain an SDK key, user id, and base URL (origin only) from AbleCredit.
2. Add the package `https://github.com/ablecredit/ablecredit-ios-sdk` (product `AbleCredit` or `AbleCreditCore`), or drop the xcframeworks in manually with Embed & Sign.
3. Info.plist: `NSCameraUsageDescription`, `NSMicrophoneUsageDescription`, `NSLocationWhenInUseUsageDescription`; optional `UIBackgroundModes` audio.
4. Call `configure(sdkKey:userId:baseURL:)` once at launch (first use of a new key needs internet).
5. Forward `handleEventsForBackgroundURLSession` to `handleBackgroundURLSessionEvents(identifier:completionHandler:)`.
6. Start the bundled flow or use the headless API.
7. On logout call `clearSdkData()`.

Constraints: report generation is refused during recording, pending uploads, or missing required media. Test on a device. A sample app: `ablecredit/manual-sdk-ios-client`.
