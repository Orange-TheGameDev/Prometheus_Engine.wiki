## Input and Text functions

### keyDown
the keyDown function will check if a key is being pressed.

**Example:**

```
if (keyDown[space]){
    score++;
}
```

**Notes:**

keyDown is different from other functions and uses square brackets to pass arguments.

everything is lowercase except for numbers, which are all capital (example: keyDown[ONE])

### Write
The write function takes 3 arguments: text, x, and y.

write will draw text at the specified X and Y position.

**Example:**

`write("Hello, world!", 50, 50);`

## Audio functions

### addAudio
The addAudio function takes 2 arguments: name, and path.

addAudio adds an audio file to play later.

**Example:**

`addAudio("Pickup", "sounds/Pickup.wav");`


### playAudio
the playAudio function takes 1 argument: audioName

playAudio will play a previously loaded audio file.

**Example:**

`playAudio("Pickup");`


### pauseAudio
the pauseAudio function takes 1 argument: audioName

pauseAudio will pause a previously loaded audio file.

**Example:**

`pauseAudio("Pickup");`

### stopAudio
the stopAudio function takes 1 argument: audioName

stopAudio will stop a previously loaded audio file and set its time to zero.

**Example:**

`stopAudio("Pickup");`

## Delete Things

### deleteObject
the deleteObject function takes 1 argument: objectName

deleteObject will remove an object from the gameObjects list, meaning it will no longer be calculated.

**Example:**

`deleteObject(enemy);`

### deleteSprite
the deleteSprite function takes 1 argument: sprite

deleteSprite will remove a sprite from the sprites list, meaning it will no longer be rendered.

**Example:**

`deleteSprite(enemySprite);`


