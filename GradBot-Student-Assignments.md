## Lab 1: Project Grad Robotics

### Introduction

In this assignment, you will construct a function that will allow you to easily set your robot’s translational and rotational speeds. This function will be a handy function, and we will make use of it throughout future lab assignments.

---

**Recall** that the kinematic model of our robot consists of the following equations:

1. x translational speed in m/s $$V_{x}= \frac{r}{2}(S_{left}+S_{right})$$
<br>

2. yaw rotational speed in radians/s $$V_{yaw}= \frac{r}{L}(S_{left}-S_{right})$$
<br>

3. motor speed in radians per second $$S_{m}= \frac{(Power⋅6.80)}{100}$$
<br>

4. r=0.065 m, L=0.238 m

---

### Procedure

1. Working as a class, solve the equations so that given a desired *V<sub>x</sub>* and *V<sub>yaw</sub>*, we can compute a corresponding power setting for the motors.

2. Type in the following skeleton of a function:


```
function setSpeed(vx, vyaw) {
    const r = 0.065;    //wheel radius
    const l = 0.238;    //axel length
    var sleft;          //left speed
    var sright;         //right speed
    var lpower;         //left power
    var rpower;         //right power
    
    // Compute lpower and rpower
    // YOUR CODE HERE

    left.setPower(lpower);
    right.setPower(rpower);
}
```
 
3. Complete the function by implementing the math that you developed in step 1 in the part that says “YOUR CODE HERE”.

4. Use your function to perform the following actions:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. Have your robot roll forward 1 meter.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; b. Have your robot roll in a circle that is 2 meters in diameter.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; c. Have your robot stop after completing the circle.
	
5. Open notepad and create a file on your flash drive called “functions.txt”, copy the setSpeed function into this file so we can use it again later.

6. Download your robot.txt file from the robot simulator and submit your file on 
https://tinyurl.com/robotics-turnin. For “assignment” put “Lab 1”. You may also want to save your robot on your flash drive for later.

---

## Lab 2: Turtle Graphics

### Introduction

In this lab, we will be implementing turtle graphics. Turtle graphics is a classic way to introduce programming and robotics. The idea is that your robot will use a marker to draw on the floor as it moves, and you will write programs to draw creative images.

---

### Preparing the Robot

1. Add a marker to your robot. The best place for the marker to be is in the center of your robot, so don’t move it once you add it. The final robot should look something like this:
 
![image](https://user-images.githubusercontent.com/118202559/222968462-76d41025-c60c-419c-b488-29c746478403.png)

2. Rename the marker part to “marker” as shown above.

---

### Coding the Turtle Functions

1. Enter the functions as shown in the section titled "Turtle Functions" in Lab 2.
2. Copy all your new functions into the “functions.txt” file on your flash drive. These may prove useful!
3. Take a look at the function “toRadians”

**Note:** Turtle graphics uses degrees, not radians in their commands as this is easier to think of while drawing shapes.

4. Take a look at the four basic turtle commands:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. forward(d)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; b.	back(d)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; c.	turnLeft(d)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; d.	turnRight(d)

5. Take a look at the reference for the marker. You can raise and lower the pen, and you can change its color.

---

### Draw a Square

1. Enter the following code below the line of slashes:

```
marker.penUp();
await forward(5);
await turnRight(90);
await forward(5);
await turnLeft(90);
marker.penDown();

for(var i=1; i <= 4; i = i+1) {
  await forward(2);
  await turnRight(90);
}
```

---

Write a program to draw your own interesting figures. This could be a scene of some kind, or a geometric shape. The key thing is that you experiment with what your robot can do! The best pictures will be awarded a certificate at the end of the summer institute.

To submit your assignment, email a screenshot of your picture and your robot.txt file to [relowe@pstcc.edu](mailto:relowe@pstcc.edu). Make the message’s subject: “<Your Name> Lab 2”
### Getting Creative and Submitting your Assignment




2. Look at the “for” loop and note how it repeats its contents a fixed number of times.

3. Alter the code so that your turtle makes left-hand turns instead of right-hand turns.

4. Alter the code so that your turtle moves backward instead of forward.


## Lab 3: Braitenberg Vehicles



---

## Lab 4: Obstacle Avoidance

---

## Lab 5: Battle Bots

---

## Turtle Graphics Examples
