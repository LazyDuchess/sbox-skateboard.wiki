# General

Add lazyduchess.skateboard to the list of supported games to have your map show up.

# Tags

* "vert" - For transition - quarter pipes, pools, etc. Makes skater stick to it when airing off. Also makes it skateable regardless of steepness. Feel free to tag the whole skateable surface with this.
> As of 23/08/22 surfaces that aren't steep enough won't work as verts even if tagged as one. This makes verts generally work better, and allows you to tag the whole surface without worrying about segmenting it.

* "skateable" - Makes a surface skateable regardless of how steep it is. Used for the inside of loops, for example, though the steeper it is the more speed you need to stick to the surface.


* "unskateable" - The opposite of skateable, makes surfaces unskateable regardless of steepness.


# Entities

* "grind_path" - Grindable path. Displays as a bezier path in hammer, but functionally is completely linear.
![image](https://user-images.githubusercontent.com/42678262/186267587-a1b862a4-ad83-4af9-9b15-a9f95a55a5ce.png)
> Grindable path along the edges of a bowl.

# Debugging
The "skate_debug 1" console command will show raycasts, collisions, grind paths, current speed, etc. Could come in handy.
![image](https://user-images.githubusercontent.com/42678262/186268660-a1780454-5c5d-426c-9dfd-3d47d9ed4c30.png)
