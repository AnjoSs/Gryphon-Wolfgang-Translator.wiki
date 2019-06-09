## Gryphons memory structure

Gryphons memory structure consists of a JSON file. This is created by exporting a Case Model in Gryphon.
![Gryphon](https://user-images.githubusercontent.com/32839252/59151356-ef0abe00-8a31-11e9-8048-c879c391f8da.PNG)

###
This JSON file has the following structure:

```json
{
  "terminationconditions": [],
  "fragments": [],
  "_id": "5cebb27457b828002140f776",
  "name": "...",
  "description": "",
  "revision": 2,
  "startconditions": [],
  "domainmodel": {
    "_id": "5cebb27457b828002140f777",
    "dataclasses": [],
    "revision": 15,
    "name": "...",
  },
}
```

Of special interest are the name, the dataclasses in the domainmodel and the fragments. dataclasses and fragments have their own memory structure, that will be shown in the according chapters for translating [Data Classes](https://github.com/AnjoSs/Gryphon-Wolfgang-Translator/wiki/Data-Objects) and [Fragments](https://github.com/AnjoSs/Gryphon-Wolfgang-Translator/wiki/Fragments)

### XML in JSON
In "fragments" and "dataclasses" models describing their structure are saved. These models are described in XML. This leads to the necessity of parsing it. To work with them, the npm module [xml2js](https://www.npmjs.com/package/xml2js) was used in the file ```"/transition.js"```.

## Modelling Guidelines
The translator does not yet support the usage of bpmn elements other than regular tasks. This functionality has to be added and improved in the function ```parseNextNode()``` in ```/transition.js```.
Fragments for now may only consist of a, and only one, start event; a number of tasks; an end event and various data objects.
Gatewys in the Fragment are not supported right now.
So if you want your model to be translated, fragments might have to be simplified or changed.

Also Fragments should not be allowed to be modelled using business waiting. Meaning during execution of a fragment it should not wait on state changes of data objects by an other fragment.