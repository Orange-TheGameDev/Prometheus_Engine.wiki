# SPRITE
A rather basic object, a sprite is used for showing images on the screen.

### Sprite Arguments:
there are 5 arguments required to make a sprite: _image, x, y, width, height_.

Example: `const sprite = new Sprite(img, 50, 50, 64, 64);`

This will create the image 'img' at 64 on the X axis, and 50 on the Y axis. The sprite will be 64 x 64 pixels.

### Sprite Functions:
Attach(Object) - This function will pin the sprite to another object, and the sprites position will always be the same as the object.