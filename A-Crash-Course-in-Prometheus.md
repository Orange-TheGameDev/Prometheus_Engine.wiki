## Setting Up The Project

### What you will need
 - An IDE with JavaScript support
 - A browser of your choice
 - the Prometheus folder and the Boilerplate.html file

### How to start the project
Create a folder named after your game. Copy Boilerplate.html and the Prometheus folder into it.
After that, create a file called "main.js". Open the file in your IDE of choice and you're ready
to start!


## What Will We be Making?

We will be making a simple game where the player collects objects to add to their score.

![image](https://user-images.githubusercontent.com/90574343/184002875-fb791c84-0486-444e-90fc-eb3fbba15b71.png)

### Before anything Else
We need to set up the canvas. Luckily, Prometheus has a built in function for this!

I'm going to set up my canvas to be 800 x 600 pixels. Set yours to be whatever you like.

`setupCanvas(800, 600);`

## Creating The Player Sprite

To create a sprite, create a new image (`let playerImg = new Image();`) then set it's source to be the image you'd like (`playerImg.src = "path-to-image.png";`). 

After we have the image, we need to create a sprite to hold it.

`let playerSprite = new Sprite(playerImg, 50, 50, 64 64);`

But before we can make the player, let's make a game loop.

## Making The Game Loop

create a function called gameLoop, and inside we wil put the tick function.

After that, we'll set an interval to have the function run every 16 milliseconds.

```
function gameLoop(){
    tick();
}

setInterval(gameLoop, 16);
```

Now that we have a simple game loop, we can start making stuff. But first, let's make sure

our code matches. Here's what your script should look like:

```
setupCanvas(800, 600);

let playerImg = new Image();
playerImg.src = "path-to-image.png";

let playerSprite = new Sprite(playerImg, 50, 50, 64 64);

function gameLoop(){
    tick();
}

setInterval(gameLoop, 16);

```

## Creating the player

Now, we're going to create a kinematic body called player (`let player = new KinematicBody(50, 50, 128, 128);`).

After that, we're going to attach the player sprite to the kinematic body. Inside of the game loop add this line:

`playerSprite.attach(player);`

This will make it so the sprite will always be at the player's position.

Next up, we're gonna make it move.

first, create 3 variables: playerX, playerY, and speed. set playerX and playerY to 0, and set speed to 5 (adjust to your liking).

Next, create a function called playerMove.

```
function movePlayer(){
    
    hspd = 0;
    vspd = 0;
    
    if(keyDown[w]){
        vspd -= speed;
    }
    if(keyDown[s]){
        vspd += speed;
    }
    if(keyDown[a]){
        hspd -= speed;
    }
    if(keyDown[d]){
        hspd += speed;
    }
    
    playerX += hspd;
    playerY += vspd;
    
    player.move(playerX, playerY);
    
}
```

In this function, we create two variables: hspd and vspd. hspd is our horizontal speed and vspd is our vertical speed. depending on what keys

are being pressed, we'll add or subtract the speed variable from hspd/vspd.

We then add hspd and vspd to playerX and playerY and move our player to that new position.

Call the function in your game loop and now we have a moving player.

Now your script should look something like this:

```
setupCanvas(800, 600);

let playerImg = new Image();
playerImg.src = "path-to-image.png";

let playerSprite = new Sprite(playerImg, 50, 50, 64 64);

let player = new KinematicBody(50, 50, 128, 128);

function movePlayer(){
    
    hspd = 0;
    vspd = 0;
    
    if(keyDown[w]){
        vspd -= speed;
    }
    if(keyDown[s]){
        vspd += speed;
    }
    if(keyDown[a]){
        hspd -= speed;
    }
    if(keyDown[d]){
        hspd += speed;
    }
    
    playerX += hspd;
    playerY += vspd;
    
    player.move(playerX, playerY);
    
}

function gameLoop(){
    tick();
    playerSprite.attach(player);
}

setInterval(gameLoop, 16);
```

## Creating the Collectible

Create a variable called score and assign it to zero.

Using the same process as the player sprite, create a sprite for the collectible.

Now create a kinematic body, but this time with the X as 200 instead of 50.

Attach the sprite to the body. Next, let's make a function called collectibleLogic.

```
function collectibleLogic(){
    
    if(overlap(player, collectible)){
        
        let new_x = generateRandomInteger(10, 700);
        let new_y = generateRandomInteger(10, 500);
        
        collectible.move(new_x, new_y);
        score += 1;
        
    }
    
}
```

In this function, we check if the collectible is overlapping with the player. If so, we use

Prometheus's generateRandomInteger function to generate new X and Y positions on the screen and then add 1 to the score.

Call this function in the game loop, and rejoice! There is only one thing left to do!

## Display the score

The last step of your journey before you complete the Crash Course in Prometheus Engine.

All it takes is one line using the write function of Prometheus.

Inside of your game loop, add ``write("score" + score, 50, 25);``. Now you've done it, you've completed a game!

Your finished script should look something like this:

```
setupCanvas(800, 600);

let playerImg = new Image();
playerImg.src = "path-to-image.png";

let collectableImg = new Image();
collectableImg.src = "path-to-image.png";

let playerSprite = new Sprite(playerImg, 50, 50, 128, 128);
let collectibleSprite = new Sprite(collectibleImg, 250, 50, 128, 128);

let player = new KinematicBody(50, 50, 128, 128);
let collectible = new KinematicBody(400, 75, 128, 128);

speed = 5;
playerX = 50;
playerY = 50;

score = 0;

function movePlayer(){
    
    hspd = 0;
    vspd = 0;
    
    if(keyDown[w]){
        vspd -= speed;
    }
    if(keyDown[s]){
        vspd += speed;
    }
    if(keyDown[a]){
        hspd -= speed;
    }
    if(keyDown[d]){
        hspd += speed;
    }
    
    playerX += hspd;
    playerY += vspd;
    
    player.move(playerX, playerY);
    
}

function collectibleLogic(){
    
    if(overlap(player, collectible)){
        
        let new_x = generateRandomInteger(10, 700);
        let new_y = generateRandomInteger(10, 500);
        
        collectible.move(new_x, new_y);
        score += 1;
        
    }
    
}

function gameLoop(){
    tick();    

    movePlayer();
    collectibleLogic();
    
    playerSprite.attach(player);
    collectibleSprite.attach(collectible);
    
    write("score:" + score, 50, 25);
}

setInterval(gameLoop, 16);

```



