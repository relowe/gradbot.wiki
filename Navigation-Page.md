# GradBot Guide

This is an overview, guide, and reference to be used for the GradBot software developed by Dr. Bob Lowe and his students. This guide is designed to help in the development of software and the further a student's understanding of the system and its functionalities.

# Table of Contents

1. [Getting Started](#getting-started)

2. [Navigating GradBot](#navigating-gradbot)

3. [Parts](#parts)

	a. [Motor](#motor)

	b. [Marker](#marker)

	c. [Light](#light)

	d. [Light Sensor](#light-sensor)

	e. [Range Sensor](#range-sensor)

	f.  [Laser](#laser)

	g. [Chassis](#chassis)

4. [Code](#code)

5. [Troubleshooting](#troubleshooting)

6. [Glossary](#glossary)

7. [FAQ](#faq)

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

# Code

### Jump to:

- [System Functions](#system-functions)

- [Conditional Statements and Nesting](#conditional-statements-and-nesting)

- [Loops](#loops)

- [Moving](#moving)

- [Turning](#turning)

- [Drawing](#drawing)
___

The goal of the code section is to help provide a reference for students when starting projects or assignments.

For the following tutorials, we have defined our parts as such:

|Part | Variable Name |
|--|--|
|Left Motor | left |
| Right Motor | right |
| Marker | marker |
| Light | light |
| Light Sensor | lightSensor |
| Range Sensor | rangeSensor |
| Laser | laser |

Note: If you would like to follow along exactly with the following code, you will need to change your part names in GradBot.

## System Functions:

### Delay:

A delay is used to wait for a certain length of time before completing the next segment of the code.

To use a delay, we will use this function:

```await delay(1000);```

In GradBot, we measure delay time in milliseconds. There are 1000 milliseconds in a second. Increase or decrease the milliseconds in the delay to shorten or lengthen the time the delay is active.

### Conditional Statements and Nesting:

==Conditional Statement:== A conditional statement is a set of rules performed if a certain condition is met.

==Nesting:== Occurs when one programming construct is included within another.

The conditional statements we will be discussing are:

**if-then statements**

**if-else-statements**

**nesting statements**

Conditional statements are *widely used and very powerful* when it comes to programming. They have the power to steer a program in a certain direction based on current values. Let's take a look at a basic example and then an example that can be applied to GradBot.

**If-Then Statements** are the most common and widely used conditional statement. They are a fundamental piece in almost all programming languages, and they are super easy to use. Let's build an example to show how they work.

**Example:** Let's say you want to buy a candy bar. You enter the store with $5 and go to the candy section. After picking your favorite candy you go to the checkout and give the cashier the money. They return your change, and you leave with your sweet tooth fulfilled.

In this example, you know that **if** you have enough money to buy the candy **then** you can purchase the candy. The simple program for this would appear as such:

```

if(you have enough money){

get the candy bar

buy the candy bar

get your change

leave the store

}

```

You may wonder, what happens if you don't have enough money for the candy bar? In that case you would not do anything inside of the if statement's brackets. This condition must be met or that section is skipped over.

Let's use the same example but say that your friend Josh has some candy at his house that you can have if you can't get some from the store. This will lead us to what's called an **if-else statement**.

The simple code for a situation like this would appear as such:

```

if(you have enough money){`

Get the candy bar

Buy the candy bar

Get your change

Leave the store

}

else{

Go to Josh's house

Get candy from Josh

}

```

<br />

==Nesting Statements== are when we see statements put inside of statements. The following case is an example of nesting:

```
if(condition){
	if(condition){
	}
}
```
The inner if statement will only execute if the outer if statement is true. For, while, do-while, and all other statements can be nested with eachother. This is a common and incredibly useful practice in computer programming.


## Loops

Loops are used in programming to go over the same section of code multiple times. They help to decrease the code that needs to be written and increase productivity. The three main types of loops we will talk about are:

**For-Loops**

**While-Loops**

**Do-While Loops**

We'll be discussing each loop to ensure the function and purpose of each is clear.

## For Loops

**Definition:** The For-Loop is used to repeat a certain statement a known number of times. This is known as an entry-controlled loop. This means that certain conditions must be met before the loop is executed. It is possible to have a loop not execute at all if it does not meet entry level criteria.

**Pseudo code:**

The structure for a for loop is as follows:

for(control/counter variable; loop condition; increment)

The control/counter variable is used to count the number of times that the loop has been executed. The loop condition tells the loop to continue to loop until the condition is no longer being met, and the increment is used to change the

counter each time the loop is executed.

**Code:**

Let's look at an example of a for loop.

```

var counter= 0;

for(var i = 0; i < 10; i = i + 1){

left.setPower(counter);

right.setPower(counter);

counter = counter + 10;

await delay(1000);

}

```

In this situation we see that the for-loop initializes a variable called 'i'. As long as 'i' is less than 10 the loop will continue to execute. Finally, the last statement increases 'i' by 1 each time the loop operates.  This loop is designed to run 10 times and increment the power of the vehicle by 10 every second until it reaches its max speed.

<br />

## While-Loops

**Definition:**

While-loops are used to execute a section of code until the condition in the while statement is no longer true. This, like the for loop, is an entry-controlled loop. The condition must be satisfied before the loop is executed.

**Code:**

In the example below we will be increasing the car's power by 10 once every second until it reaches 100 (the maximum power).

```

var counter = 0;

while(counter < 100){

left.setPower(counter);

right.setPower(counter);

counter = counter + 10;

await delay(1000);

}

```

The code inside the while loop will execute as long as the value of counter is less than 100. Once the value reaches 100 or is above 100, the while loop will not execute the next time and will continue on.

Note: If you enter a while loop, the **ENTIRE** loop will finish before testing the condition again. This means that values inside will continue to change, even if they no longer satisfy the condition. There is also no guarantee that a while loop will function even once.

<br />

**Do-While Loops:**

**Definition:** These loops are very similar to while-loops, with one major difference. A do-while loop is guaranteed to execute at least one time since its conditional is at the bottom. This is known as an exit-controlled loop.

**Code:**

Let's look at the same example as above but in a do-while loop.

```

var counter = 0;

do{

left.setPower(counter);

right.setPower(counter);

counter = counter + 10;

await delay(1000);

}while(counter<100)

```

If we were to change the value of the counter to 1000, the while loop would skip over the section in the loop whereas the do-while loop would execute the code in the do-while statement at least once before skipping over the loop.

**Summary:** If you find yourself repeating the same sections of code over and over, consider using a loop! It will make your code more manageable as well as increase productivity.

## Moving

a. Forward movement:

```left.setPower(100);```

```right.setPower(100);```

Note: Forward movement can have values in the range of 1 to 100.

b. Backward movement:

```left.setPower(-100);```

```right.setPower(-100);```

Note: Forward movement can have values in the range of -1 to -100.

## Turning

Turning is GradBot is performed by setting the power of one wheel higher than the other. A larger gap in between the power the wheels are set to will result in a smaller turn radius.

a. Left Turn:

`left.setPower(50);`

`right.setPower(100);`

Note: This will create a counterclockwise circle.

b. Right Turn:

`left.setPower(100);`

`right.setPower(50);`

Note: This will create a clockwise circle.

## Drawing:

a. Begin Drawing:

```marker.penDown();```

b. Stop Drawing:

```Marker.penUp();```

<br>**Note:** Stop drawing is on by default.

#  Troubleshooting

**Overview:** This section will discuss possible issues that may arise while using GradBot. Here you will find recommended solutions to those problems. Any issue not discussed should be brought to Dr. Lowe for further clarification.

<br />

**Simulation Issues:**

*Problem:* When firing a laser, the screen appears to freeze.

*Solution:* Use an `await delay(1000);` to combat this issue.

<br />

*Problem:* When using the multispeed feature, the robot is performing differently.

*Solution:*

<br />

*Problem:*

*Solution:*

# Glossary

# FAQ

Question: Who was GradBot created by?

Answer: GradBot was created by Dr. Bob Lowe and work on by his students through various project groups.

## Notes for Creator

Get more info on the light sensor and range sensor

Add information for await delay and multiplication features

Discuss collision detection
