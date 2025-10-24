the graphics engine is what draws things to the screen.
lets go over the functions you can use to do this
## DISPLAY CONFIG

display config is how you setup the graphics engine so it knows how to draw stuff to the screen
<br>it is formatted like this: <br>

     DisplayConfig config(SSD1306, U8G2_R0, I2C_SCL, I2C_SDA, CS_PIN, DC_PIN, RST_PIN, SCREEN_WIDTH, SCREEN_HEIGHT, true);
     //please note that this exact example is not applicable and is just a demonstration

ok lets go over each part in order

***

1st we say what screen type we are using. the current options are `SSD1306`, `SH1106`, and `SSD1309`. you can fairly easily add support for a variety of screens if you know what you are doing.

***

next is screen rotation. this takes a U8G2 rotation value. a good default is `U8G2_R0`

***

Next is SCL and SDA. SCL is what pin your screens SCL wire is connected too. it is a good practice to define this as a variable. SDA is the same thing but for the SDA wire from your screen. SDA is also known as MOSI in hardware SPI screens. here is an example defining both of them
<br>
<br>

    #define SCK_PIN    18  // Custom SCK (clock) pin
    #define SDA_PIN   19 // Custom SDA/MOSI (data out) pin
    //skips some other definitions then passes our SCK and SDA pins 
    DisplayConfig config(SSD1306, U8G2_R0, I2C_SCL, I2C_SDA, U8X8_PIN_NONE, U8X8_PIN_NONE, U8X8_PIN_NONE, SCREEN_WIDTH, SCREEN_HEIGHT, true);

***
Next is CS and DC. these are the CS and DC pins on your screen and are not needed for hardware SPI so can be passed with `U8X8_PIN_NONE`. if in use define in the same way as SCL and SDA.
***
almost there now! reset is optional and can be passed with `U8X8_PIN_NONE` in most cases. it just corresponds to your reset wire on your screen.
***
 screen width and screen height are self explanatory. check the size of your  screen in pixels to get values and define like this:
     #define SCREEN_WIDTH 128
     #define SCREEN_HEIGHT 64
     //128 by 64 seem like fairly normal values and are what our examples use
***
last up is defining wether or not to use hardware I2C/SPI. this is just a true or false value.
***
## FONTS
### SetFontSize()
this function more accurately switches between three default fonts.
there are 3 default fonts bundled (each of varying sizes) with ESP32 that can be selected with the `setFontSize(int)` function. by default it is set to `u8g2_font_ncenB14_tr`. there is also `u8g2_font_5x7_tf`, which can be set by passing 1 through `SetFontSize()`, and `u8g2_font_ncenB08_tr`, which can be set by passing 2. if nothing is passed it will default to `u8g2_font_ncenB14_tr`.

     drawText(x,y,'wow I love default font'); //x and y are dummy values
     SetFontSize(1);
     drawText(x,y,'now I am diffrent');
     SetFontSize(2);
     drawText(x,y,'oh now I'm different again!');
***
### SetFont()
`SetFont()` allows you to change the font to any of U8G2's basic fonts. you can also use a custom font as we will go over later. you can find all of U8G2's fonts [here](https://github.com/olikraus/u8g2/wiki/fntlist8#u8g2-font-list)

    SetFont(u8g2_font_squeezed_r7_tr);
    DrawText(x,y,'Its cramped in here');
    SetFont(u8g2_font_sirclivethebold_tr);
    DrawText(x,y'and now its futuristic');
***
### Custom Fonts
U8G2 can accept custom fonts in the `.bdf` format. lets go over how to get a font into the `.bdf` format.

1. download or create your font at an appropriate scale
2. export as a bdf
3. OR use bdf conv to convert to a bdf
4. paste the data from inside the bdf file into `FontInit.h`

after you do all that you can simply use `SetFont` with whatever you defined as your font name to change to your custom font!

for some more indepth tutorials look here
  
   [U8g2 custom font:tutorial with Fony: Aurduino Forms](https://forum.arduino.cc/t/u8g2-custom-font-tutorial-with-fony/686061)

   [U8G2 docs](https://github.com/olikraus/u8g2/blob/master/doc/faq.txt#L255)

   [BDFConv download](https://stncrn.github.io/u8g2-unifont-helper)
***
some extra info on FontInit.h

if you are tight on space on your device you can completly remove this file as it is only called in `EDGE.h`.
***
## TEXT
### DrawText
`DrawText()` allows you to write text to the screen. it is fairly straight forward just taking an x value, a y value, and a string

    DrawText(x,y,'man i love writing placeholder text'); //x and y can just be any int
    DrawText(69,420,'you can also just pass funny numbers instead of variables);
***
### DrawTextSafe
i have no idea how draw text safe works or what it does so ill just show you the constructor

    drawTextSafe(int x, int y, const char* format, ...); 
    //i think it might??? draw text that doesnt go off the screen but when i tried it it didnt seem to work so idk

***

## SHAPES
### DrawRectangle and DrawFilledRectangle
these two are mostly the same and do what they say on the tin

both just take an X position, a Y postition, a Width, and a Height.

`DrawRectangle()` draws a outline of a rectangle or a frame

`DrawFilledRectangle()` draws a solid rectangle

    DrawRectangle(x,y,w,h); //this draws a outline of a rectangle
    DrawRectangle(10,10,25,25); // you can also directly pass values
    DrawFilledRectangle(x,y,w,h); //this one does the same thing but filled
    DrawFilledRectangle(30,30,25,25); //does this really need explaining?

***
### DrawCircle
`DrawCircle()` allows you to draw a circle to the screen same as the draw rectangles

`DrawCirlce()` draws a filled circle instead of a hollow circle

It takes a X position, a Y position, and a Radius.

    DrawCirlce(x,y,r); //draws a circle
    DrawCircle(10,10,25); //you can also pass ints as usual 
***
### DrawLine
`DrawLine()` draws a line between 2 points

it takes a x position, a y position, a second x position, and a second y position.

    DrawLine(x,y,z,a); //draws a line
    DrawLine(10,10,20,20); //you can still pass ints

***

## Images
### DrawXBM
`DrawXBM()` draws an `.xbm` file to the screen at a given position

`DrawXBM()` takes a X postion, a Y position, a Width, a height, and a .XBM as defined in `BitmapInit.h`

The XBM defined in `BitmapInit.h` must be a `static unsigned char` NOTE THE UNSIGNED! most converter i have found do not include the unsigned.

you can have as many .XBM's as you can fit on your device in `BitmapInit.h`

    //example bitmap init
    #define EDGE_Icon_width 64
    #define EDGE_Icon_height 64
    static unsigned char EDGE_Icon_bits[] = {
    0xE8, 0x17, 0x24, 0x20, 0x22, 0x40, 0xE1, 0x87, 0x22, 0x40, 0x24, 0x20, 0xE8, 0x17, }; 

Width and height are defined by default in `BitmapInit.h` but you can also just pass ints

    //example image load
    renderer.drawXBM(x, y, EDGE_Icon_width, EDGE_Icon_height, EDGE_Icon_bits); //using predefined width and height
    renderer.drawXBM(x, y, 15, 7, EDGE_Icon_bits); //passing ints
    renderer.drawXBM(x, y, w, h, EDGE_Icon_bits); //using variables
    renderer.drawXBM(10, 10, 15, 7, EDGE_Icon_bits); //x and y are also the same
    