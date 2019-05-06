# Methods

- [clear](https://github.com/gentlemans-club/notpi/wiki/API-Reference#clearself-args) - Clears the LED matrix with a single colour, default is black / off
- [show_message](https://github.com/gentlemans-club/notpi/wiki/API-Reference#show_messageself-text_string-scroll_speed1-text_colour255-255-255-back_colour0-0-0) - Prints a string of text to the terminal
- [show_letter](https://github.com/gentlemans-club/notpi/wiki/API-Reference#show_letterself-s-text_colour255-255-255-back_colour0-0-0) - Prints a single text character to the terminal
- [set_pixels](https://github.com/gentlemans-club/notpi/wiki/API-Reference#set_pixelsself-pixels) - Accepts a list containing 64 smaller lists of `[R,G,B]` pixels and updates the LED matrix
- [get_pixels](https://github.com/gentlemans-club/notpi/wiki/API-Reference#get_pixelsself) - Returns a list containing 64 smaller lists of `[R,G,B]` pixels representing what is currently displayed on the LED matrix
- [set_rotation](https://github.com/gentlemans-club/notpi/wiki/API-Reference#set_rotationself-r0-redrawtrue) - Does nothing except update the screen
- [set_pixel](https://github.com/gentlemans-club/notpi/wiki/API-Reference#set_pixelself-x-y-args) - Updates the single `[R,G,B]` pixel specified by x and y on the LED matrix
- [get_pixel](https://github.com/gentlemans-club/notpi/wiki/API-Reference#get_pixelself-x-y) - Returns a list of `[R,G,B]` representing the pixel specified by x and y on the LED matrix
- [load_image](https://github.com/gentlemans-club/notpi/wiki/API-Reference#load_imageself-file_path-redrawtrue) - Accepts a path to an 8 x 8 image file and updates the LED matrix with the image 
- [flip_v](https://github.com/gentlemans-club/notpi/wiki/API-Reference#flip_vself-redrawtrue) - Flips the image on the canvas vertically
- [flip_h](https://github.com/gentlemans-club/notpi/wiki/API-Reference#flip_hself-redrawtrue) - Flips the image on the canvas horizontally
- [update](#updateself) - Updates the NotPi screen according to the state of `self.pixels`

_______________________________________________________________________________

### class NotPi(self, scale=16, init_pygame=True)

#### clear(self, *args)
Clears the LED matrix with a single colour, default is black / off
e.g. 
```python
ap.clear()
```
or
```python
ap.clear(r, g, b)
```
or
```python
colour = (r, g, b)
ap.clear(colour)
```
##### Parameters
- 

#### show_message(self, text_string, scroll_speed=.1, text_colour=[255, 255, 255], back_colour=[0, 0, 0])
Prints a string of text to the terminal. This is a simple replacement for sense-hat's implementation which scrolls a string of text across the LED matrix using the specified speed and colours

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### show_letter(self, s, text_colour=[255, 255, 255], back_colour=[0, 0, 0])
Prints a single text character to the terminal. This is a simple replacement for sense-hat's implementation which displays a single text character on the LED matrix using the specified colours

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### set_pixels(self, pixels)
Accepts a list containing 64 smaller lists of `[R,G,B]` pixels and updates the LED matrix. R,G,B elements must intergers between 0 and 255

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### get_pixels(self)
Returns a list containing 64 smaller lists of `[R,G,B]` pixels representing what is currently displayed on the LED matrix

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### set_rotation(self, r=0, redraw=True)
Does nothing except update the screen. The sense-hat implementation sets the LED matrix rotation for viewing, adjust if the Pi is upside down or sideways. 0 is with the Pi HDMI port facing downwards

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### set_pixel(self, x, y, *args)
Updates the single `[R,G,B]` pixel specified by x and y on the LED matrix

Top left = 0,0 Bottom right = 7,7
e.g. 

```python
ap.set_pixel(x, y, r, g, b)
```

or

```python
pixel = (r, g, b)
ap.set_pixel(x, y, pixel)
```
| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### get_pixel(self, x, y)
Returns a list of `[R,G,B]` representing the pixel specified by x and y on the LED matrix. Top left = 0,0 Bottom right = 7,7

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### load_image(self, file_path, redraw=True)
Accepts a path to an 8 x 8 image file and updates the LED matrix with the image

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### flip_v(self, redraw=True)
Flips the image on the canvas vertically

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### flip_h(self, redraw=True)
Flips the image on the canvas horizontally

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |

#### update(self)
Updates the NotPi screen according to the state of `self.pixels`

| Parameter | Description |
| --- | --- |
| `` |  |
| `` |  |