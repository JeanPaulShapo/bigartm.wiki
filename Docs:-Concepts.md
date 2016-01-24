Batch
=====

`Batch` is an internal BigARTM's representation of the input data. Each batch contains one or more documents (`Items`), typically between 100 and 10000 items per batch. An easy way to create batches is to prepare a textual input in one of BigARTM [formats](http://docs.bigartm.org/en/latest/formats.html), and then use an `ArtmParseCollection` to convert it into batches. Input formats assume that the original collection is already tokenized, lemmatized, cleaned from non-textual artifacts, etc. A good examples of the input data can be found on [Downloads](http://docs.bigartm.org/en/latest/download.html) page.

It is also possible to generate batches manually, save and load them from disk. The batch is defined by the following Protobuf message:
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

Fields `Item.
`Item.id` is an optional identifier of an item, `Item.title` is an optional title of an item (optional field).

`Item.token_id` and `Item.token_weight` are repeated fields of the same length that give the number of occurrences of all terms in the item.

The input data typically comes in Bag-of-word representation, for example as a set of triples `doc_id, word_id, tf`, where `doc_id` is an ID of the document, `word_id` is an id of a term from the document, and `tf` is the number of occurrences of the term in the document.

The format described above represents each term as a assume that there is a global dictionary, 
To represent items efficiently each Batch contains a list of all distinct words (`Tokens`) that occur across all items from the batch. Then in the item it is enough to enumerate the indices from `Batch.token` field.


. There are APIs that allow BigARTM to stream batches from disk, and also APIs that can load batches into memory once to perform multiple scans.

class_id
========

