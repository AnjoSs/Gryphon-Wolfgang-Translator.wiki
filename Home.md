Welcome to the Gryphon-Wolfgang-Translator wiki!

## About

This Project is based on the fragment based case modelling approach, implemented by the [BPT Chair of the HPI](https://bpt.hpi.uni-potsdam.de/Public/) with the model repository [Gryphon](https://github.com/bptlab/gryphon) and supported in execution by the execution engine [Chimera](https://github.com/bptlab/chimera)

This Project is a proof of concept of my Bachelor Thesis "Translation of fragment based Case Models into Colored Petri Nets". It aims to support a translation and abstraction from fragments into petri nets in order to visualize reachability between fragments. The whole concept and idea will be shown in the Thesis itself. The translation rules that are implemented will be presented in the user documentation, providing understanding of the transformation of input into output.
The implementation of this translation will be topic in the developer documentation. Interesting issues are the data input and output, as well as their transformation and translation.


## Vision
In order to understand the following approach, you should get acquainted with the fragment based approach for process modelling.
Goal of the Gryphon-Wolfgang-Translator is to abstract the fragments of a case models into transitions, [dataobjects](https://github.com/AnjoSs/Gryphon-Wolfgang-Translator/wiki/Data-Objects) and their states into a place each, data classes into colors and data object instances into tokens. This enables to simulate the fragments and their data input as well as output. Only if a certain input for a fragment, simulated by tokens on places for the data objects, is available, then a fragment abstracted as a transition can fire. The output of the fragment is simulated as a token on the place of the certain data object.
