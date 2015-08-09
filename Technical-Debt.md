* Rename `cpp_client` binary -> `bigartm` (or `bigartm.exe` on Windows)
* Consider protobuf as a requirement, not third-party code that shipped with BigARTM
* Change `class` -> `namespace`
* Rename C-API calls: `ArtmRequestResultEx` -> `ArtmCopyRequestedObject`, `ArtmRequestResult` -> `ArtmCopyRequestedMessage`
* Consider refactoring of the message `Batch`
