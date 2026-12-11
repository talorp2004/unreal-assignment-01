# Assignment #01 (Unreal)

**Final Submission Date: 14.12.26** — worth 10% of the final grade.

## Specification
Define three different types of objects, each with a different mesh of ammo. The meshes should be downloaded from Fab, as demonstrated in class.

You must spawn 100 ammo instances in the level using an Actor called SpawnManager.
The type and position of the objects should be randomized.

Object position:
- X axis: range [-1000, 1000]
- Y axis: range [-2000, 2000]
- Z axis: same as the Z value of the SpawnManager

Each ammo type should have a random ammo amount:
- Type 1 - ammo amount in the range [5, 10].
- Type 2 - ammo amount in the range [2, 4].
- Type 3 - ammo amount in the range [20, 30].

The player can collect the objects. On every overlap between the player and an object:
- Destroy the object using Destroy Actor
- Update and store the accumulated ammo inside the player.
- Notify the UI (using event dispatcher) for each object taken and print the total updated ammo to the screen using Print String

Additionally, create a door that opens 90 degrees when the player is within its area and presses the E key. Use a Timeline to control the door's opening animation.

## Grading Breakdown
**Functionality – 50%**: Everything works according to the specification.

**Code Quality – 50%**: Proper use of the principles learned in class:
- Modularity
- Inheritance
- Use of functions/events
- Meaningful naming
- Scalability (e.g., how easy it is to add more object types later)
- Ability to modify parameters without changing the code (avoid hardcoded values—use variables instead)

Good luck!
