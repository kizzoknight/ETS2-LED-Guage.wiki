# Required Parts:
### WS2812B ring LED's 45 mm\
https://hobbycomponents.com/displays/666-45mm-ws2812b-16-rgb-led-ring (you don't need these exact ones, just ensure they are WS2812B and 45 mm outer diameter 
### Any Arduino Supported By SimHub (Arduino Clones should work so long as the chip is the same) \
Arduino Leonardo\
Arduino Nano\
Arduino Uno\
Arduino Mega\
Arduino Duemilanove\
Arduino Pro Micro

### Step One
Install SimHub https://www.simhubdash.com/ 

### Step Two
Go to the games tab on Simhub and configure the game for ATS/ETS2 

### Step Three
Go to the Arduino tab on the left
![StepThree](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/0a41a471-6d04-4848-ba87-96cf5150b4f6)

### Step Four
Go to the My Hardware Tab Along the Top
![StepFour](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/2dd1176f-b88d-4f07-894c-17babc5ea530)

### Step Five
Press Open Arduino Setup Tool and press start from scratch
![StepFive](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/873e8143-3abf-48f3-b718-34b8ab1b411e)

### Step Six
Select the Arduino you have connected from the Board drop down list, then select your Arduino from the Arduino serial port drop down \
it should be named 'COMXX - Your Arduino' the XX will be a number this number does not matter
![StepSix](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/6844a45c-f54a-453e-8c97-b6e43e4598b0)

### Step Seven
Give your board a name on the left side under the General tab, by default its 'SimHub Dash'
![StepSeven](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/6ad080cb-4041-4e1a-a72f-5acdfc9eca8b)

### Step Eight
Scroll down on the left until you find 'WS2812B RGB LEDs count' increase this number for the amount of LED's you have \
e.g. one ring would be 16 LEDs, 2 rings would be 32 LEDs 
![StepEight](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/35951316-46c6-45d9-a916-3749ac9c4076)

### Step Nine
Select which digital pin you would like to use or use the one that it assigns by default

### Step Ten
Keep the window you were just on open while you wire up the LED's. Connect the 5V or + or VCC on the LED's to 5V on the Arduino. \
Connect the GND or - to the GND on the Arduino, then connect the DIN or the IN pin

### Step Eleven
Back on SimHub select the I understand Box and press upload to Arduino \
![StepEleven](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/2cdf860e-6ebf-4a84-bc90-7198e6621087)

Back on the My Hardware tab, your Arduino should show up with its name and saying connected
![StepEleven2](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/d55d1f6e-fcd2-4b66-b121-3722d9ce1da4)

### Step Twelve
Go to the RGB LEDs tab and delete the defaults ones that are there. You can do this by hovering over the name and a bin icon will show up
![StepTwelve](https://github.com/kizzoknight/ETS2-LED-Guage/assets/55956476/de8cbf64-2ed5-426e-b6b6-ab9475b5eaf7)

### Step Thirteen
Click the add effect button in the top right and scroll down to 'Custom Formulas Gradient' then press add. Open the settings of this effect \
by pressing the drop-down arrow

### Step Fourteen
Set your start position for which ring you want. If you are using one ring it would be position 1 if it's the second ring it would be position 17 \
change the LED count to 16

### Step Fifteen
#### Sleep LED's
Press the edit button under 'Value Formula' paste the following and press okay \
`[GameRawData.CommonValues.NextRestStop.Minutes]` \
Set the end value to 660 \
If you want it to blink when you are getting close to needing a rest, select the Allow Blinking check box and set the number to 600 \
then press the edit under that and paste the following \
`if([GameRawData.CommonValues.NextRestStop.Minutes]<66,True, False)` \
Change the colours to what ever you want
#### Fuel LED's
Press the edit button under 'Value Formula' paste the following and press okay \
`[FuelPercent]` \
Set the end value to 100 \
If you want it to blink when you are getting low on fuel, select the Allow Blinking check box and set the number to 600 \
then press the edit under that and paste the following \
`[FuelPercent]<20` \
Change the colours to what ever you want

### Then test in game and all should work









 
