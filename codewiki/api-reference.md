# API Reference

Public Swift API as documented in `README.md`. Source is in the private repo; signatures below are only those shown in the README.

## AbleCreditCore (headless)
| API | Purpose |
|---|---|
| `AbleCreditCore.shared.configure(sdkKey:userId:baseURL:)` | One-time setup per session (async throws) |
| `createNewCase(_ payload)` | Create a case; required keys `reference_id`, `applicant_id` |
| `getPhotoForms(caseApplicationId:)` | Photo sections configured for the case |
| `processPhoto(AbleCreditPhotoRequest)` | Compress, geotag, store, upload; returns unique photo id |
| `startRecording(caseApplicationId:callback:)` / `stopRecording()` | Audio capture; callback is `AbleCreditRecordingCallback` |
| `setUploadStatusListener(_:)` / `uploadEvents()` | Upload progress (callback or AsyncSequence) |
| `requestReportGeneration(caseApplicationId:)` | Refused while recording, uploading, or required media missing |
| `handleBackgroundURLSessionEvents(identifier:completionHandler:)` | Forward from app delegate; returns Bool |
| `clearSdkData()` | Call on logout before configuring another user |

## AbleCredit (bundled screens, Swift only)
| API | Purpose |
|---|---|
| `AbleCreditFlowConfig(target:steps:listener:)` | Flow config; steps `.recordAudio`, `.allPhotos`, `.generateReport`; listener `AbleCreditFlowListener` |
| Targets | `.newCase(payload:)`, `.existingCase(referenceId:applicantId:)`, `.knownCase(applicationId:)` |
| `AbleCreditScreens.startCaseFlow(from:config:)` | Full flow |
| `AbleCreditScreens.recordAudio(from:caseApplicationId:)` | Single screen |
| `AbleCreditScreens.capturePhotos(from:caseApplicationId:sectionName:)` | Single screen |

## Objective-C
`ACAbleCredit.shared` with `configureWithSdkKey:userId:baseURL:completion:` and `createNewCaseWithPayload:completion:` (returns `ACCase`).
