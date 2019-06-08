# Creating a PNML

Since Wolfgang uses it as input, the output of the translator has to be a pnml file. the structure of pnml is similar to the XML structure. Therefore the npm module [xmlbuilder](https://www.npmjs.com/package/xmlbuilder) was used in the ```"/xml-build.js"```.

# xmlbuilder
```"/xml-build.js"``` takes the created places, transitions and arcs and their specific attributes. It translates them into xml nodes, which differ mostly in these attributes.


## Places in PNML
The function ```pnmlBuilder.buildPnml(modelName, places, transitions, tokenColors)``` calls for each of the created places ```buildPlace()``` and furthermore on each of the pre and post places of each transition, .```buildPlace()``` is building a node in the pnml data structure.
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

## Arcs in PNML
The function ```pnmlBuilder.buildPnml(modelName, places, transitions, tokenColors)``` calls ```buildArc()``` on each of the transitions arcs, building a node in the pnml data structure.
This node consists of id, source, target, name plus standart text graphics and position plus standart graphics.
The token colors an arc should allow to fire are speciefied in ```<colors\>``` and depend on the Data Class the source or target Place has as precondition.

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


# Requirements of PNML
WOLFGANG expects for the input places and transitions continuous Id's. Therefore two Id counter are necessary that provide a unique ID for every place and transition. The arcs Id's consist of the sources and targets Id, they are therefore dependent on the other Id's.

WOLFGANG also expects quite extensive descriptions of the graphics of each place or transition and of every text field of every node. To handle this, ```buildStdTextGraphicsNode()``` and ```buildStdGraphicsNode()``` build these nodes in ```"/xml-build.js"```.