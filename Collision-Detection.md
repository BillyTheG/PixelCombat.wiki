**Collision Detection**

In this chapter I want to explain you the basics in implementing the **collision detection**.
The first thing is to understand why we need this concept.

A beat'em up game in 2D is stricly depending on the effect what we call **collision**. It gives the game a realistic way of
feeling in playing a character that interacts with the environment and can touch(hit) objects. Therefore, we want to realize that our character is able to inflict and take damage and can collide with his enemy or other objects like projectiles. 


![Zorro without Collision Detection](https://image.ibb.co/cto7sS/Collision_Detection_Zorro_1.png) 

In this short introduction we want to create a collision area for our character **zorro**. For the next part we will deal with the sole standing animation of that char. Our goal is to provide a collision area, that covers up the body of zorro for enabling the collision.

The collision area is defined as a two-dimension field (plane) with <a href="https://www.codecogs.com/eqnedit.php?latex=(x,y)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x,y)" title="(x,y)" /></a> coordinates, holding a finite set of points. The first picture shows the image without any information about its collision behaviour. 

![Zorro with Collision Detection](https://image.ibb.co/gm95CS/Collision_Detection_Zorro_4.png) 

If we keep an eye on the next picture the picture has been extended with a green rectangle or what I call: the **collision box**.  This rectangle reflects the collision area. Any object (with collision boxes) that intersects with this rectangle will send a signal of one collision event.
It is clear, that one rectangle will not be enough to embody zorro's "real" collision area, since it does not cover up all parts of zorros body. So we can add more rectangles as shown in the next picture. To check for a 

![Zorro with Collision Detection](https://image.ibb.co/hKWwK7/Collision_Detection_Zorro_3.png) ![Zorro with Collision Detection](https://image.ibb.co/jttnRn/Collision_Detection_Zorro_5.png)

Finally the last picture resamples a union of small collision boxes that form the whole polygon. You can notice that for 
n -> infinity the collision area will be more accurate. That's called **approximation**.  

