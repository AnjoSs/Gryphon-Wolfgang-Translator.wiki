## Data Objects in Gryphon
A data object in Gryphon is modelled by having a name, a set of attributes, and an object life cycle describing the states of the data objects and their dependencies.

These Data Classes are saved in the ["domainmodel"]["dataclasses"], having:
```json
{
      "attributes": [],
      "name": "DO1",
      "olc": {
        "intermediateThrowEvent": [],
        "sequenceFlow": [],
        "state": [],
        "content": "<xml data>", 
    }
```

### Abstraction into Places
In the translation these data classes are put into the function ```getPlaces() ```.
This function iterates over these data classes and for each ```"state"``` of each data class it creates a new object of the Class ```place.js```, by setting its name as the ```"name"``` and ```"state"["name"]```

## Places in PNML
The function ```pnmlBuilder.buildPnml(modelName, places, transitions, tokenColors)``` calls for each of the created places ```buildPlace()``` building a node in the pnml data structure.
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