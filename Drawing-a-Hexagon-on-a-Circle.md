# Drawing a Hexagon on a Circle
- The `Jump-Border` is a hexagonal barrier meant to show when you are about to initiate a jump and enter another parsec. 
- I got the idea when I was encountering freezing issues (probably unrelated) when trying to draw borders on the map with big sprites. 
- Why draw big sprites and not have one just follow where you are on the map? This sounded like an intriguing idea. 
- If I could figure out how to draw their positions consistently, then I could have a moving border.

## class `JumpBorder()`
`class JumpBorder(): def __init__(self,origin,d_out=510,troubleshooting=False):`
### Imagining the Circle
- `origin` is the center of the circle.
- `d_out` is the "distance out" from the center; the radius, arbitrarily chosen at `510`.
- `troubleshooting` is a boolean feature that, when `True`, will print out details of the process that takes place in the function. 
### Easy Borders: North & South
The North and South borders, `self.N` and `self.S`, are the easiest to draw. Their positions are just the `origin[1]` (`y`) with the difference of the radius, `d_out`. `BorderObjects` are basic `GameObjects` with a `direction` so that they can be rotated. `x = BorderObject((pos_x,pos_y),rotation_in_degrees_probably)`. I say 'probably' because I haven't checked and the math seems to work out. 
- `self.N = BorderObject((origin[0],origin[1]-d_out),0)`
- `self.S = BorderObject((origin[0],origin[1]+d_out),180)`

The barrier sprite naturally points down, so the South border is rotated by `180 degrees`. Likewise, the movement after creation is relatively easy. No matter where the ship is, the barrier will always align with the ship's `x` position.
```
# in JumpBorder
    def realign(self,vessel):
        vx = vessel.position[0]
        self.N.position[0] = vx
        self.S.position[0] = vx
```
### Positioning the Other Barriers
The other directions take a little bit more math to create. Each of the barrier's `position[0]` (`x`) can be calculated if we know the cosign of the angle around the circle that we want to place it. We can do the same thing for `position[1]` (`y`) and sine. Here is the 'correct' math for the North-East barrier: 
```
# in JumpBorder.__init__():
        NE_a = radians(330)
        NE_x = origin[0]+(d_out*cos(NE_a))
        NE_y = origin[1]+(d_out*sin(NE_a))
        self.NE = BorderObject((NE_x,NE_y),300)
```
You'll need to import `radians, sin, cos, tan` from `math`. I'm not sure of the total efficacy of all this math. `ANGLE` represents the angle of the circle that will need to be turned into radians before putting it into the `cos` or `sin` equation, and the `MODEL` represents the angle of the model that we put in with the `BorderObject`. 
![compass](https://github.com/user-attachments/assets/c50057df-cc08-4027-813c-dd6e1b230e0e)

```
DIRECTION  ANGLE MODEL
---------  ----- -----
NORTH       N/A     0 
NORTH-EAST  330   300 <--  -30
SOUTH-EAST   30   240 <-- +210
SOUTH       N/A   180
SOUTH-WEST  150   120 <--  -30
NORTH-WEST  210    60 <-- -150
```
### Determining Slopes and Intercepts
Here's where the meat of the problem is. I need to find the general formulas for the other