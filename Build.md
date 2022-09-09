This Tutorial uses the [original PCB from Blueforcer](https://blueforcer.de/produkt/smartpusher-set/).

if you want to build it your own way you can use the [schematic](https://github.com/Blueforcer/SmartPusher/files/9505740/SmartPusher_schematic.pdf).

[Download and print](https://www.printables.com/model/258040-smartpusher) the case in your favorite color.

**The smartpusher PCB only operate with 5V USB. Even if it is a USB-C socket, it is still a 5V USB 2 connection without protection mechanisms!**


### Required parts next to the SmartPusher PCB:  
(Since the links are always change, please search for this items. You can also get them on Amazon, Ebay etc)  
**Buttons:**  
[8x 16mm metalbuttons (3-6V, Momentary-self-reset)](https://de.aliexpress.com/item/32956631402.html)  
**OLED:**  
[ 4-pin; I²C; 128*64; 0,96"; single-color ](https://de.aliexpress.com/item/32643950109.html)    
**Case:**   
2 pieces of M3x4 for the OLED clamp (see below)  
4 pieces of M3x10 for the Case
  
  
### Cable-lengths  
**(Button 1 is next to the OLED)**  
* OLED      -   8cm
* Button 1  -   11cm
* Button 2  -   13cm
* Button 3  -   15cm
* Button 4  -   17cm
* Button 5  -   19cm
* Button 6  -   21cm
* Button 7  -   23cm
* Button 8  -   25cm

### Pin assignments:

**OLED**:  

|OLED|COLOR|PCB|
|---|---|---|
|SCL|black|SCL|
|SDA|red|SDA|
|VCC|white|VCC|
|GND|yellow|GND|
 
**BUTTONS**:  

|BUTTON|COLOR|PCB|
|---|---|---|
|COM|yellow|B|
|NO|white|B|
|V+|red|L+|
|GND|black|L-|
 

### Install pushbuttons

Insert the last (8) button and tighten the locknut by hand.
Then you insert the next button, from here you have to put on the locknut and turn the button instead of the nut, otherwise there is not enough space for finger and locknut. Continue in this way with all further buttons.

![1](https://user-images.githubusercontent.com/31169771/188870416-129c3351-3632-4db3-ad17-b95386753d85.jpeg)
  
After that you can install the display (Solder the cables fist to the display). Use the clamp to screw the display into the housing with 2x M3x4, You can also use hotglue if you do not have suitable screws. Depending on the display manufacturer, this process requires a little dexterity to align the display straight. We made it universal with the clamp because every manufacturer has a differnt size, so you can use all OLED screens.
  
****(Sectional view)****
![image](https://user-images.githubusercontent.com/31169771/188869884-f417b532-7231-4ad5-99ef-448798200487.png)


  

The cables can now be connected to the PCB and inserted into the housing.
Now solder the cables to the corresponding buttons one after the other. **Please check the pin assignment of your buttons carefully!** Not all buttons are the same! If you are not sure, test Smartpusher with one button first.
![WhatsApp Image 2022-09-06 at 14 52 08](https://user-images.githubusercontent.com/31169771/188871923-820d9217-053e-4db6-b22e-2a215b1f0b2d.jpeg)

![2](https://user-images.githubusercontent.com/31169771/188871547-9fa611dd-75bc-45df-a274-7a5568b48b7a.jpeg)


If everthing is connected, screw the back part to the housing  
  
**Congratulations, your smartpusher is ready!**



