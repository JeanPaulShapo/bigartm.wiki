1. How to load and save a batch from disk in Python?

```
import artm
batch = artm.messages.Batch()
with open(r'D:\Datasets\kos\3fd660d9-75e8-48fb-9410-20d734e4235a.batch', "rb") as f:
    batch.ParseFromString(f.read())

del batch.item[1:]

with open (r'D:\Datasets\kos_test\3fd660d9-75e8-48fb-9410-20d734e4235a.batch', "wb") as f:
    f.write(batch.SerializeToString())
```