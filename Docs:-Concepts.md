Batch
=====

`Batch` is an internal BigARTM's representation of the input data. Each batch contains one or more documents (`Items`), plus a list of all distinct words (`Tokens`) that occur within the batch. This is done for performance reasons, to avoid duplicating the actual string token in each item. Each `Item` is always persisted as a part a certain batch, so in the item it is enough to enumerate the indices from `Batch.token` field.

```
message Batch {
  repeated string token = 1;
  repeated string class_id = 2;
  repeated Item item = 3;
  optional string description = 4;
  optional string id = 5;
}
```

where `Item` represents a single document from your collection, and is defined by the following message:
```
message Item {
  optional int32 id = 1;
  optional string title = 2;
  repeated int32 token_id = 3;
  repeated float token_weight = 4;
}
```

class_id
========

