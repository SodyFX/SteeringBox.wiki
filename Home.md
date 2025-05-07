## Downloads
* SimHub - [https://www.simhubdash.com/download-2/](http://www.simhubdash.com/)

## Build Info
There is a lot of soldering going on here so I'd recommend you have some basic skills with a soldering iron before pursuing this project (I barely have any honestly). You will also need heat press tips if you don't already have those. I picked some up on Amazon for my YIHUA 939D+ for cheap.

I made a lot of adjustments to the original creator's button box. I adjusted button placement as well as combined a few of the objects to make it easier to 3D print. The shifter button slots were also adjusted to be much closer to allow faster shifting and better magnet contact. These paddles rely on magnets without springs so they must be light which is why the 3D printed paddles are ideal, but I did space them to 15mm holes so you could use Thrustmaster paddles if you wanted. But again those are SUPER heavy and hard to use with only 6-10 magnets.

There are 3 variations of the shifter paddles. I liked the long variation personally. The flat version is VERY tight to a non-dished wheel so I'd recommend only using those for a dished wheel. They are all a quick print though so test them all out :)

## Arduino Micro pin-out
I recommend unsoldering the 6-Pins from the ICSP to allow more room when putting the box together. The below is if you were looking at the button box from the front. Don't worry too much about copying my order for the below. You can always change assignments in the SimHub Arduino file. EXCEPT for the OLED ports (DC, CS, SCL and SDA) which are required to go into their specific pins on the Arduino Micro. DC and CS can be adjusted in the TFTScreen.h if needed, but SCL and SDA cannot be moved.

* 0 - None (can't use)
* 1 - Funky Switch 1
* 2 - Button Bottom Left
* 3 - Button Bottom Right
* 4 - Encoder Left Switch
* 5 - Encoder Left DT
* 6 - Encoder Left CLK
* 7 - Encoder Right Switch
* 8 - Encoder Right DT
* 9 - Encoder Right CLK
* 10 - Button Top Left
* 11 - Button Top Right Left
* 12 - Button Top Right Right
* 13 - Shifter Right/+
* 14 - Shifter Left/-
* 15 - OLED SCK/SCL
* 16 - OLED SDA/MOSI/COPI
* 17 - None (can't use)
* 18 - Funky Switch 2
* 19 - Funky Switch 3
* 20 - Funky Switch 4
* 21 - RGB LED Board Data
* 22 - OLED DC
* 23 - OLED CS
* 5V - OLED, RGB LED Board & Encoders
* RESET - OLED Reset
* GND - Grounds for everything should tie into either GND port of Arduino Micro

Arduino Micro Pin-Out: https://content.arduino.cc/assets/Pinout-Micro_latest.pdf

This is the end result of the printed face and mid plates with heat inserts (here comes the spaghetti):
![Build 1](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_back4.png)
![Build 2](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_build4a.png)

**FOR THE USB MALE/FEMALE PLUG:**
I soldered the gray colored wire side starting on the V+ port of the female header to the side of the male header where the model number ends (so where the P is, NOT here the J is). Just follow the wires otherwise. DO NOT USE THE SG HOLE ON THE FEMALE SIDE. You don't need it.

I won't go into how to put the shifters together because this YouTube video by the original creator is perfect: https://www.youtube.com/watch?v=kEENwVqYf5s

More Pictures:
![Preview Back 1](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_back1.png)
![Preview Back 2](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_back2.png)
![Preview Back 3](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_back3.png)
![Preview Build 1](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_build1.png)
![Preview Build 2](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_build2.png)
![Preview Build 3](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_build3.png)
![Preview Front 2](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_front2.png)
![Preview Front 3](https://github.com/SodyFX/SteeringBox/blob/main/images/preview_front3.png)

## How To Configure SimHub
After your button box is hot off of the 3D printer, soldered and put together, you'll need to configure it with SimHub. Connect the box to your computer with a Micro USB cable and let's get started. First, we need to program the box with custom protocols.

## Compiling custom Arduino SimHub code on Arduino Micro
* Copy [TFTScreen.h](https://github.com/SodyFX/SteeringBox/blob/main/TFTScreen.h) and [SHCustomProtocol.h](https://github.com/SodyFX/SteeringBox/blob/main/SHCustomProtocol.h) files into `C:\Program Files (x86)\SimHub\_Addons\Arduino\DisplayClientV2` (if you already have custom edits to your SHCustomProtocol.h, add my customizations instead of overwriting your existing file)
* Open SimHub's Arduino IDE (`C:\Program Files (x86)\SimHub\_Addons\Arduino\ArduinoIDE\arduino-1.6.13\arduino.exe`)
* Go to Tools, Board and select **Arduino/Genuino Micro**
* Go to Tools, Port and select your Arduino Micro's COM port
* Remove Comment (//) from `INCLUDE_WS2812B`, `INCLUDE_GAMEPAD`, `INCLUDE_GAMEPADAXIS`, `INCLUDE_ENCODERS` and `INCLUDE_BUTTONS` from DisplayClientV2 file.

![Comment Removal](https://github.com/SodyFX/SteeringBox/blob/main/images/DisplayClientV2_1.png)
* If updating a customized SHCustomProtocol.h, make sure `#include TFTScreen.h` is included on top of the file and all other customizations from [SHCustomProtocol.h](https://github.com/SodyFX/SteeringBox/blob/main/SHCustomProtocol.h) are included as well. If you're just copying my SHCustomProtocol.h, skip this step
* Click on the down arrow on the top right of Arduino IDE and scroll down to TFTScreen.h. Comment out the appropriate line on the top of this file depending on if your OLED screen had a green tab or blue tab on it and then go to File -> Save
* Click the Checkmark on the top left of Arduino IDE to make sure it compiles without errors
* Click the Arrow on the top left of Arduino IDE to upload to your Arduino Micro

## Configuring SimHub for Arduino Micro
* Open SimHub
* Navigate to Arduino -> My Hardware
* Expand the Single Arduino Settings and locate "Custom protocol"
* Click Edit next to Custom protocol
* Copy/Paste this and make sure Use javascript is unselected
`
isnull([DataCorePlugin.GameData.NewData.Gear], '-') + ',' + isnull([DataCorePlugin.GameData.NewData.Flag_Green],0) + ',' + isnull([DataCorePlugin.GameData.NewData.Flag_Yellow],0) + ',' + isnull([DataCorePlugin.GameData.NewData.Flag_White],0) + ',' + isnull([DataCorePlugin.GameData.NewData.Flag_Checkered],0)
`

![Custom Protocol](https://github.com/SodyFX/SteeringBox/blob/main/images/SimHub_CustomProtocol.png)
* Check the box next to COM## - Arduino Micro and click Apply on the bottom of SimHub to connect your Steering Box
* In the middle of SimHub it should say Connected in green and the letter N should appear on your screen

If the screen has a small rainbow-ish colored line on the top/bottom/left/right, try to re-compile the Arduino SimHub code after changing the TFTScreen.h to a different screen type. You may have a different 0.96 Inch screen that has different offsets. Remember to uncheck the Arduino device in SimHub first or else you won't be able to re-upload the compiled Arduino code to it.

## SimHub LED Profile
I highly recommend using Daniel Newman's LED profile. These are just amazing and he has put a lot of work into them. For this box, I use the 3/10/3 RPMs Profile (https://www.danielnewmanracing.com/downloads.php) and follow his steps to install.

## Simagic Evo Wheelbase QuickConnect
I added 3D files in order to convert the steering box from a USB plug to a Simagic QR plug with pogo pins to utilize the USB passthrough on the Evo wheelbases. You will need to print the STL and insert 2 4-pin pogo pin connects in each side. I also recommend using glue to hold them in place. Solder the other side. From left to right with the back of the wheel facing you: 

USB Data+
Empty
Empty
USB Data-
Ground
Empty
5V/VCC
Empty

I connected the wires from the steering box to JST connectors so it was easier to plug into the 3D printed "PCB" plate.

Pogo Pins: https://www.amazon.com/dp/B09NKGVSZ8