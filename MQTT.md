## Receive Buttonstates
SmartPusher publish the button states via MQTT to following topics:
* [prefix]/button[x]/click
* [prefix]/button[x]/double_click
* [prefix]/button[x]/long_click
* [prefix]/button[x]/push

while [prefix] is "SmartPusher" by default and [x] represents the number of the pressed button (1-8)


## Control LEDs
If you set the LED Mode to extern youre able to control the LED state of each button by yourself.
* [prefix]/button[x]/state
as payload send a number from 0 to 2
* 0 = Off
* 1 = On
* 2 = Breathe