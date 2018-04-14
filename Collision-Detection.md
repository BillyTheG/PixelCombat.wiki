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
It is clear, that one rectangle <a href="https://www.codecogs.com/eqnedit.php?latex=A_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A_i" title="A_i" /></a> will not be enough to embody zorro's "real" collision area, since it does not cover up all parts of zorros body. So we can add more rectangles as shown in the next picture:

![Zorro with Collision Detection](https://image.ibb.co/hKWwK7/Collision_Detection_Zorro_3.png) 

 To check for a collision event, we have to compare all collision boxes from one object with all from the other, resulting in a (possibly quadratic) expenditure: <a href="https://www.codecogs.com/eqnedit.php?latex=n*m" target="_blank"><img src="https://latex.codecogs.com/gif.latex?n*m" title="n*m" /></a>. So we have to unite all rectangles to one polygon: <a href="https://www.codecogs.com/eqnedit.php?latex=A&space;=&space;\bigcup_{i}^{n}&space;A_i&space;=&space;A_1&space;\cup&space;A_2&space;\cup&space;...&space;\cup&space;A_n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A&space;=&space;\bigcup_{i}^{n}&space;A_i&space;=&space;A_1&space;\cup&space;A_2&space;\cup&space;...&space;\cup&space;A_n" title="A = \bigcup_{i}^{n} A_i = A_1 \cup A_2 \cup ... \cup A_n" /></a>

With this principle, we can write one possible code that proceeds it:
```java
//...
//..
for(int i = 0;i<n;i++){
   for(int j = 0;j<m;j++){
       boolean collides = collisionBoxes1.get(i).collides(collisionBoxes2.get(j));
       if(collides)
         return true;
   }
}
return false;

//...
//..
````

![Zorro with Collision Detection](https://image.ibb.co/jttnRn/Collision_Detection_Zorro_5.png)

Finally the last picture resamples a union of many small collision boxes that form the whole polygon. You can notice that for <a href="https://www.codecogs.com/eqnedit.php?latex=n&space;\to&space;\infty" target="_blank"><img src="https://latex.codecogs.com/gif.latex?n&space;\to&space;\infty" title="n \to \infty" /></a> the collision area <a href="https://www.codecogs.com/eqnedit.php?latex=A" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A" title="A" /></a> will be more accurate. That's called **approximation**.  

