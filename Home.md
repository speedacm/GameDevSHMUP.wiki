## Collision & Mask Key

**Make sure when changing collision layers that you do so in the ready function of the attached script**, not the Godot GUI. The index for the scripts is 0-31, while the GUI will show 1-32. Easy to get confused.

For Masking vs Layer:

> The  Layer tells us "I exist on" the following layer(s)."

> The Mask tells us "I will collide with items that exist on the following layers."



**0** - Walls

**1** - Enemy

**2** - Player

**3** - 


**31** - 