# CSEE 5590
## Project
## Team Details:

### Name: Duy Hoang Ho Class ID: 7

### Name: Tonderai Kambarami Class ID: 8

### Name: Cameron Knight Class ID: 12

### Name: Evan Wike Class ID: 32
---------------------------------------------------------------------------------------
## Projects:
### [Break Out – The Game](#breakout)
![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture34.JPG)
***

## Demo Video:
https://youtu.be/4COTRTepHkA
----------------------------------------------------------------------------------------
# Breakout
## I. Introduction
For our project, we decided to re-create a classic arcade game, Breakout. We chose this project because it combined a lot of what we covered in class this semester - Node, NPM, Angular, Firebase, models, and APIs. Angular is used for the frontend, and Firebase for the backend, though Angular also acts as the connection between the two via the AngularFireModule. The actual game itself is rendered entirely with Canvas. Firebase is used for keeping track of user's scores, and displaying a "high score" board.

## II. Objective
The objective of this was to create an angular version of the game breakout with an online component. We fleshed out the game as much as possible, including level progress, powerups, different blocks, and a online leader board. As well as UI features such as multiple sound and visual effects, custom animations and live scoreboards. The goal of the game breakout is to destroy all the blocks without without losing all your balls, and progressively gets more difficult as the game progresses. We wanted to bring a more advanced version of the game along with Angular and we believe we succeeded. 

## III. Approach
The game (without the online component) was built using vanilla JavaScript, we then took that code and ported it to an Angular application. We added level structures, as well as implemented an online leader board using Firebase and the Angular Fire package. Throughout the whole process we ran multiple tests and completed bug fixes for transitions, game functions and extra features.

## IV. Conclusion


## V. Screenshots
HTML layout

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture0.JPG)

Fundamental Variables such as canvas, context, velocity, paddle width and height

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture1.JPG)

Fundamental Variables (continued), such as brick width and height, position variables

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture2.JPG)

Fundamental Variables (continued) such as background music, ball status, size, power, and leaderboard

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture3.JPG)

2 For loops to construct brick arrays, types, and positions

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture4.JPG)

checkPaddleMovement() readjusts paddle’s position based on key presses (left or right), while the second listens to mouse move instead.

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture5.JPG)

Main wrapper function that is responsible for determining what type of collision mechanism to take place, whether it is a normal ball or fire ball, or long paddle vs short paddle

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture6JPG)

Collision mechanism of a fire ball

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture7.JPG)

Collision mechanism of a regular ball

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture8.JPG)

Function that activates and deactivates powerups

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture9.JPG)

Function that play sounds according to the situations

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture10.JPG)

Check whether current score has reached the goal

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture11.JPG)

Function that checks whether the ball has collided with the brick and determine which specific side of the brick the ball collided with, from which the velocity of x and y axes will be determined accordingly.

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture12.JPG)

Function that checks whether a powerup from a destroyed brick has collided with the paddle, if yes, return paddle, else if it goes out of bound, destroy it.

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture13.JPG)

Function that checks whether the ball touches the paddle

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture14.JPG)

Function that checks whether the ball touches the wall (side, top, or bottom)

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture15.JPG)

Function that draws the background image

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture16.JPG)

Function that draws the ball (based on its status)

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture17.JPG)

Function that draws the paddle (based on its status)

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture18.JPG)

Function that sets permanent glow of each brick

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture19.JPG)

Function that draws a brick based on its status

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture20.JPG)

Function that draws a powerup based on its type


![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture21.JPG)

Function that draws score

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture22.JPG)

Function that draws lives

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture23.JPG)

Function that draws the leaderboard

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture24.JPG)

Snippet of code that plays the background music

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture25.JPG)

Function that draws the “click to start” text at the beginning of the game

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture26.JPG)

Function that draws the play button when the main menu first loads

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture27.JPG)

Group of functions that are responsible for setting the ball and speed back to default position

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture28.JPG)

Main draw function that encompasses all the children functions and draws all components comprehensively (based on their status).

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture29.JPG)

Utility and helper functions that determine randomness in types, powerups, and integers

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture30.JPG)

Extra object classes for quick initialization and construction

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture31.JPG)

Progress bar object

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture32.JPG)

Main Menu (raw)

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture33.JPG)

Actual game screen

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture34.JPG)

Paddle expansion Powerup

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture35.JPG)

Fire ball Powerup

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture36.JPG)

Game Over Screen and Leaderboard

![](https://github.com/benamreview/CSEE5590-Group1-Project/blob/master/Documentation/Capture37.JPG)


## V. References:

[W3Schools](https://w3schools.com)

[MDN Tutorial](https://developer.mozilla.org/en-US/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript)

[Stackoverflow](https://www.stackoverflow.com)



