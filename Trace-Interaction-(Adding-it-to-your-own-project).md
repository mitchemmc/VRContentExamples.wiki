##Adding Trace Interaction to a Custom Pawn

When creating the trace interaction level I aimed to make it as modular as possible to aid in those who want to use the functionality in their own projects.

###The Trace Interactor

To use the trace functionality in your own project the trace logic is broken out into its own component. The "TraceInteractor" allows us to interact with the world and the "TraceVisualiser" component allows us to visualise the trace.

To add trace functionality add a new "TraceInteractor" component and attach it to the location you want to trace from (Usually the Camera Component or a Motion Controller Component)

![](https://drive.google.com/uc?id=0B6lHn83hV_KOYkZZb25ta3JqRlk)

Next we'll setup the interactor in the event graph

![](https://drive.google.com/uc?id=0B6lHn83hV_KOcHh6bHVqSGpTSGM)

1. We create a new custom "Trace Visualiser" actor that will allow us to see our trace, if you need you can set up the animation speed or segment scale
1. Next we call the "Setup" function on our trace interactor passing in our visualiser. You can also select which trace type you would like and choose whether the visualiser should activate on a button press instead of being always active

Next to activate the trace interactor we call the "Activate Event Down" and "Activate Event Up" function on the event that we would like to activate the interactor

![](https://drive.google.com/uc?id=0B6lHn83hV_KOM2ZiSk1FanA1b0E)

Lastly if you need to change the settings during run time there are some function for that

![](https://drive.google.com/uc?id=0B6lHn83hV_KOaG5OWlRvUFYzUkE)

1. Change the parabola trace settings
1. Change the line trace settings
1. Change the sphere trace settings


And that's it, feel free to chuck any of the blueprints shown in the Trace Interaction level into your own experiences and start interacting with them.

-Mitch