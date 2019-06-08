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
The function ```getTransitions()``` creates for each of these fragments a new transition object from the Class ```transition.js``` with and id, graphics, the transitions name as ```"name"```.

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

### Creating Arcs and Joins
Since for every Precondition and Postcondition an arc from and to the certain place is needed. they to have to be created. The Problem is that two or more different states of one data class in the pre or postconditions should behave like a logic or condition. Therefore we need to check this and eventually implement a logical XOR-Join for some preconditions and XOR-Split for some postconditions. This contains creating an additional place, for each affected precondition an additional transition and arcs between them.

```getTransitions()``` calls for each of the before created transitions ```calculateArcs()```.
```calculateArcs()``` calls ```calculateIncomingArcs()``` and ```calculateOutgoingArcs()```.

```calculateIncomingArcs()``` calls for each precondition ```createIncomingArc()```, which handles the creation of arcs and possible transitions. Also necessary places are saved. Afterwards all needed places for the Join and arcs are created.
```createIncomingArc()``` checks if a Join affecting this precondition is needed. If not, an arc between the preconditions place and the transition is created. If so, then ```handlePrePlace()``` is called.
```handlePrePlace()``` creates the by the join needed place, a transition between precondition and place, plus arcs.

```calculateOutgoingArcs()``` calls for each precondition ```createOutgoingArc()```, which handles the creation of arcs and possible transitions. Also necessary places are saved. Afterwards all needed places for the Join and arcs are created.
```createOutgoingArc()``` checks if a Join affecting this postcondition is needed. If not, an arc between the postconditions place and the transition is created. If so, then ```handlePostPlace()``` is called.
```handlePostPlace()``` creates the by the join needed place, a transition between precondition and place, plus arcs.


## Transitions in PNML
The function ```pnmlBuilder.buildPnml(modelName, places, transitions, tokenColors)``` calls for each of the created transitions ```buildTransition()``` building a node in the pnml data structure.
This node consists of id, name plus standart text graphics and position plus standart graphics.

```xml
  <transition id="...">
     <name>
       <text>...</text>
       <graphics><offset x="1.0" y="30.0"/><fill color="transparent" gradient-color="none"/><line color="transparent" shape="line" style="solid" width="1.0"/><font align="center" family="Dialog" rotation="0.0" size="11" style="normal" weight="normal"/></graphics>
       <toolspecific tool="de.uni-freiburg.telematik.editor" version="1.0">
         <visible>true</visible>
       </toolspecific>
     </name>
     <graphics><dimension x="45.0" y="45.0"/><position x="..." y="..."/><fill color="#FFFFFF" gradient-color="none"/><line color="transparent" shape="line" style="solid" width="1.0"/></graphics>
     <silent>false</silent>
   </transition>
```

## Places in PNML
The function ```pnmlBuilder.buildPnml(modelName, places, transitions, tokenColors)``` calls for each of the created transitions ```buildPlace()``` on each of the pre and post places, building a node in the pnml data structure.
This node consists of id, name plus standart text graphics and position plus standart graphics.

```xml
<place id="...">
        <name>
          <text>...</text>
          <graphics><offset x="1.0" y="30.0"/><fill color="transparent" gradient-color="none"/><line color="transparent" shape="line" style="solid" width="1.0"/><font align="center" family="Dialog" rotation="0.0" size="11" style="normal" weight="normal"/></graphics>
          <toolspecific tool="de.uni-freiburg.telematik.editor" version="1.0">
            <visible>true</visible>
          </toolspecific>
        </name>
        <graphics><dimension x="..." y="..."/><position x="" y=""/><fill color="#FFFFFF" gradient-color="none"/><line color="transparent" shape="line" style="solid" width="1.0"/></graphics>
      </place>
```

## Arcs in PNML
The function ```pnmlBuilder.buildPnml(modelName, places, transitions, tokenColors)``` calls for each of the created transitions ```buildArc()``` on each of the transitions arcs, building a node in the pnml data structure.
This node consists of id, source, target, name plus standart text graphics and position plus standart graphics.

```xml
   <arc id="..." source="..." target="...">
        <graphics><line color="#000000" shape="line" style="solid" width="1.0"/></graphics>
        <inscription>
          <text>1</text>
          <colors>
            <color>...</color>
          </colors>
          <graphics><offset x="1.0" y="30.0"/><fill color="transparent" gradient-color="none"/><line color="transparent" shape="line" style="solid" width="1.0"/><font align="center" family="Dialog" rotation="0.0" size="11" style="normal" weight="normal"/></graphics>
        </inscription>
   </arc>
```
