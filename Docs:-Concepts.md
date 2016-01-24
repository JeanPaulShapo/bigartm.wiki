Batch
=====

`Batch` is an internal BigARTM's representation of the input data.
```
message Batch {
  repeated Item item = 1;
  optional string id = 2;
  repeated string token = 3;
  repeated string class_id = 4;
  optional string description = 5;
}

message Item {
  optional int32 id = 1;
  optional string title = 2;
  repeated int32 token_id = 3;
  repeated float token_weight = 4;
}
```

Each batch contains one or more documents (`Items`), typically between 100 and 10000 items per batch. To represent items efficiently each Batch contains a list of all distinct words (`Tokens`) that occur across all items from the batch. Then in the item it is enough to enumerate the indices from `Batch.token` field.

Each batch is stored in a separate file on disk as serialized Protobuf message. There are APIs that allow BigARTM to stream batches from disk, and also APIs that can load batches into memory once to perform multiple scans.

class_id
========

