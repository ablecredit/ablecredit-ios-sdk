# Overview

The AbleCredit iOS SDK is a Swift Package (iOS 15+, Xcode 15+, tools 5.9) for creating cases, capturing business photos and audio, and generating reports in partner apps. Version 0.0.3, early access (`Package.swift`, `README.md`).

This repo is a distribution shell. Implementation is private; it ships as two prebuilt binary frameworks plus one small source target. License is proprietary (`LICENSE`).

```mermaid
flowchart LR
  App[Partner app] --> U[AbleCredit umbrella]
  U --> C[AbleCreditCore xcframework]
  U --> I[AbleCreditUI xcframework]
  App -.headless.-> C
  C --> S[(AbleCredit server)]
```
