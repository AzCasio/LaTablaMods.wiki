The app is built using the Blueprint. The first step was to display a Lorenz system. I used a buffer with a max-size to leave a trail of points and calculated the next value in the update function. All that is encapsulated in an easy to use class (LorenzSystem) that I could use in the blueprint structured app.

## How to use:
The inputs: W gesture resets the drawing, O gesture is used on each side of the screen to rotate the drawing by 90 degrees on the corresponding direction.
Finally two square shaped objects can be placed on two sides of the screen (along the purple lines) and their positions dictate the value of the parameter in the corresponding axis’ equation. (the value can be shown on the object).
If you were to input the O gesture on the right side, the shape would rotate 90 degrees around the Y axis and the view would change to a “side” one (z,y) so the cubes would define B and C.

The equation used is:
xt = x + t * A * (y - x);
yt = y + t * (x * (B - z) - y);
zt = z + t * (x * y - C * z);

As the drawn shape changes, it is automatically re-scaled and centered to best fit the screen but this part still needs some work as some extreme values or fast updates can break it.
