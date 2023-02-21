This belongs to the current beta version of Smartpusher (currently v2.00)

All MQTT commands from stable also belongs to this beta!

## Create CustomPages
* navigate to [Smartpusher-IP]/edit
* Create a new file **pages.json**
add a array of pages e.g.:
```json
{  
  "screen1": [  
    { "x": 10, "y": 10, "s":16, "header": "TestValue 1" },  
    { "x": 10, "y": 30, "s":16, "value": "500" }
  ],  
 "screen2": [  
    { "x": 10, "y": 10, "s":16, "header": "TestValue 2" },  
    { "x": 10, "y": 30, "s":16, "value": "600" }
  ]  
}
```