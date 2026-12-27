# C4 Level 1: System Context

```mermaid
C4Context
  title AbleCredit iOS SDK - System Context
  Person(dev, "Partner iOS developer", "Integrates the SDK")
  Person(agent, "Field agent", "Uses partner app to capture photos and audio")
  System(sdk, "AbleCredit iOS SDK", "Swift Package: cases, media capture, report requests")
  System_Ext(app, "Partner iOS app", "Hosts the SDK")
  System_Ext(server, "AbleCredit server", "Cases, forms, uploads, reports")
  System_Ext(gh, "GitHub Releases", "Hosts xcframework zips")
  Rel(dev, sdk, "Adds via Swift Package Manager")
  Rel(agent, app, "Uses")
  Rel(app, sdk, "Imports")
  Rel(sdk, server, "HTTPS, baseURL + SDK key")
  Rel(sdk, gh, "Binaries fetched at build time")
```
