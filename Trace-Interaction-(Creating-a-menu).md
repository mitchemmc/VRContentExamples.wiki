##Creating a Menu

There are many ways to create menus in UE4, one particular way is to use UMG(Unreal Motion Graphics) a WYSIWYG UI editor that comes built in with UE4. Unfortunately at this time UMG isn't very VR friendly and a lot of hacks are required to get UMG working when you don't have a keyboard and mouse. Fortunately I've done a little bit of work in creating a workflow of using UMG with VR, if nothing else this workflow will be a stop gap until Epic officially support UMG in VR.

###The Menu Widget

Firstly we are going to create a UMG widget object which will inherit from my custom TraceBaseMenu widget instead of the default UserWidget. This will give us an interface of interacting with the widget with a trace. Name it what ever suits your needs.
![](https://drive.google.com/uc?id=0B6lHn83hV_KOR3FXSHJ3Sm93RU0)

Next open up the newly created UMG widget.
![](https://drive.google.com/uc?id=0B6lHn83hV_KOTWV0aTZwVmZaVkU)

1. Select the created Canvas Panel
1. Make that Canvas Panel a variable so we can use it in the event graph


![](https://drive.google.com/uc?id=0B6lHn83hV_KOSG4zcnVKVUV5djg)

1. Move to the Event Graph
1. Select the Canvas Panel and drag it into the graph
1. Call the Set Root function to tell other blueprints what widget is the root widget
1. Call initialised which will allow other blueprints to know when the menu is ready

![](https://drive.google.com/uc?id=0B6lHn83hV_KOWDlpbFJiSjNXYnc)

1. Moving back to the designer were going to make the editor a bit nicer to work with
1. Select the fill screen menu to change how the screen is set up

![](https://drive.google.com/uc?id=0B6lHn83hV_KOWGluOE9ZUXJrVnc)

![](https://drive.google.com/uc?id=0B6lHn83hV_KOVEFsM21BYUJDTTQ)

* Select the custom menu item
* Set the width and height to 500

![](https://drive.google.com/uc?id=0B6lHn83hV_KOS3dmU3hUNmZMWEE)

* Select a Trace Button widget from the User Created menu into the designer, this is a custom widget that wraps a button around the custom trace logic to enable it to be used with the trace menu system.

![](https://drive.google.com/uc?id=0B6lHn83hV_KOamlYQUdqMXNtcGc)

1. To make it easier to work with we are going to select a new anchor point for our button
1. Select the middle, middle anchor point

* ! Take note of the button name here (in this case TraceButton_320) as we'll need it later

![](https://drive.google.com/uc?id=0B6lHn83hV_KOamZIcnNnaTBzR3M)

* Move the button to the bottom and scale it up to fit the bounds

![](https://drive.google.com/uc?id=0B6lHn83hV_KOVXR2Ry1GdlVaMWs)

1. Now grab a Trace Table from our palette. The Trace Table is a custom UMG widget that is great for creating easily customisable menus
1. Make sure to set it's anchors to middle, middle similar to the button. Also make sure to scale it to fit the remaining bounds

![](https://drive.google.com/uc?id=0B6lHn83hV_KOOU9kTkVuZ3NXTzg)

The Trace Menu Widget comes with a few variables we can change

1. We can set the amount of columns the menu has, this is useful for creating either a list like layout or more of a grid like layout
1. The item template is the menu item template that represents an individual item in our table
1. The table items is an array containing each menu item we wish to see

![](https://drive.google.com/uc?id=0B6lHn83hV_KOQngxSUZETjBWdXc)

* Set the template to TraceTableItem an item template that has a nice translucent style. 

![](https://drive.google.com/uc?id=0B6lHn83hV_KOZmJmam9qcjhXRVk)

1. Now let's add a new item to our menu
1. You can set this items individual padding
1. You can also set the text that will be displayed on the item
1. You can set the menu items height
1. If you need to override the style on a per item level you can select override style and choose a new style
1. You can also override the font if needed

![](https://drive.google.com/uc?id=0B6lHn83hV_KOYlpsZGVHbC1SelU)

* To make this button a little less boring when we test it later we'll set its hovered tint to orange. This will give the button an orange tint when we hover over it
* **! If you haven't noticed so far, the changes we make on these custom widgets won't be displayed in realtime. This unfortunately is due to the lack of a construction script for widgets** 


### The Menu Blueprint

UMG and widgets exist in 2D space, to get the widget into the world and hence 3D space we'll need to create a new blueprint that will allow us place it in the world.

![](https://drive.google.com/uc?id=0B6lHn83hV_KOYUVnUktVYVFCWEU)

* We'll create a new blueprint actor based off of Trace3DMenu, this is a blueprint that implements various functions that will translate 3D traces from our Pawn into its Widget Component

![](https://drive.google.com/uc?id=0B6lHn83hV_KON0k5SE5yVEFjYUE)

1. Once we've created our blueprint select the inherited Widget Component
1. Once selected we can select which menu it will show
1. select our widget we created in the previous section

![](https://drive.google.com/uc?id=0B6lHn83hV_KOYTQ5SmFySVNwRWc)

1. Move to the event graph to set up some basic interaction
1. Make sure that we can see the inherited variables
1. Drag our menu widget from our variables into the graph

![](https://drive.google.com/uc?id=0B6lHn83hV_KOR3RpQ0JYb1I1VE0)

* To use our menu we need to wait until it's initialised, luckily I've set up a function that is run once this is the case. Right click and get a reference to the Event Menu Initialised event

![](https://drive.google.com/uc?id=0B6lHn83hV_KOVWVFd3ZVNERQbDQ)

1. Drag off of menu widget and call the interface function Get Widget By Name, this function will return a widget with the given name (Make sure to put in the name we took note off in the previous section)
1. Next we cast to our Trace Button widget, this will allow us to assign events to the buttons delegates
1. Assign to the On Clicked delegate of our button, this will create an event that will be run every time the button is clicked

![](https://drive.google.com/uc?id=0B6lHn83hV_KOWWpJUDFHaWZqcUE)

* Once we have the event we can do what ever we need with the button

Now all we need to do to see our working menu is drag our menu blueprint into our level, making sure that we are using a version of our TraceInteractionPawn

![](https://drive.google.com/uc?id=0B6lHn83hV_KOWVRObFV3TVNIczQ)

1. As you can see a message is now printed when the button is clicked
1. Also the menu turns orange when the button is hovered

![](https://drive.google.com/uc?id=0B6lHn83hV_KORGZPbVVNY1pYcmM)

1. Create a similar flow to the getting the Trace Button to get the TraceTable
1. The OnClicked of a TraceTable returns the individual menu item that was clicked
1. We simply print the text of the menu item

![](https://drive.google.com/uc?id=0B6lHn83hV_KObWFXcXpqdmN0S0E)

* As we can see clicking on a menu item will now print its text