# Integrate with bundled screens

As an app developer, I want a ready-made case flow so that I ship quickly.

1. Add package product `AbleCredit` (SPM, Xcode, or manual xcframeworks).
2. Add Info.plist permission texts; forward background URL session events.
3. `configure(sdkKey:userId:baseURL:)` at app start.
4. Build `AbleCreditFlowConfig` (target + steps + listener) and call `AbleCreditScreens.startCaseFlow(from:config:)`.
5. On logout: `clearSdkData()`.

Test on a real device (simulator lacks camera/audio). Source: `README.md`.
