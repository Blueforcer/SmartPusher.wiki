SmartPusher publish the button states via MQTT to following topics:
* [prefix]/button[x]/click
* [prefix]/button[x]/double_click
* [prefix]/button[x]/long_click
* [prefix]/button[x]/push

while [prefix] is SmartPusher by default and [x] represents the number of the pressed button (1-8)