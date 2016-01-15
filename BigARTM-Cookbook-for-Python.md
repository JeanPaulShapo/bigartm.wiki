###  How to infer a model?
```
import artm
batch_vectorizer = artm.BatchVectorizer(data_path=r'D:\Datasets\kos',
                                        data_format='batches')

model = artm.ARTM(num_topics=15,
                  scores=[artm.PerplexityScore(name='s1')],
                  regularizers=[artm.SmoothSparseThetaRegularizer(name='r1', tau=-0.15)])

model.fit_offline(batch_vectorizer=batch_vectorizer,
                       num_collection_passes=3,
                       num_document_passes=5)

print model.score_tracker['s1'].value
```

###  How to load a batch, modify it, and save it back to disk in Python?

```
batch = artm.messages.Batch()
batch_name = '3fd660d9-75e8-48fb-9410-20d734e4235a.batch'
train_folder = 'D:\Datasets\kos'
test_folder = 'D:\Datasets\kos_test'

with open(os.path.join(train_folder, batch_name), "rb") as f:
    batch.ParseFromString(f.read())

# Delete all items except the first one
del batch.item[1:]

with open (os.path.join(test_folder, batch_name), "wb") as f:
    f.write(batch.SerializeToString())
```

### How to classify test batch?
```
test_batch_vectorizer = artm.BatchVectorizer(data_path=r'D:\Datasets\kos_test')
model.transform(test_batch_vectorizer)
```