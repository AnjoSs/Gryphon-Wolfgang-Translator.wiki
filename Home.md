Welcome to the Gryphon-Wolfgang-Translator wiki!

# About

This Project is based on the fragment based case modelling approach, implemented by the [BPT Chair of the HPI](https://bpt.hpi.uni-potsdam.de/Public/) with the model repository [Gryphon](https://github.com/bptlab/gryphon) and supported in execution by the execution engine [Chimera](https://github.com/bptlab/chimera)

This Project is a proof of concept of my Bachelor Thesis "Translation of fragment based Case Models into Colored Petri Nets". It aims to support a translation and abstraction from fragments into petri nets in order to visualize reachability between fragments. For further interest: the whole concept and idea will be shown in the Thesis itself.


# Vision
In order to understand the following approach, you should get acquainted with the fragment based approach for process modelling and Colored Petri Nets to.
Goal of the Gryphon-Wolfgang-Translator is to abstract the fragments of a case models into transitions; dataobjects and their states into a place each; data classes into colors and data object instances into tokens. This enables to simulate the fragments and their data input as well as output. Only if a certain input for a fragment, simulated by tokens on places for the data objects, is available, then a fragment abstracted as a transition can fire. The output of the fragment is simulated as a token on the place of the certain data object represented by a place.


# Content

The Wiki provides Information about:
* the [Input](https://github.com/AnjoSs/Gryphon-Wolfgang-Translator/wiki/Input) of the Translator
* the handling of [Data Objects](https://github.com/AnjoSs/Gryphon-Wolfgang-Translator/wiki/Data-Objects)
* the handling of [Fragments](https://github.com/AnjoSs/Gryphon-Wolfgang-Translator/wiki/Fragments)
* the [Output](https://github.com/AnjoSs/Gryphon-Wolfgang-Translator/wiki/Output) of the Translator
* and for illustration purposes an [Example](https://github.com/AnjoSs/Gryphon-Wolfgang-Translator/wiki/Example) will be given.

