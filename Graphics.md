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
