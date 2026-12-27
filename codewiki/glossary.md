# Glossary

| Term | Meaning |
|---|---|
| SDK key | Credential issued by AbleCredit for `configure`; never commit it |
| Case | A unit of work created via `createNewCase`; holds photos, audio, report |
| referenceId / applicantId / applicationId | Partner-supplied reference, partner-supplied applicant, and AbleCredit-issued case id |
| Headless | Using `AbleCreditCore` without bundled UI |
| Photo section / tag | Configured groupings of photos for a case (`getPhotoForms`) |
| Flow step | `.recordAudio`, `.allPhotos`, `.generateReport` |
| xcframework | Prebuilt binary distributed via GitHub Releases |
