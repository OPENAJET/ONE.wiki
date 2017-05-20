# Model ONE-M!
![](http://openajet.com/wp-content/uploads/2017/05/1e4663_5ba3507528214570849936c8b4c1c469-mv2.png)
![](http://openajet.com/wp-content/uploads/2017/05/IMG_1457-e1495295386362.jpg)  ![](http://openajet.com/wp-content/uploads/2017/05/IMG_1458-e1495295338374.jpg)

## Technical Details:
 * Buildsurface X in mm: 240
 * Buildsurface Y in mm: 135
 * Buildsurface Z in mm: 150-200
 * Z Resolution in micron: up to 0,5 micron (calculated)
 * XY Resolution in micron: 125 micron
 * Estimated costs: Depending on projector used 300-450$
 * Firmware: nanoDLP instead of AJET firmware

## Partlist:
[PARTLIST](https://github.com/OPENAJET/ONE/blob/master/one-m/buildingguide/partslist.md)


## 1. Select the correct projector:
Depending on budget and desired print quality, in principle any projector resolution can be used.
The later XY resolution of the printer is determined by the resolution of the projector and the buildsurface.
In our tutorial we will use a 1920x1080 px projector. If you use another projector, you can use our tools to calculate the XY resolution (https://www.openajet.com/tools).
#### Properties, which the projector must fulfill according to our experience!
* Most of you know it, but again to the information it MUST be a DLP Projector!
* At least 2500 ANSI-Lumen
* There must be sufficient UV light. (Please do not use any projector which produces too little UV light or has a strong UV/IR filter.)
* The projector must have mounting threads on the underside.
* Easy to reach color wheel.
* Optimal but not mandatory is a serial interface.
* Suitable for ceiling mounting.
* Manual keystone function. (No automatic keystone!)
* If you want to use an LED or even LASER projector, check in any case whether and how much lightoutput you get in the 400nm range.
## 2. The Vat:
Here is probably the biggest advantage of the AJET. As a tank almost every plastic container can be used, which corresponds to the size of the desired buildvolume.Due to the top-down concept there are no special coatings needed.
(Keep in mind, that you will need to fill this tank later with resin and support liquid)

### Details for the tank of the AJET ONE-M
* Length: from 260mm to 300mm
* Width: from 155mm to 200mm
* Height: from 170mm to 250mm
* We recommend a container with a cover, since a different container and construction platform can be used later for each color and resin.

## 3. The Electronics
The following parts are required.

* Raspberry pi 2 or higher
* Arduino Uno
* 2004 LCD with i2c or Serial backpack
* One Sparkfun Big Easy driver
* 12V 5A Power Supply
* Step Down Driver 
* Nema 17 1.8° with 1:27 Gear
* 9G Micro Servo
* 2 Endstopps
* Projector
* IR Sender if projector dont have a serial interface
* Some breadboards (to solder)
* 4 Pushbuttons
* If you like to build our securyty and comfort board you will need a second arduino a ir-led and a light sensor.

In the part list you will find the exact descriptions later.
## 4. BULDING THE FRAME
### Bill of materials:
* 4X 1000mm 20x20 V-Slot Beams
* 8X 500mm 20x20 V-Slot Beams
* 12x 300mm 20x20 V-Slot Beams
* 8x Edge cubes (3 side connector)
* 20x 90° Corner Brackets (20x20 V-Slot compatible)






This Tutorial is under construction! Stay tuned for more updates.Since English is not my native language, I am grateful for any corrections! Please post a correction in the forum. I try to finish the tutorials as soon as possible, but this may take a few days.




