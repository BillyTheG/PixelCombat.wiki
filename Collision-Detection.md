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
```

![Zorro with Collision Detection](https://image.ibb.co/jttnRn/Collision_Detection_Zorro_5.png)

Finally the last picture resamples a union of many small collision boxes that form the whole polygon. You can notice that for <a href="https://www.codecogs.com/eqnedit.php?latex=n&space;\to&space;\infty" target="_blank"><img src="https://latex.codecogs.com/gif.latex?n&space;\to&space;\infty" title="n \to \infty" /></a> the collision area <a href="https://www.codecogs.com/eqnedit.php?latex=A" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A" title="A" /></a> will be more accurate. That's called **approximation**.  It is clear that we cannot define infinite rectangles, as we would need infinite memory which is not possible. So we have to be satisfied with a certain number that should also not be to big, as the number of comparisons increase. 

**Why Rectangles?**

What about circles that we can use to define the collision area. Well, there are two reasons why I do not use them allthough circles can be sometimes better to cover up an images's collision area, especially round projectiles. 

**First Reason (Easier Definition)**

If we know the one corner point of the rectangle with the width and height we can easily compute the inner area. Remember, that we only need three information to specify one rectangle object. 

**Secon Reason (Easier Collision Detection)**

This is due to the fact, that we have straight borders. For measuring distances from rectangle objects the required math is not that hard:
```java
	/**
	 * Checks if two rectangles overlap
	 * 
	 * @param r1 rectangle r1
	 * @param r2 rectangle r2
	 * @return do rectangles collide
	 */
	public static boolean isCollision(BoundingRectangle r1, BoundingRectangle r2) {
		 return r1.getUpperLeft().x < r2.getUpperLeft().x + r2.getWidth()  &&
				 r2.getUpperLeft().x < r1.getUpperLeft().x + r1.getWidth()  &&
				 r1.getUpperLeft().y < r2.getUpperLeft().y  + r2.getHeight() &&
				 r2.getUpperLeft().y < r1.getUpperLeft().y + r1.getHeight();
	}

```
According to this, we only need to establish four inequalities, that prove the distance from each border. If the distance is overall positive (right side is bigger than the left side of the inequation), both rectangles must intersect with each other. This is the case where parts of one rectangle are lying within the second rectangle.

**Collide And Hit** 

Think of a normal collision. That should only block the moving behavior or create an impulse on the objects. For this, we need the intervention of physics where we have to increase/decrease the velocities VX or VY. But the question is in what direction? This can be answered through examining the **intersection box**:

![Intersection Box](https://image.ibb.co/cSvU6n/Collision_Detection_Intersectopn_Rectangle.png)

In the above standing picture there are given two rectangles. They both intersect and that what forms the intersection is marked by the black rectangle box. So in this example both rectangles come from the top-right direction and bottom-left direction. For instance, the rectangle 2 would be repelled towards the top right corner if the collision took effect. The direction is always determined by the position of the intersection box. Here is one example code, what happens if two collision boxes overlap:

```java
    // the intersection box
    float x1 = iRect.getUpperLeft().x;
    float y1 = iRect.getUpperLeft().y;
    float w1 = iRect.getWidth();
    float h1 = iRect.getHeight();
    // rectangle box of one arbitrary player
    float x2 = player1.boxLogic.currentColBox.getUpperLeft().x;
    float y2 = player1.boxLogic.currentColBox.getUpperLeft().y;
    float w2 = player1.boxLogic.currentColBox.getWidth();
    float h2 = player1.boxLogic.currentColBox.getHeight();
    
    // we hit from left
    if ((x1 + w1 / 2.0F > x2 + w2 / 2.0F) && (!player1.collidesX))
    {
      player1.physics.VX = (-1.0F * Math.abs(player1.physics.VX));
      player1.collidesX = true;
    }
    // we hit from right
    if ((x1 + w1 / 2.0F < x2 + w2 / 2.0F) && (!player1.collidesX))
    {
      player1.physics.VX = Math.abs(player1.physics.VX);
      player1.collidesX = true;
    }
    
    
    // we hit from above
    if ((y1 + h1 / 2.0F > y2 + h2 / 2.0F) && (!player1.collidesY))
    {
      player1.physics.VY = - Math.abs(player1.physics.VY);
      player1.collidesY = true;
      //both players have to repel each other
      if (player1.getPos().x < player2.getPos().x)
      {
        player1.physics.VX -= 5.0F;
        player2.physics.VX += 5.0F;
      }
      else
      {
        player1.physics.VX += 5.0F;
        player2.physics.VX -= 5.0F;
      }
    }
    // we hit from botton
    if ((y1 + h1 / 2.0F < y2 + h2 / 2.0F) && (!player1.collidesY))
    {
      player1.physics.VY = Math.abs(player1.physics.VY);
      player1.collidesY = true;
      //both players have to repel each other
      if (player1.getPos().x < player2.getPos().x)
      {
        player1.physics.VX -= 5.0F;
        player2.physics.VX += 5.0F;
      }
      else
      {
        player1.physics.VX += 5.0F;
        player2.physics.VX -= 5.0F;
      }
    }
````

Another situation is given when we deal with **hit boxes**, the kind of rectangles that if touched create a damage effect. In this game I am using a further attribute to distinguish the collision from damaging and not damaging effects by the boolean **hits**. For example:

![Hit Collision](https://image.ibb.co/k4Zc97/Collision_Detection_Natsu_3.png)

This hit animation from the character Natsu shows the parts of the body that would deal damage when in contact with one green box from the enemy. In order to approve this, we have to check the hits parameter. Hence, in this picture three collision boxes should have the hits parameter set to **true**