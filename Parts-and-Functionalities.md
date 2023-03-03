# Getting Started

GradBot is an incredible tool to learn the basics of programming in a user-friendly environment! Students can easily create fun projects to show off their creativity, practice coding skills, and even battle other robots in an arena!

We know you're excited to jump in and start coding, so we made the startup process super easy! All you need to do is follow the link below and you'll be ready to begin!

Enjoy!

Link to run GradBot -->[https://relowe.github.io/gradbot/](https://relowe.github.io/gradbot/"https://relowe.github.io/gradbot/")

# Navigating GradBot

When first starting GradBot, you are welcomed by a simple screen with a coordinate plane, a car without any functions, and an array of menu options. Here is what we call ground zero!

<br />

**Simulate Screen:**

At ground zero you have many options, but most are useless without code. Here we can move the robot around, add objects such as walls and lights to the field of play, and even supply our robot with some enemies to fight! We will be discussing many of these functions in later sections so skip ahead if need be.

At the top of the GradBot simulator are three tabs, Simulate, Build, and Code. We will now transfer over to the Build tab.

<br />

**Build Screen:**

In this section we find the ability to modify the robot. This means adding parts and creating a more useable car. Some parts are meant for offensive abilities, such as the laser. Some parts add creative features like the marker, but each offers its own ability to be readjusted and coded for your needs.

<br />

**Code Screen:**

Finally, we move on to the Code section. Although it's blank now, soon it will contain all the parts you need to run your robot to its full potential. You will also notice that a Part List is provided on the side. This will allow you to understand what functions can be used for each part to help it operate. More on functions to come.

# Parts

The parts offered in GradBot are listed below. Their functions and explanations are also listed alongside them.

- ## Motor

**Functionality:** The motor's main responsibility is to move the robot around the play area. It it capable of going between the speeds of -100 and 100.

**Note:** A positive number provides movement forward, a negative number provides movement backwards.

**Code:** The motor is controlled using the following functions:

```left.setPower(p);```

```right.setPower(p);```

The variable p determines the speed of the robot as well as the direction of movement.

**Default:** The name of each wheel may be changed as well as the outline color and the fill color. By default, the names of the wheels are "right" and "left" and each have an outline of black with a white fill color.

**Tips:**

Setting both wheels to the same value will provide a consistent movement pattern either forward or backward. By varying the wheel speed, the vehicle can be turned in a circular motion.

- ## Marker:

**Functionality:** The main functionality of the marker is to draw in the space with a chosen color. This can be used to make a picture or track the robot's movement across the arena.

<br />

**Default Info**: The default name for the Marker is the next created part number, so this will need to be changed to be more specific such as "Marker" or "RedMarker".

<br />

**Note:** For the following examples we will name our marker "Marker". You can change the marker's name by selecting the marker under the build tab and changing its name.

<br />

**Code:**

To begin drawing we will use the following function:

```Marker.penDown();```

To stop the marker from drawing, we will use the function:

```Marker.penUp():```

**Note:** By default the pen is up. It will not draw unless placed down.

<br />

**Change Colors:** The color of the marker can also be changed. This will add a bit of creativity to whatever you wish to draw. To do this we will use the following code:

```var color = "blue";```

```Marker.setColor(color);```

Here we set a variable named color equal to the color blue. Then we set the marker on our vehicle to the color blue. Now our robot is ready to draw blue lines!

<br />

**Additional Functions:** The last two functions the marker possess are for getting the current color of the marker and seeing if the marker is currently drawing.

To get the current color of the marker we use:

```Marker.color```

To see if the pen is currently drawing you can use:

```Marker.penDrawing```

The benefits of the two previous statements come when doing loops, conditional statements, etc. which will be discussed later in the code section.

- ## Light:

**Functionality:** The light serves as somewhat of a beacon. It serves as a target for other robots and is a requirement in the battle arena.

<br />

**Default Info:** The default name for the light is part# with the number being how many parts created so far. It is recommended you change this to a more useable name such as Light.

<br />

**Code:** The only function available for the Light is as follows:

```Light.setColor(c)```

The variable c is being used to define a color. For instance, we can set c to be "blue" like when using the marker.

- ## Light Sensor:

**Description:** The light sensor is designed to measure the intensity of the sensed light.

<br />

**Code:**

This is done by using the following command:

```lightSensor.intensity```

<br />

**Default Info:** In this example we have named our Light Sensor "lightSensor" but you may wish to rename it something else.

- ## Range Sensor:

**Description:** The range sensor gives your robot the ability to know how far away it is from an object. This can be used to avoid objects or maneuver through a course.

<br />

**Code:**

To find the distance we will use the following command:

```rangeSensor.distance```

<br />

**Default Info:**

In our example our variable is named rangeSensor, but you may wish to rename it to something else.

- ## Laser:

a. The laser is the most offensive piece of equipment that your robot may use. The laser is used in combat scenarios.

b. To use the laser, you will use the following function:

```laser.fire();```

Tip: Make sure to use a delay to avoid glitches! We'll go over this more in the code section.

- ## Chassis:

a. The Chassis is the body of the robot that acts as a place to position other components such as the Laser, Light, etc.

b. The default name for the Chassis is "chassis" and it has an outline color of black with a fill color of white. These may be changed to provide any valid color combination.

c. The Chassis itself does not contain any functions.