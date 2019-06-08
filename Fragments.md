## Fragments in Gryphon
A fragment in Gryphon is saved having a ```"name"```, ```"preconditions"``` and ```"content"```. The ```"content"``` contains xml data from bpmn.io, which is embedded in Gryphon. This xml describes the fragments bpmn model, which is needed later.

```json
{
    "preconditions": [],
    "name": "...",
    "content": "<?xml...>",
  }
```

## Abstraction into Transitions
The function ```getTransitions()``` creates for each of these fragments a new transition object from the Class ```transition.js``` with id, graphics, the transitions name set to ```"name"```.

## Logic Implementation

### Pre and Post Conditions
The function ```getTransitions()``` furthermore calls for each of the fragments ```calculatePreAndPostConditions()```, which is implemented in the class ```transition.js```.
In the fragments ```"content"``` the model and description of incoming and outgoing data objects is specified.

For the Preconditions of a fragment we have to look at all the Data Objects, that are only going into a task and are not going out of one before.
For the Postconditions of a fragment we have to look at all the Data Objects, that are only going out of a task and are not going into one afterwards.

```calculatePreAndPostConditions()``` begins parsing through the model at the start event and calls the recursive function ```parseNextNode()```.
```parseNextNode()``` gets a node as input and calculates the following one, by comparing the attributes ```["bpmn:outgoing"]``` and ```["bpmn:incoming"]``` of the current and other nodes.
```parseNextNode()``` then calls ```getDataInputs()``` and ```getDataOutputs()```.
These functions save all Data Objects having a reference to or from the node.

When ```parseNextNode()``` terminates, ```calculatePreAndPostConditions()``` compares the incoming and outgoing Data Objects and saves the Pre and Postconditions as a result. 
The Preconditions are all those Data Objects resulting of ```getDataInputs()``` without being one of the results of ```getDataOutputs()```.
The Postconditions are all those Data Objects resulting of ```getDataOutputs()``` without being one of the results of  ```getDataInputs()```.

### Creating Arcs and Joins
Since for every Precondition and Postcondition an arc from and to the certain place is needed, they to have to be created. The Problem is that two or more different states of one data class in the pre or postconditions should behave like a logic "XOR" condition. Therefore we need to check the states and eventually implement a logical XOR-Join in the resulting petri net for some preconditions and XOR-Split for some postconditions. This contains creating an additional place, for each affected precondition an additional transition and arcs between them.

```getTransitions()``` calls for each of the before created transitions ```calculateArcs()```.
```calculateArcs()``` calls ```calculateIncomingArcs()``` and ```calculateOutgoingArcs()```.

```calculateIncomingArcs()``` calls for each precondition ```createIncomingArc()```, which handles the creation of arcs and possible transitions. Also necessary places are saved. Afterwards all needed places for the Join and arcs are created.
```createIncomingArc()``` checks if a Join affecting this precondition is needed. If not, an arc between the preconditions place and the transition is created. If so, then ```handlePrePlace()``` is called.
```handlePrePlace()``` creates the by the join needed place, a transition between precondition and place, plus arcs.

```calculateOutgoingArcs()``` calls for each precondition ```createOutgoingArc()```, which handles the creation of arcs and possible transitions. Also necessary places are saved. Afterwards all needed places for the Join and arcs are created.
```createOutgoingArc()``` checks if a Join affecting this postcondition is needed. If not, an arc between the postconditions place and the transition is created. If so, then ```handlePostPlace()``` is called.
```handlePostPlace()``` creates the by the join needed place, a transition between precondition and place, plus arcs.

With these created Transitions, Places and Arcs, the output of the translator can be generated.