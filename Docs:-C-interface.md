This pages describes low-level API of BigARTM, exposed via `extern C` methods.

```
int ArtmParseCollection(int length, const char* args);

int ArtmCreateMasterModel(int length, const char* args);
int ArtmReconfigureMasterModel(int master_id, int length, const char* args);
int ArtmRequestMasterComponentInfo(int master_id, int length, const char* args);
int ArtmDisposeMasterComponent(int master_id);


int ArtmGatherDictionary(int master_id, int length, const char* args);
int ArtmFilterDictionary(int master_id, int length, const char* args);
int ArtmImportDictionary(int master_id, int length, const char* args);
int ArtmExportDictionary(int master_id, int length, const char* args);
int ArtmCreateDictionary(int master_id, int length, const char* args);
int ArtmRequestDictionary(int master_id, int length, const char* args);
int ArtmDisposeDictionary(int master_id, const char* dictionary_name);

int ArtmImportBatches(int master_id, int length, const char* import_batches_args);
int ArtmDisposeBatch(int master_id, const char* batch_name);

int ArtmFitOfflineMasterModel(int master_id, int lenght, const char* args);
int ArtmFitOnlineMasterModel(int master_id, int lenght, const char* args);
int ArtmDisposeModel(int master_id, const char* model_name);

int ArtmRequestTopicModel(int master_id, int length, const char* args);
int ArtmRequestTopicModelExternal(int master_id, int length, const char* args);
int ArtmRequestThetaMatrix(int master_id, int length, const char* args);
int ArtmRequestThetaMatrixExternal(int master_id, int length, const char* args);
int ArtmRequestTransformMasterModel(int master_id, int length, const char* args);
int ArtmRequestTransformMasterModelExternal(int master_id, int length, const char* args);


int ArtmResetCache(int master_id, int length, const char* args);




int ArtmInitializeModel(int master_id, int length, const char* args);
int ArtmExportModel(int master_id, int length, const char* args);
int ArtmImportModel(int master_id, int length, const char* args);
int ArtmAttachModel(int master_id, int length, const char* args,
                    int address_length, char* address);


int ArtmRequestScore(int master_id, int length, const char* args);


const char* ArtmGetLastErrorMessage();
```

Undocumented functionality
==========================

```
int ArtmCreateMasterComponent(int length, const char* args);
int ArtmDuplicateMasterComponent(int master_id, int length, const char* args);
int ArtmReconfigureMasterComponent(int master_id, int length, const char* args);

int ArtmRequestProcessBatches(int master_id, int length, const char* args);
int ArtmRequestProcessBatchesExternal(int master_id, int length, const char* args);
int ArtmAsyncProcessBatches(int master_id, int length, const char* args);
int ArtmMergeModel(int master_id, int length, const char* args);
int ArtmRegularizeModel(int master_id, int length, const char* args);
int ArtmNormalizeModel(int master_id, int length, const char* args);

int ArtmAwaitOperation(int operation_id, int length, const char* args);
```