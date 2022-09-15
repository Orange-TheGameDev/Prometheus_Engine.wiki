# Body

The most basic of all objects. 

### Body Attributes
a body has 5 attributes; _name, x, y, width, height_.

These define the position and size of the object.

Example: `var object = new Body("B", 150, 520, 100, 100);`

This will create an object at 150 on the X axis and 520 on the Y axis that has a size of 100 x 100 pixels. It's name will be B.

# Kinematic Body
A Kinematic body is a body that is moved through code.

### Kinematic Body Attributes
A kinematic body has the same attributes as the basic body object.

Example: `var player = new KinematicBody(50, 50, 64, 64);`

This will create an object at 50 on the X axis and 50 on the Y axis that has a size of 64 x 64 pixels.

### Kinematic Body Functions
move(new_x, new_y) - this will move the body to the new x and y positions provided.

# Sprite
A sprite is used to show images on the screen.

### Sprite Attributes
there are 5 arguments required to make a sprite: _image, x, y, width, height_.

Example: `const sprite = new Sprite(img, 50, 50, 64, 64);`

This will create the image 'img' at 64 on the X axis, and 50 on the Y axis. The sprite will be 64 x 64 pixels.

### Sprite Functions
Attach(Object) - This function will attach the sprite to another object, meaning their position and size will always be the same.