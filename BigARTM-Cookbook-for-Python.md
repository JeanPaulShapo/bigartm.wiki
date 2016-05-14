###  How to infer a model?
```python
import artm
batch_vectorizer = artm.BatchVectorizer(data_path=r'D:\Datasets\kos',
                                        data_format='batches')
dictionary = artm.Dictionary(data_path=r'D:\Datasets\kos')
model = artm.ARTM(num_topics=15,
                  num_document_passes=5,
                  dictionary=dictionary,
                  scores=[artm.PerplexityScore(name='s1')],
                  regularizers=[artm.SmoothSparseThetaRegularizer(name='r1', tau=-00.0015)])

model.fit_offline(batch_vectorizer=batch_vectorizer,
                  num_collection_passes=3)

print model.score_tracker['s1'].value
```

###  How to load a batch, modify it, and save it back to disk in Python?

```python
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

### How to get n_dw from the batch?
See [here](<https://github.com/bigartm/bigartm/wiki/Docs:-Concepts#batch-and-format-of-the-collection>) for further description of the batch format.
```python
for item in batch.item:
   for (token_id, token_weight) in zip(item.token_id, item.token_weight):
      token = batch.token(token_id)
      class_id = batch.class_id(token_id)   # if you need the modality of the token
      # now (token, class_id, token_weight)
      # gives you everything you need to know about tokens of the item
```

### How to change the weight of arbitrary class (modality)?
```python
# Simple, but wrong approach
model.class_ids['class_id'] = new_class_weight

# Right approach
temp_class_weights = model.class_ids
temp_class_weights['class_id'] = new_class_weight
model.class_ids = temp_class_weights
```

### How to classify test batch?
```python
test_batch_vectorizer = artm.BatchVectorizer(data_path=r'D:\Datasets\kos_test')
model.transform(test_batch_vectorizer)
```

### How to classify test batch by your own code (including smooth theta regularizer)
```python
import numpy as np
def find_and_print_theta(batch, phi):
    for item in batch.item:
        field = item.field[0]
        theta = np.ones((1, topic_size)) / topic_size

        for i in xrange(iterationForDocument):
            ntd = np.zeros((1, topic_size))

            # use field.token_count for old batches (if token_weight is empty)
            for token_id, token_weight in zip(field.token_id, field.token_weight):
                token = batch.token[token_id]

                if token not in phi.index:
                    continue
                pwt = phi[token:token].values[0,:]

                zw = sum(sum(theta * pwt))
                if zw == 0:
                    continue
                a = token_weight / zw
                ntd = ntd + a * pwt

            theta = theta * ntd
            theta = theta + alpha
            theta = np.maximum(theta, 0)
            theta = theta / sum(sum(theta))
        print theta
```

How to input batches via memory?
================================
* Батчи загружаются в библиотеку с помощью метода `ImportBatches`. Он принимает сообщение `ImprotBatchesArgs`, которое просто перечисляет все батчи, которые нужно загрузить. Можно загружать батчи по одному или по несколько штук за раз - в моем примере они загружаются по одному.
* Батчи идентифицируются своими `batch.id`. Их нужно передать методу `ARTM.fit_offline` как будто бы эти `id` --- это пути к батчам. В python-интерфейсе это не предусмотрено, но можно обмануть `BatchVectorizer` -- т.е. очистить его `_batch_list`, и руками указать там нужный нам список идентификаторов батчей. Заодно нужно очистить `batch_vectorizer._weights`, или указать там вектор весов батчей.

```python
model = artm.ARTM(...)

// use whatever settings for batch vectorizer - we'll hack it later
batch_vectorizer = artm.BatchVectorizer(...) 
batch_vectorizer._batches_list = []
batch_vectorizer._weights = None

for my_batch in my_batches:
   import_batches_args = artm.messages_pb2.ImportBatchesArgs
   import_batches_args.batch.append(my_batch)
   batch_vectorizer._batches_list += my_batch.id()
   model.master.ImportBatches(import_batches_args)
model.fit_offline(batch_vectorizer)
```

### How to interrupt fitting model after each batch?
```python
from artm.batches_utils import Batch
class MyBatchVectorizer(object):
    def __init__(self, batch_filename, data_path, batch_size):
        self.data_path = data_path
        self.batch_size = batch_size
        self._batch_filename = [Batch(batch_filename)]
        self._batches_list = [Batch(batch_filename)]
        self._weights = [1.0]

    @property
    def batches_list(self):
        return self._batches_list

    @property
    def weights(self):
        return self._weights

    @property
    def num_batches(self):
        return len(self._batches_list)
    
data_path = ...
batch_size = ...
batch_filenames = glob.glob(os.path.join(data_path, '*.batch'))
    
model_artm = artm.ARTM(...)

for batch in batch_filenames:
    model_artm.fit_online(MyBatchVectorizer(batch, data_path, batch_size))
```