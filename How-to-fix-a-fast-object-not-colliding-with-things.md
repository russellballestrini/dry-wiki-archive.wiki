(Under construction)

If two objects are moving "fast" towards each other, it may happen that the physics engine does not detect a collision and the objects pass through each other. This gets more likely the thinner/smaller the objects are and the faster they move. It could already happen when a player runs against a wall.

To fix this problem a physical raytrace can be done between the last position and the current position to check if there was any collider and the object can be moved backwards.