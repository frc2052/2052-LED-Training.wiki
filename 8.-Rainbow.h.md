If you found the last exercise of creating a **.h** and a **.cpp** file for pulse frustrating, especially the need to have your private variables declared in a completely separate file from your logic, you aren't alone. A quick search on StackOverflow.com will show you there are many debates on whether we should still be doing things the "old way" now that computers have so much more RAM and speed. The answer is, "it depends". If you prefer convenience over style, and your programs are small, there is a general consensus that you may just want to put everything in your header files. As a Java developer, you will probably prefer this approach.

In this next lesson, we will make some LED code that rotates through the rainbow of colors, and we will do it all in the header file. Under the **src** folder in your VS Code explorer, add a new file called "rainbow.h".

Enter this code into the file
```
#ifndef RAINBOW_H
#define RAINBOW_H

#include <FastLED.h>
extern CRGB g_leds[];

class Rainbow
{
private:
    int waitMS = 0;
    int step = 1;
    CHSV rainbowColor = CHSV(0, 255, 255); //initialize to red

public:
    void init(int delay){
        waitMS = delay;
    }

    void update(){    
        if (rainbowColor.hue + step > 255)
        {
            rainbowColor.hue = 0;
        }
        else
        {
            rainbowColor.hue = rainbowColor.hue + step;
        }

        fill_solid(g_leds, NUM_LEDS, rainbowColor);
        FastLED.show();
        delay(waitMS);
    }
};

#endif
```

Everything in this file should look similar to what we did in the `pulse.h` and `pulse.cpp` files, but now it is combined into a single file. Java developers will likely be much more comfortable with this way of creating a class.

Let's quickly discuss what is different about the logic in this code compared to the pulse code. Instead of changing the Value (bightness) of the HSV color, we are now changing the Hue. Changing the Hue will rotate us through the rainbow of colors. Rather than going from 0 to 255 and back down, in this case we are starting over at zero, because the values of Hue start and end with red, like going in a circle. We have also implemented a delay in milliseconds between each color change. This will determine how fast the colors cycle. You can try different values for delay and step to see the impact.

To test your code add the include for `rainbow.h` to 'main.cpp' create a new rainbow object. Initialize and update it. You will need to comment out the update for pulse to avoid both objects stepping on each other.

Your 'main.cpp' program should now look like this
```
#include <Arduino.h>  //include library
#include <FastLED.h> //include library
#include "constants.h"
#include "pulse.h"
#include "rainbow.h"

CRGB g_leds[NUM_LEDS]; //create our LED array object for all our LEDs
Pulse gold = Pulse();
Rainbow rb = Rainbow();

void setup() {
  FastLED.addLeds<CHIP_SET, DATA_PIN, COLOR_ORDER>(g_leds, NUM_LEDS);
  FastLED.setMaxPowerInVoltsAndMilliamps(VOLTS, MAX_AMPS);
  FastLED.setBrightness(BRIGHTNESS);
  FastLED.clear();
  FastLED.show();
  gold.init(CRGB::Gold);
  rb.init(100);
}

void loop() {
//  gold.update();
  rb.update();
}
```



