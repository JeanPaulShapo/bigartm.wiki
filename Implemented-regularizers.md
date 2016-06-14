# Implemented regularizers

This page describes the features and cases of usage of the regularizers, that have already been implemented in the core of BigARTM library. Detailed description of parameters of the regularizers in the Python API can be seen [here](http://docs.bigartm.org/en/stable/python_interface/regularizers.html).

## Smooth/sparse Phi

ToDo(MelLain)

#### M-step formula:

p_wt \propto (n_wt + tau * f(p_wt) * dict[w])

#### Description:

This regularizer provides an opportunity to smooth or to sparse subsets of topics using any specified distribution. It will be useful in next cases:

- smooth or sparse all topics using uniform distribution;
- sparse one set of topic and smooth another set (two regularizers are necessary);
- use smoothing or sparsing with given distribution;
- deal only only with given modality;

To control the type of the distribution over tokens one can use the dictionary ('dict'), and the function ('f'). 'dict' is an object of Dictionary class, containing list with all unique tokens and corresponding list of values, which can be specified by the user. These values are 'dict[w]'. 'f' is a transform function, the derivative of the function under the KL-divergence in the source formula of the regularizer.

If the dictionary is not specified, all values will be 1. If is specified, and there's no value for the token in it, the token will be skipped. The 'f' is const 1 by default.

#### Usage: 

## Smooth/sparse Theta

ToDo(MelLain)

#### M-step formula: 

#### Description: 

#### Usage: 

## Decorrelator Phi

ToDo(MelLain)

#### M-step formula: 

#### Description: 

#### Usage: 

## Label regularization Phi

ToDo(MelLain)

#### M-step formula: 

#### Description: 

#### Usage: 

## Specified sparse Phi

ToDo(MelLain)

#### M-step formula: 

#### Description: 

#### Usage: 

## Improve coherence Phi

ToDo(MelLain)

#### M-step formula: 

#### Description: 

#### Usage: 

## Smooth Ptdw regularizer

ToDo(AnyaP)

#### M-step formula: 

#### Description: 

#### Usage: 

## Topic selection Theta

ToDo(MelLain)

#### M-step formula: 

#### Description: 

#### Usage: 