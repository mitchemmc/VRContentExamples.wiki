## Documentation

* **[Trace Interaction Level](https://github.com/mitchemmc/VRContentExamples/wiki/Documentation/_edit#trace-interaction)**

***

##Trace Interaction

###Examples provided

1a. **Basic Trace Interaction** - This demonstrates basic object interaction with the trace interface. The blocks will colour themselves depending on the interaction method and the arrow will point in the direction of the hit.

1b. **Basic 3D Menu** - This 3D menu demonstrates two components. Firstly a trace menu table which easily allows you to create either a list menu or a grid menu. Secondly three buttons which demonstrate binding functionality to each button respective events as well as bubbling modes.

1c. **Basic Internet Browser** - This widget demonstrates using UE4's built in web browser combined with the trace menu system to create a (semi)functioning web browser. It also demonstrate the trace keyboard component which allows you to have a 3D keyboard for VR. EXPERIMENTAL

1d. **Basic Teleport Volume** - This blueprint demonstrates a simple box on which the player can teleport on to.

1e. **Basic Teleport Node** - This demonstrates a basic node on which the player can teleport to. It allows you to define a custom teleport location by simply clicking on the actor in the level then grabbing and moving the teleport to location vector to where ever you need it.

1f. **Advanced Teleport Area** - An modifiable spline that automatically triangulates and creates a custom mesh for the user to teleport on to. To use simply select the actor and right click on the spline then add a spline point. The blueprint will handle rest for you.

###Enums

**InteractionTraceTypes** - contains the trace types

###Function Libraries

**TraceWidgetFunctionLibrary**  - Contains common functions for trace widgets
Functions:
* **FindWidgetUnderPosition** - Finds all widgets under a position in the widgets local coordinate space. At this stage it only supports Canvas Panel Elements as a root widget. Returns the widgets as well as the widgets grouped by their z-index's.
* **GetTopmostWidget** - Returns the topmost widget according to their z-index's, currently only supports canvas panel slots.
* **ParentWidgetSpaceToChildSpace** - Converts a 2D position in the parent's space and makes it relative to the child widget.
* **WorldSpaceToWidgetSpace** - Converts a 3D world space coordinate into a 2D Widget space coordinate
* **GetCanvasChildren** - Finds all the children of a canvas panel widget, can optionally compute the children recursively