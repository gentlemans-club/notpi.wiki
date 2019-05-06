# Methods

- [clear](#clearself-args) - Clears the LED matrix with a single colour, default is black / off
- [show_message](#show_messageself-text_string-scroll_speed1-text_colour255-255-255-back_colour0-0-0) - Prints a string of text to the terminal
- [show_letter](#show_letterself-s-text_colour255-255-255-back_colour0-0-0) - Prints a single text character to the terminal
- [set_pixels](#set_pixelsself-pixels) - Set `[R,G,B]` pixels and updates the LED matrix
- [get_pixels](#get_pixelsself) - Returns a list containing `[R,G,B]` pixels representing the LED matrix
- [set_rotation](#set_rotationself-r0-redrawtrue) - Does nothing except update the screen
- [set_pixel](#set_pixelself-x-y-args) - Updates the single `[R,G,B]` pixel specified by x and y on the LED matrix
- [get_pixel](#get_pixelself-x-y) - Returns a list of `[R,G,B]` representing the pixel on the LED matrix
- [load_image](#load_imageself-file_path-redrawtrue) - Accepts a path to an 8 x 8 image file and updates the LED matrix with the image 
- [flip_v](#flip_vself-redrawtrue) - Flips the image on the canvas vertically
- [flip_h](#flip_hself-redrawtrue) - Flips the image on the canvas horizontally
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
Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`colour` | Tuple or List | `(r, g, b)` | A tuple or list containing the RGB (red, green, blue) values of the colour. Each element must be an integer between 0 and 255. Defaults to `(0, 0, 0)`.
Alternatively, the RGB values can be passed individually:|||
`r` | Integer |  `0 - 255` | The Red element of the colour.
`g` | Integer |  `0 - 255` | The Green element of the colour.
`b` | Integer |  `0 - 255` | The Blue element of the colour.

Returned type | Explanation
--- | ---
None |

#### show_message(self, text_string, scroll_speed=.1, text_colour=[255, 255, 255], back_colour=[0, 0, 0])
Prints a string of text to the terminal. This is a simple replacement for sense-hat's implementation which scrolls a string of text across the LED matrix using the specified speed and colours

Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`text_string` | String | Any text string. | The message to scroll.
`scroll_speed` | Float | Any floating point number. | The speed at which the text should scroll. This value represents the time paused for between shifting the text to the left by one column of pixels. Defaults to `0.1`
`text_colour` | List | `[R, G, B]` | A list containing the R-G-B (red, green, blue) colour of the text. Each R-G-B element must be an integer between 0 and 255. Defaults to `[255, 255, 255]` white.
`back_colour` | List | `[R, G, B]` | A list containing the R-G-B (red, green, blue) colour of the background. Each R-G-B element must be an integer between 0 and 255. Defaults to `[0, 0, 0]` black / off.

Returned type | Explanation
--- | ---
None |

#### show_letter(self, s, text_colour=[255, 255, 255], back_colour=[0, 0, 0])
Prints a single text character to the terminal. This is a simple replacement for sense-hat's implementation which displays a single text character on the LED matrix using the specified colours

Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`s` | String | A text string of length 1. | The letter to show.
`text_colour` | List | `[R, G, B]` | A list containing the R-G-B (red, green, blue) colour of the letter. Each R-G-B element must be an integer between 0 and 255. Defaults to `[255, 255, 255]` white.
`back_colour` | List | `[R, G, B]` | A list containing the R-G-B (red, green, blue) colour of the background. Each R-G-B element must be an integer between 0 and 255. Defaults to `[0, 0, 0]` black / off.

Returned type | Explanation
--- | ---
None |

#### set_pixels(self, pixels)
Accepts a list containing 64 smaller lists of `[R,G,B]` pixels and updates the LED matrix. R,G,B elements must intergers between 0 and 255

Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`pixels` | List | `[[R, G, B] * 64]` | A list containing 64 smaller lists of `[R, G, B]` pixels (red, green, blue). Each R-G-B element must be an integer between 0 and 255.

Returned type | Explanation
--- | ---
None |

#### get_pixels(self)
Returns a list containing 64 smaller lists of `[R,G,B]` pixels representing what is currently displayed on the LED matrix

Returned type | Explanation
--- | ---
List | A list containing 64 smaller lists of `[R, G, B]` pixels (red, green, blue) representing the currently displayed image.


#### set_rotation(self, r=0, redraw=True)
Does nothing except update the screen. The sense-hat implementation sets the LED matrix rotation for viewing, adjust if the Pi is upside down or sideways. 0 is with the Pi HDMI port facing downwards

Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`r` | Integer | `0` `90` `180` `270` | The angle to rotate the LED matrix though. `0` is with the Raspberry Pi HDMI port facing downwards.
`redraw` | Boolean | `True` `False` | Whether or not to redraw what is already being displayed on the LED matrix. Defaults to `True`

Returned type | Explanation
--- | ---
None |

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
Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`x` | Integer | `0 - 7` | 0 is on the left, 7 on the right.
`y` | Integer |  `0 - 7` | 0 is at the top, 7 at the bottom.
Colour can either be passed as an RGB tuple: |||
`pixel` | Tuple or List |  `(r, g, b)` | Each element must be an integer between 0 and 255.
Or three separate values for red, green and blue: |||
`r` | Integer |  `0 - 255` | The Red element of the pixel.
`g` | Integer |  `0 - 255` | The Green element of the pixel.
`b` | Integer |  `0 - 255` | The Blue element of the pixel.

Returned type | Explanation
--- | ---
None |

#### get_pixel(self, x, y)
Returns a list of `[R,G,B]` representing the pixel specified by x and y on the LED matrix. Top left = 0,0 Bottom right = 7,7

Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`x` | Integer |  `0 - 7` | 0 is on the left, 7 on the right.
`y` | Integer |  `0 - 7` | 0 is at the top, 7 at the bottom.

Returned type | Explanation
--- | ---
List | Returns a list of `[R, G, B]` representing the colour of an individual LED matrix pixel at the specified X-Y coordinate.


#### load_image(self, file_path, redraw=True)
Accepts a path to an 8 x 8 image file and updates the LED matrix with the image

Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`file_path` | String | Any valid file path. | The file system path to the image file to load.
`redraw` | Boolean | `True` `False` | Whether or not to redraw the loaded image file on the LED matrix. Defaults to `True`

Returned type | Explanation
--- | ---
List | A list containing 64 smaller lists of `[R, G, B]` pixels (red, green, blue) representing the loaded image after RGB conversion.


#### flip_v(self, redraw=True)
Flips the image on the canvas vertically

Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`redraw` | Boolean | `True` `False` | Whether or not to redraw what is already being displayed on the LED matrix when flipped. Defaults to `True`

Returned type | Explanation
--- | ---
None |


#### flip_h(self, redraw=True)
Flips the image on the canvas horizontally

Parameter | Type | Valid values | Explanation
--- | --- | --- | ---
`redraw` | Boolean | `True` `False` | Whether or not to redraw what is already being displayed on the LED matrix. Defaults to `True`

Returned type | Explanation
--- | ---
None |

#### update(self)
Updates the NotPi screen according to the state of `self.pixels`

Returned type | Explanation
--- | ---
None |