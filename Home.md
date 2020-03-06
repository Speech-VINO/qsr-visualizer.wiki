# **QSR Visualizer**

The expressive power (and consequently the computational complexity) of the combined spatio-temporal formalisms obviously depends on three parameters:

1. the expressivity of the spatial component
2. the expressivity of the temporal component, and
3. the interaction between the two components allowed in the combined logic

[David Gabelaia et. al. 2005](https://www.aaai.org/Papers/JAIR/Vol23/JAIR-2305.pdf)

The paper states, if there exists a topological model, M, then it should have been formed by the algebra described by RCC (Region Connection Calculus). [QSR library](https://qsrlib.readthedocs.io/en/latest/) is a unique tool that can compute the Allen's Interval Algebra (AIA) temporal logics. 

In statistics, given the model, we are able to predict the data within a given universal set. To assist the OpenVINO's Intermediate Representation (IR) Model, bespoke statistical models define the spatio-temporal formalisms required for various use cases. An example of the use case transforming one digit to another digit using a Gaussian noise vector of size `100` units with [Simple GAN](https://github.com/aswinvk28/simple-gan) has been provided below:

![](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-1-3.gif) ![](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-4-8.gif) ![](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-5-9.gif) ![](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-8-5.gif) ![](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/output-9-3.gif)

All of the noise vectors supplied to the [GeneratorNet.py](https://github.com/aswinvk28/simple-gan/blob/master/network/GeneratorNet.py) are learned for best output. Once an optimized IR model is developed, the sample Temporal Difference Custom Layer intercepts the successful inputs to create the simulation as demonstrated.

![Model](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/3.model.png) ![Model](https://github.com/Speech-VINO/qsr-visualizer/raw/master/images/4.model.png)

