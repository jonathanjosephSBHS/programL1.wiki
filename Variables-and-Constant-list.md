**_VARIABLE LIST_**

var canvas,canvasContext for the main display

_____var difficulty = '' ,to know the difficulty the player has inputted

var name = '' ,to know the name of the player

var lanes4 = new Image(); var car = new Image(); var car2 = new Image(); var player = new Image();to input the sprites

var playerXpos = 350; and var playerYpos = 800 - PLAYER_HEIGHT; var playerXspeed = 5; and var playerYspeed = 5; to navigate it around the screen

var leftKeyPress = false; var rightKeyPress = false; var upKeyPress = false; var downKeyPress = false; indicating if the key is pressed or not

const LEFT_KEY = 65; const RIGHT_KEY = 68; const UP_KEY = 87; const DOWN_KEY = 83; to assign w, a, s, d as movement keys

var score = 0; which counts the score

var cars = []; to make the array

var totalCars = 8; to input the amount of cars to put on screen

var carCounter = 0; to indicate which car is being optimized

var gameRun = true; to enable and disable the losing screen

const CAR_WIDTH = 100; and const CAR_HEIGHT = 50; to determine the size of the car

var carD = ''; to indicate which car is going which direction


These are just some of the main variables most commonly seen during coding

_**FUNCTION LIST**_

function mainloop to run the whole game in a repeating pattern

function keyPressed to input when a key is pressed ( w,a,s,d )

function keyReleased to input when a key is released ( w,a,s,d )

function makecars to shift, change specific values relating to the car (carXspeed, carXpos etc)

function drawcars to draw the cars on the canvas 

function movecars to input , speed, place of spawn, collide, loop through screen etc will work

function playermove to connect the keybinds and using if statements to make the player move on screen

function colorRect to display anything related to flat colors ( losing screen )

function drawImg to display any images ( car, lanes, player etc )

function drawText to display any sort of text ( Score, losing screen )