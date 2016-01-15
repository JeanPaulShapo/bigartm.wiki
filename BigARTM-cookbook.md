1. How to load a batch, modify it, and save it back to disk in Python?

```
import artm
batch = artm.messages.Batch()
with open(r'kos/3fd660d9-75e8-48fb-9410-20d734e4235a.batch', "rb") as f:
    batch.ParseFromString(f.read())

# Delete all items except the first one
del batch.item[1:]

with open (r'kos_test/3fd660d9-75e8-48fb-9410-20d734e4235a.batch', "wb") as f:
    f.write(batch.SerializeToString())
```