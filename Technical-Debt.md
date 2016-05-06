### Public debt (affects BigARTM APIs)
* Consider protobuf as a requirement, not third-party code that shipped with BigARTM
* ~~Rename C-API calls: `ArtmCopyRequestResultEx` -> `ArtmCopyRequestedObject`, `ArtmCopyRequestResult` -> `ArtmCopyRequestedMessage`~~
* ~~Rename `cpp_client` binary -> `bigartm` (or `bigartm.exe` on Windows)~~
* ~~Change `class_id` -> `namespace`~~ (will not be done)
* ~~Remove all obsolete C-API calls (check [spec.py](https://github.com/bigartm/bigartm/blob/master/python/artm/wrapper/spec.py) for the full list)~~
* ~~Consider refactoring of the message `Batch` (exclude Fields from Items)~~
* ~~Consider removing `ModelConfig` message~~
* ~~Consider removing all protobuf messages marked as obsolete in `messages.proto`~~
* ~~Consider renaming the protobuf fields with similar sence and different names (num_tokens and tokens_count for instance)~~
* ~~Remove ``GetThetaMatrixArgs.topic_index field``~~

### Private (do not affect BigARTM APIs)
* refactor C++ tests