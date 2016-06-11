This manual describes all necessary steps you need to proceed to create your own regularizer in the core of BigARTM library. We assume you are now in the root directory of BigARTM. The Google Protocol Buffers technology will be used, so we also assume you familiar with it. The instructions will be forwarded with corresponding examples of two regularizers, one per matrix (New Regulrizer Phi and New regularizer Theta).

# General steps

## Edit protobuf messages

- Open src/artm/messages.proto file and find there the ``RegularizerConfig`` message and a enum ``Type`` in it. As you can see, this enum contains all BigARTM regularizers. Add constants for your regularizer:

```
message RegularizerConfig {
    enum Type {
```

## Implementation

You need to create a class implementing the ``RegularizeThetaAgent`` interface (e.g., ``MyCustomThetaAgent``) and a class implementing ``RegularizerInterface`` interface (e.g., ``MyCustomThetaAgentsFactory``).

In the ``MyCustomThetaAgentsFactory`` class you need to define a ``CreateRegularizeThetaAgent`` method, which checks arguments and does some initialization work. This method will be called every outer iteration, once for every batch. 

In the ``MyCustomThetaAgent`` class you need to define an ``Apply`` method, which takes the (unnormalized) probability distribution ``p(t|d)`` for a given ``d`` and transforms it in a some way (e.g. by adding a constant). This method will be called every inner iteration, once for every document in this batch (``inner_iter * batch_size`` times in total).

For an example, take a look at ``smooth_sparse_theta.cc``.

Note that handling ``tau`` is your responsibility: your code is assumed to be of form ``theta[topic_id] += tau * x`` instead of just ``theta[topic_id] += x``. This allows for greater flexibility: for example, you can set the ``tau %`` of lowest values to zero (and, in fact, ``specified_sparse_phi.cc`` implements this).

Then, in order to integrate your regularizer into BigARTM, you should do the following.

## Editing messages.proto
You need to add new message, representing config of your regularizer:
```
message MyCustomThetaConfig {
  // parameters of your custom regularizer
}
```
Also, you need to expand ``enum RegularizerType`` like so:
```
enum RegularizerType {
  RegularizerType_SmoothSparseTheta = 0;
  RegularizerType_SmoothSparsePhi = 1;
  ...
  RegularizerType_TopicSelectionTheta = n;
  RegularizerType_MyCustomTheta = n+1;
  RegularizerType_Unknown = 9999;
}
```
You may use the following command to compile messages.proto ([see this](http://bigartm.readthedocs.io/en/stable/devguide.html#compiling-proto-files-on-windows) for details):
```
.\protoc.exe --cpp_out=. --python_out=. .\artm\messages.proto
```
Alternatively, use Visual Studio or Linux.

## Edit Python files
You need to make following changes:

Edit `constants.py` to reflect the changes made to `enum RegularizerType` in `messages.proto`:
```
 RegularizerType_SmoothSparseTheta = 0
 RegularizerType_SmoothSparsePhi = 1
 ...
 RegularizerType_MyCustomTheta = n+1
```
Add your regularizer to ``regularizers.py``. It should look like this, but with your parameters:
```
 class MyCustomThetaRegularizer(BaseRegularizerTheta):
    _config_message = messages.MyCustomThetaConfig
    _type = const.RegularizerType_MyCustomTheta

    def __init__(self, name=None, tau=1.0, config=None):
    """ my docstring """
        BaseRegularizerTheta.__init__(...)
```
Finally, update ``_regularizer_type`` in ``master_component.py`` with something like this:
```
def _regularizer_type(config):
    if isinstance(config, messages.SmoothSparseThetaConfig):
        return constants.RegularizerType_SmoothSparseTheta
    ...
    elif isinstance(config, messages.MyCustomThetaConfig):
        return constants.RegularizerType_MyCustomTheta
```
You may need to run
```
python setup.py build
python setup.py install
```
for the changes to take effect.

## Editing C code
Finally, there is a switch/case statement in ``instance.cc`` in a need of expansion: 
```
   // add here new case if adding new regularizer
  switch (regularizer_type) {
    ...
    case artm::RegularizerType_MyCustomTheta: {
      CREATE_OR_RECONFIGURE_REGULARIZER(::artm::MyCustomThetaConfig,
                                        ::artm::regularizer::MyCustomThetaAgentsFactory);
      break;
    }
```

