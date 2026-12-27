# C4 Level 2: Containers

```mermaid
C4Container
  title AbleCredit iOS SDK - Containers
  Person(dev, "Partner iOS developer")
  System_Boundary(pkg, "ablecredit-ios-sdk Swift Package") {
    Container(umb, "AbleCredit", "Swift source target", "Re-exports Core and UI (Exports.swift)")
    Container(ui, "AbleCreditUI", "Binary xcframework", "Bundled screens, AbleCreditScreens")
    Container(core, "AbleCreditCore", "Binary xcframework", "Headless API: configure, cases, photos, audio, uploads")
  }
  System_Ext(server, "AbleCredit server", "Backend API")
  System_Ext(gh, "GitHub Releases 0.0.3", "Zip + checksum")
  Rel(dev, umb, "import AbleCredit")
  Rel(dev, core, "import AbleCreditCore (headless)")
  Rel(umb, core, "@_exported import")
  Rel(umb, ui, "@_exported import")
  Rel(ui, core, "Uses (inferred)")
  Rel(core, server, "HTTPS")
  Rel(pkg, gh, "Downloads binaries")
```

Note: the UI-to-Core dependency is inferred from the README (bundled screens + core); the binaries were not inspected.
