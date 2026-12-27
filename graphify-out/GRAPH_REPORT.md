# Graph Report - ablecredit-ios-sdk  (2026-12-27)

## Corpus Check
- Corpus is ~1,008 words - fits in a single context window. You may not need a graph.

## Summary
- 29 nodes · 29 edges · 7 communities (3 shown, 4 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 1 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- README.md: AbleCredit iOS SDK
- README.md: AbleCreditCore (headless API)
- README.md: AbleCredit product (bundled screens + co
- Sources/AbleCredit: Exports.swift
- Package.swift: Package.swift
- README.md: AbleCreditError
- README.md: startRecording / stopRecording

## God Nodes (most connected - your core abstractions)
1. `AbleCreditCore (headless API)` - 13 edges
2. `AbleCredit product (bundled screens + core)` - 3 edges
3. `AbleCreditScreens` - 2 edges
4. `AbleCreditFlowConfig` - 2 edges
5. `AbleCreditError` - 2 edges
6. `requestReportGeneration` - 2 edges
7. `startRecording / stopRecording` - 2 edges
8. `handleBackgroundURLSessionEvents` - 2 edges
9. `App setup (Info.plist permissions, privacy manifest)` - 2 edges
10. `SDK usage rules` - 2 edges

## Surprising Connections (you probably didn't know these)
- `AbleCredit iOS SDK` --references--> `AbleCredit product (bundled screens + core)`  [EXTRACTED]
  README.md → README.md  _Bridges community 0 → community 2_
- `AbleCredit iOS SDK` --references--> `AbleCreditCore (headless API)`  [EXTRACTED]
  README.md → README.md  _Bridges community 0 → community 1_
- `AbleCredit product (bundled screens + core)` --references--> `AbleCreditCore (headless API)`  [EXTRACTED]
  README.md → README.md  _Bridges community 1 → community 2_
- `AbleCreditCore (headless API)` --references--> `AbleCreditError`  [EXTRACTED]
  README.md → README.md  _Bridges community 1 → community 5_
- `AbleCreditCore (headless API)` --references--> `startRecording / stopRecording`  [EXTRACTED]
  README.md → README.md  _Bridges community 1 → community 6_

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Headless case, photo and report flow** — readme_configure, readme_createnewcase, readme_getphotoforms, readme_processphoto, readme_requestreportgeneration [EXTRACTED 1.00]

## Communities (7 total, 4 thin omitted)

### Community 0 - "README.md: AbleCredit iOS SDK"
Cohesion: 0.25
Nodes (6): AbleCredit iOS SDK, App setup (Info.plist permissions, privacy manifest), handleBackgroundURLSessionEvents, Installation (SPM, Xcode, manual xcframework), requestReportGeneration, manual-sdk-ios-client sample project

### Community 1 - "README.md: AbleCreditCore (headless API)"
Cohesion: 0.25
Nodes (8): AbleCreditCore (headless API), clearSdkData, configure(sdkKey:userId:baseURL:), createNewCase, getPhotoForms, Objective-C API (ACAbleCredit), processPhoto, Upload status listener / uploadEvents

### Community 2 - "README.md: AbleCredit product (bundled screens + co"
Cohesion: 0.50
Nodes (4): AbleCredit product (bundled screens + core), AbleCreditFlowConfig, AbleCreditScreens, Flow case targets (newCase, existingCase, knownCase)

## Knowledge Gaps
- **15 isolated node(s):** `PackageDescription`, `AbleCreditCore`, `AbleCreditUI`, `AbleCreditRecordingCallback`, `configure(sdkKey:userId:baseURL:)` (+10 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 17 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `AbleCreditCore (headless API)` connect `README.md: AbleCreditCore (headless API)` to `README.md: AbleCredit iOS SDK`, `README.md: AbleCredit product (bundled screens + co`, `README.md: AbleCreditError`, `README.md: startRecording / stopRecording`?**
  _High betweenness centrality (0.527) - this node is a cross-community bridge._
- **What connects `PackageDescription`, `AbleCreditCore`, `AbleCreditUI` to the rest of the system?**
  _15 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `AbleCredit iOS SDK` connect `README.md: AbleCredit iOS SDK` to `README.md: AbleCreditCore (headless API)`, `README.md: AbleCredit product (bundled screens + co`?**
  _High betweenness centrality (0.226) - this node is a cross-community bridge._
- **Why does `AbleCredit product (bundled screens + core)` connect `README.md: AbleCredit product (bundled screens + co` to `README.md: AbleCredit iOS SDK`, `README.md: AbleCreditCore (headless API)`?**
  _High betweenness centrality (0.159) - this node is a cross-community bridge._