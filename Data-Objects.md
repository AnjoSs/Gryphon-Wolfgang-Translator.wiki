# User Documentation

In order to understand the following approach, you should get acquainted with the fragment based approach for process modelling.
Goal of the Gryphon-Wolfgang-Translator is to abstract the fragments of a case models into transitions, dataobjects and their states into a place each, data classes into colors and data object instances into tokens. This enables to simulate the fragments and their data input as well as output. Only if a certain input for a fragment, simulated by tokens on places for the data objects, is available, then a fragment abstracted as a transition can fire. The output of the fragment is simulated as a token on the place of the certain data object.
In the following the rules of translating fragments and case models are shown.


## Data Objects
A data object in Gryphon is modelled by having a name, a set of attributes, and an object life cycle describing the states of the data objects and their dependencies.
In the process of 