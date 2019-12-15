Implementing direct movement

# Introduction
If positional tracking is available the player can physically move through the world but is always constrained by the available physical space.

Direct movement is one solution to this problem and allows the player to use the touchpad or joystick on one of the controllers they are holding to move the player character around similar to how you would move an FPS character in a desktop game.

The logic is implemented such that collisions are respected and the player will be able to move until they collide with an object. If that object is a rigid body it will have the effect the object is pushed away from the player.

The main issue with direct movement is that it can easily result in dizzyness on the part of the player.
Especially rotating the player leads to many players getting nauseated.

We combat this in two ways:
- direction of movement is always in relation to the direction the player is looking. 
- it is possible to configure a step value for the rotation. Instead of smoothly rotating around the player the direction the player is looking will rotate a fixes number of degrees at a fixed pace. While this looks jerky it is a very efficient way to combat nausia. 

A 3rd option is planned for the near future, we will implement a vignette that will darken the players peripheral vision depending on the speed of movement.

# Setup
First, and this is recommended for many features, go to your project settings and name your physics layers.
This helps you in knowing which layers should be used for what and prevents you from mixing things up and ending up with nasty problems:

[[images/physics_layers.png]]

**note** Currently the direct movement assumes all player physics objects are in layer 1 and everything else isn't in this layer. Other features allow you to configure this.

The direct movement is implemented as a functions scene. These are scenes that can be added to the controller node that they should work with. 

So if we want to implement the direct movement feature on the right hand controller we need to add the scene to the right hand:

[[images/arvr_direct_movement.png]]

Gravity is implemented in this logic so if you do not have a floor the player will keep falling.
Note in the image that we've added a static body as a floor. Don't forget to set the layer to the environment layer!

The functionality works out of the box but can be further configured.

# Configuration

To be continued...







