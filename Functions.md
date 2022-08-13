## Write
The write function takes 3 arguments: text, x, and y.

write will draw text at the specified X and Y position.

**Example:**

`write("Hello, world!", 50, 50);`


## addAudio
The addAudio function takes 2 arguments: name, and path.

addAudio adds an audio file to play later.

**Example:**

`addAudio("Pickup", "sounds/Pickup.wav");`


## playSound
the playSound function takes 1 argument: sound

playSound will play a previously loaded audio file from the start.

**Example:**

`playSound("Pickup");`

## keyDown
the keyDown function will check if a key is being pressed.

**Example:**

```
if (keyDown[space]){
    score++;
}
```

**Notes: **

keyDown is different from other functions and uses square brackets to pass arguments.

everything is lowercase except for numbers, which are all capital (example: keyDown[ONE])



