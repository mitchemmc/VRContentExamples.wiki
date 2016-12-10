##Handling Collision on Pickup

Colliding with static objects in our world with a picked up object provides us with some interesting challenges, one way to handle this is to offset the picked up object with the collision allowing the players hand to "ghost" through the object while the picked up object returns to its initial position when the coast is clear. This can be a little complicated to setup in UE4 however if you would like that functionality check out the "Pickup Static Mesh" function of the "World Interactor" component.

Another (simpler) option is to drop the object when it collides with the static mesh, we will employ this method.

**Note: this is a follow up to the [Basic Pickupable Blueprint](https://github.com/mitchemmc/VRContentExamples/wiki/World-Interaction-(Basic-Pickupable-Blueprint)) tutorial**

###Handling Collision on Overlap

First we are going to set the collision to OverlapAllDynamic on pickup as we will need this to detect the overlap later, we are also going to make sure to set the collision back to PhysicsActor when we drop it to re-enable physics.
**Note: we change the collision after a delay to fix the case where the overlap is triggered instantly when the object is close to an object when we pick it up**

![](https://drive.google.com/uc?id=0B6lHn83hV_KOQ3BwVmZqZi0zYTQ)

Next we're going to save the current interactor on hover so we can use it stop the overlap from triggering when our Pawn overlaps with the mesh

![](https://drive.google.com/uc?id=0B6lHn83hV_KOVm41ajhZaXV5N1U)

Next the overlap, on the overlap we first check if we have access to an interactor. We then check if the interactors picked up object is in fact our self and the colliding object isn't the interactors owner (in this case the Player Pawn). If this is true we tell the interactor to drop our object.

![](https://drive.google.com/uc?id=0B6lHn83hV_KOZ1hNN2QtcEhERGs)

Lastly we need to make sure that any static object has "Generate Overlap Events" ticked so our object can tell when it overlaps the object

![](https://drive.google.com/uc?id=0B6lHn83hV_KOTWFNc1hSckdtcVU)

And that's it.

For another extension we can override the drop event when we pickup the object, to do this check out the Overriding Pickup-able event tutorial.

-Mitch