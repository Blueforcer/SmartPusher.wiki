This belongs to the current beta version of Smartpusher (currently v2.00)

All MQTT commands from stable also belongs to this beta!

## Create CustomPages
* navigate to [Smartpusher-IP]/edit
* Create a new file **pages.json**
add a array of pages e.g.:
```json
{  
  "screen1": [  
    { "x": 10, "y": 10, "vt": "value1" },  
    { "x": 20, "y": 30, "vt": "value2" },  
    { "x": 50, "y": 50, "vt": "value3" }  
  ],  
 "screen2": [  
    { "x": 10, "y": 10, "vt": "value1" },  
    { "x": 20, "y": 30, "vt": "value2" },  
    { "x": 50, "y": 50, "vt": "value3" }  
  ]  
}
```