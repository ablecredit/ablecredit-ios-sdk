# Headless case, photo and report flow

As an app developer, I want to build my own UI on the core API.

1. `configure(...)`
2. `createNewCase(payload)` then `response.data.resolvedApplication().id` gives the application id
3. `getPhotoForms(caseApplicationId:)` lists sections
4. `processPhoto(AbleCreditPhotoRequest(...))` per photo; optional `startRecording`/`stopRecording`
5. Watch uploads via `uploadEvents()`
6. `requestReportGeneration(caseApplicationId:)` once uploads finish and required audio/photos exist

Note: `referenceId`, `applicantId`, `applicationId` are distinct; store all three. Source: `README.md`.
