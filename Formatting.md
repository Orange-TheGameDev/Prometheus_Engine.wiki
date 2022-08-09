# How To Format Your Prometheus Game A.K.A How To Make Your Game Work


### Game Loops

There are two different kinds of game loops used in Prometheus development:

**Interval** and **Animation**

Don't let the names fool you, animation loops aren't just for animating things.

Animation loops are generally used for web games, whereas if you're using NodeJS

to port to desktop, you may want to use an Interval loop.


Interval loops are done like this:


function doStuff(){
    //game code here
    tick();
}

setInterval(doStuff, 16);


meaning that the function doStuff will repeat every 16 milliseconds.

Animation loops are done like this:

window.requestAnimationFrame(gameLoop);

function gameLoop() {
    //game code here
    tick();
    window.requestAnimationFrame(gameLoop);
}


### The Tick Function

