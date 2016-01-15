###  How to infer a model?
```
import artm
data_path = r'D:\Datasets\kos'
batch_vectorizer = artm.BatchVectorizer(data_path=data_path, data_format='batches')

model_artm = artm.ARTM(num_topics=15,
                       scores=[artm.PerplexityScore(name='PerplexityScore')],
                       regularizers=[artm.SmoothSparseThetaRegularizer(name='SparseTheta', tau=-0.15)])

model_artm.fit_offline(batch_vectorizer=batch_vectorizer,
                       num_collection_passes=3,
                       num_document_passes=5)
print model_artm.score_tracker['PerplexityScore'].value
```

###  How to load a batch, modify it, and save it back to disk in Python?

```
batch = artm.messages.Batch()
with open(r'kos/3fd660d9-75e8-48fb-9410-20d734e4235a.batch', "rb") as f:
    batch.ParseFromString(f.read())

# Delete all items except the first one
del batch.item[1:]

with open (r'kos_test/3fd660d9-75e8-48fb-9410-20d734e4235a.batch', "wb") as f:
    f.write(batch.SerializeToString())
```