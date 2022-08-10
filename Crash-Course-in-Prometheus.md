## What Will We be Making?

We will be making a simple game where you collect diamonds to add to your score.

### Before anything Else
We need to set up the canvas. Luckily, Prometheus has a built in function for this!

I'm going to set up my canvas to be 800 x 600 pixels. Set yours to be whatever you like.

`setupCanvas(800, 600);`

## Creating The Player Sprite

To create a sprite, create a new image (`let img = new Image();`) then set it's source to be the image you'd like (`img.src = "path-to-image.png";`). 

After we have the image, we need to create a sprite to hold it.

`let playerSprite = new Sprite(img, 50, 50, 64 64);`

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

let img = new Image();
img.src = "path-to-image.png";

let playerSprite = new Sprite(img, 50, 50, 64 64);

function gameLoop(){
    tick();
}

setInterval(gameLoop(), 16);

```
