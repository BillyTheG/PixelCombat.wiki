**Collision Detection**

In this chapter I want to explain you the basics in implementing the **collision detection**.
The first thing is to understand why we need this concept.

A beat'em up game in 2D is stricly depending on the effect what we call **collision**. It gives the game a realistic way of
feeling in playing a character that interacts with the environment and can touch(hit) objects. Therefore, we want to realize that our character is able to inflict and take damage and can collide with his enemy or other objects like projectiles. 


![Zorro without Collision Detection](https://image.ibb.co/cto7sS/Collision_Detection_Zorro_1.png) ![Zorro with Collision Detection](https://image.ibb.co/gm95CS/Collision_Detection_Zorro_4.png) ![Zorro with Collision Detection](https://image.ibb.co/hKWwK7/Collision_Detection_Zorro_3.png) ![Zorro with Collision Detection](https://image.ibb.co/jttnRn/Collision_Detection_Zorro_5.png)

In order to visualize what we want to achieve I listed two example pictures of Zorro. The left one shows the image without any information about its collision behaviour.  The right picture is a union of small collision boxes that form a polygon and describe the collision as a two-dimension field (x,y) holding a finite set of points. 

