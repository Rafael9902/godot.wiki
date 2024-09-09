## Key concepts
### Node
Fundamental building block, everything in godot is made out of blocks.
There are many different nodes and each node have different functionality: 
- Sprite2D displays a 2d image in the screen
- AnimationPlayer: Used to create animations and animate different things
- RigidBody: Used for physics
- Node2d: Does not have functionality, only have a 2d position, its like a container

### Scene
Collection of nodes structured in a tree view


## Workspace
Godot have 3 workspaces:
- 3D Workspace(ctrl+f1)
- 2D Workspace(ctrl+f2)
- Script Workspace(ctrl+f3)

## Physics
### Collision
Is the shock or intersect between 2 objects in movement, when it happen we call it collision detection, in this detection we want a response, we want an object to do something, it's called **collision response/resolution**, so, in order to add physics to our objects we used **Physics Bodies**, like RigidBody2D.

Each phisic body have different behaviours, and needs a collision shape for doing collisions


## Instancing
When we use a scene inside another scene, so a scene can be used like a blueprint 

## Draw order
Is the order that the nodes are rendered to the screen, so with this order we ensure that the nodes are rendered just like we want, so we need a property call z-index, that control the render order, a higher index will display in front of others
