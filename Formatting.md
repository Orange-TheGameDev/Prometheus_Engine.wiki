# How To Format Your Prometheus Game A.K.A How To Make Your Game Work


## Game Loops

There are two different kinds of game loops used in Prometheus development:

**Interval** and **Animation**

Don't let the names fool you, animation loops aren't just for animating things.

Animation loops are generally used for web games, whereas if you're using NodeJS

to port to desktop, you may want to use an Interval loop.


Interval loops are done like this:


`function doStuff()`

`setInterval(doStuff, 16);`


meaning that the function doStuff will repeat every 16 milliseconds.

Animation loops are done like this:

`window.requestAnimationFrame(gameLoop);`

`function gameLoop() {`
`    window.requestAnimationFrame(gameLoop);`
`}`






## The Tick Function

the tick function (wrote as `tick();`) is a function that does some of the heavy lifting for you.

Don't want to make a for loop that goes through every sprite and draws them to the screen? Me neither.

Tick covers things like that for you. It also clears the canvas so you don't get eyesores like this:

![image](https://user-images.githubusercontent.com/90574343/183781429-3c545bf9-84d0-41d6-8572-21d396043cf1.png)

Always make sure to write `tick();` at the bottom of your game loop to avoid things like this.










