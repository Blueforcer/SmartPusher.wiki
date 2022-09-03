You can render your own image on the SmartPusher OLED

create a 128x64 image in your favorite photo editor like Photoshop, GIMP, Paint etc.
and save it as a .png file. e.g. test.png

Download the [png2bin converter](https://github.com/Blueforcer/SmartPusher/raw/main/png2bin.zip) and copy your png file to the same directory.
open a terminal and use it like  
`png2bin [source-PNG] [destination-bin]`  
e.g.  
`png2bin test.png test.bin`  
  
open a webbrowser  and navigate to **[SmartPusher-IP]/files**   
Then upload your **.bin** file to the SmartPusher flash memory

Without a reboot you can show the image by publish to the [image topic](https://github.com/Blueforcer/SmartPusher/wiki/MQTT#send-image)  
`[prefix]/image`  
Payload
name of the bin file (e.g. test.bin)


You will find some community images as ready2use bin files at the [official discord server](https://discord.gg/AbGVY4cG9e).
