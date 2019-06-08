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

