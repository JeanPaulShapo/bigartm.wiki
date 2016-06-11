This manual describes all necessary steps you need to proceed to create your own regularizer in the core of BigARTM library. We assume you are now in the root directory of BigARTM. The Google Protocol Buffers technology will be used, so we also assume you familiar with it. The instructions will be forwarded with corresponding examples of two regularizers, one per matrix (New Regulrizer Phi and New regularizer Theta).

# General steps

## Edit protobuf messages

- Open ``src/artm/messages.proto`` file and find there the ``RegularizerType`` message. As you can see, this enum contains all BigARTM regularizers. Add constants for your regularizer (save the natural numeric order, 14 and 15 is an example in case when the last constant is 13):

```
enum RegularizerType {
  RegularizerType_SmoothSparseTheta = 0;
  RegularizerType_SmoothSparsePhi = 1;
  RegularizerType_DecorrelatorPhi = 2;
  ...
  RegularizerType_NewRegularizerPhi = 14;
  RegularizerType_NewRegularizerTheta = 15;
```

- In the same file you need to define the configuration of your regularizer. It should contain any meta-data your regularizer will use in it's work. You can see the messages for other regularizers, but in general any regularizer has ``topic_name`` field, that contains the names of topics, the regularizer will deal with. Regularizers of Phi matrix usually have ``class_id`` field, that can be an array (and then it denotes all modalities, which tokens will be regularized) or single string (the name of one modality to be regularized). Phi regularizers usually also contains ``dictionary_name`` parameter, because dictionaries are often contain useful information. Theta regularizers should contain ``alpha_iter`` parameter, that denotes the additional multipliers for regularization addition r_wt. It is an array with length equal to the number of document passes, and helps to change the influence of the regularizer on each pass through the document in a special way.

Your messages can have the following form:

```
message NewRegularizerPhiConfig {
  repeated string topic_name = 1;
  repeated string class_id = 2;
  optional string dictionary_name = 3;
  ...
}

message NewRegularizerThetaConfig {
  repeated string topic_name = 1;
  repeated float alpha_iter = 2;
  ...
}
```

- You may use the following command to compile messages.proto ([see this](http://bigartm.readthedocs.io/en/stable/devguide.html#compiling-proto-files-on-windows) for details):
```
.\protoc.exe --cpp_out=. --python_out=. .\artm\messages.proto
```

Alternatively, we recommend you to build re-project Visual Studio or Linux, and this step will be proceeded automatically. The only recommendation is to remove the old ``messages_pb2.py`` file from the ``python/artm/wrapper`` directory.

## Edit core files and utilities

- The regularizers are the part of C++ core, so you need to create .h and .cc files for you regularizer and store them in the ``src/artm/regularizers`` directory. We recommend you to use ``smooth_sparse_phi.h`` and ``smooth_sparse_phi.cc`` (or ``smooth_sparse_theta.h`` and ``smooth_sparse_theta.cc`` respectively) as an example. We will talk about the content of these files in next sections.

- In the head of file ``src/artm/core/instance.cc`` include file of your new regularizer:
```
#include "artm/regularizer_interface.h"
#include "artm/regularizer/decorrelator_phi.h"
#include "artm/regularizer/multilanguage_phi.h"
#include "artm/regularizer/smooth_sparse_theta.h"
...
#include "artm/regularizer/new_regularizer_phi.h"
#include "artm/regularizer/new_regularizer_theta.h"

#include "artm/score/items_processed.h"
#include "artm/score/sparsity_theta.h"
...
```

- There is a switch/case statement in the same file in a need of expansion: 
```
  switch (regularizer_type) {
    case artm::RegularizerType_SmoothSparseTheta: {
      CREATE_OR_RECONFIGURE_REGULARIZER(::artm::SmoothSparseThetaConfig,
                                        ::artm::regularizer::SmoothSparseTheta);
      break;
    }

    case artm::RegularizerType_SmoothSparsePhi: {
      CREATE_OR_RECONFIGURE_REGULARIZER(::artm::SmoothSparsePhiConfig,
                                        ::artm::regularizer::SmoothSparsePhi);
      break;
    }

    ...

    case artm::RegularizerType_NewRegularizerPhi: {
      CREATE_OR_RECONFIGURE_REGULARIZER(::artm::NewRegularizerPhiConfig,
                                        ::artm::regularizer::NewRegularizerPhi);
      break;

    case artm::RegularizerType_NewRegularizerTheta: {
      CREATE_OR_RECONFIGURE_REGULARIZER(::artm::NewRegularizerThetaConfig,
                                        ::artm::regularizer::NewRegularizerTheta);
      break;
    }
```

- Modify file ``src/artm/CMakeLists.txt``:
```
	regularizer/decorrelator_phi.cc
	regularizer/decorrelator_phi.h
	regularizer/multilanguage_phi.cc
	regularizer/multilanguage_phi.h
	regularizer/smooth_sparse_phi.cc
	regularizer/smooth_sparse_phi.h
        ...
	regularizer/new_regularizer_phi.cc
	regularizer/new_regularizer_phi.h
	regularizer/new_regularizer_theta.cc
	regularizer/new_regularizer_theta.h
```

- Proceed the same operation with ``utils/cpplint_files.txt``

## General changes in Python API

- Edit ``python/artm/wrapper/constants.py`` to reflect the changes made to ``enum RegularizerType`` in ``messages.proto``:
```
 RegularizerType_SmoothSparseTheta = 0
 RegularizerType_SmoothSparsePhi = 1
 ...
 RegularizerType_NewRegularizerPhi = 14
 RegularizerType_NewRegularizerTheta = 15
```

- Update ``_regularizer_type`` in ``python/artm/master_component.py`` with something like this:
```
def _regularizer_type(config):
    if isinstance(config, messages.SmoothSparseThetaConfig):
        return constants.RegularizerType_SmoothSparseTheta
    
    ...

    elif isinstance(config, messages.NewRegularizerPhiConfig):
        return constants.RegularizerType_NewRegularizerPhi

    elif isinstance(config, messages.NewRegularizerThetaConfig):
        return constants.RegularizerType_NewRegularizerTheta
```

- You need to add class-wrapper for your regularizer into the ``python/artm/regularizers.py``. Note, that the Phi regularizer should be inherited from the ``BaseRegularizerPhi``, and Theta one from ``BaseRegularizerTheta``. Use any other class as an example. Note, that these two classes and ``BaseRegularizer`` has pre-defined fields with properties and setters. Don't repeat these fields and add warning methods for ones that doesn't appear in your regularizer:

```
    @property
    def class_ids(self):
        raise KeyError('No class_ids parameter')

...
    @class_ids.setter
    def class_ids(self, class_ids):
        raise KeyError('No class_ids parameter')
```

Also take into consideration the notation of parameters naming (for example, class_ids is a list, and class_id is a scalar). Learn attentively other classes and don't forget to write the doc-strings in the same format.

- You may need to run
```
python setup.py build
python setup.py install
```
for the changes to take effect.

# Phi regularizer C++ code

# Theta regularizer C++ code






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
