## What Will We be Making?

We will be making a simple game where you collect diamonds to add to your score.

## Creating The Player Sprite

To create a sprite, create a new image (`let img = new Image();`) then set it's source to be the image you'd like (`img.src = "path-to-image.png";`). 

After we have the image, we need to create a sprite to hold it.

`let playerSprite = new Sprite(img, 50, 50, 64 64);`

Now that we have a sprite, let's make a player to attach it to.