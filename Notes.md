
FEATURES

- could add https://developers.homebridge.io/HAP-NodeJS/classes/Service.html#AccessoryRuntimeInformation for uptime of device -> FEATURE
- adapt more of example plugin for basic top level config files, ES2022 -> FEATURE
- data report process -> seperate issue, and wiki page -> started


Notes 

- ecowitt protocol definitions in JS - https://github.com/bmdevx/ecowitt-gateway/blob/main/src/Structs.js
- Ecowitt protocol notes - https://www.wxforum.net/index.php?topic=42588.msg434643#msg434643
- Sensor Notes - https://www.wxforum.net/index.php?topic=40730.msg471288#msg471288

Sensor Hierarchy 


Rainer Lang

the complete sensor hierarchy (for being registered in parallel to the same console) is: (right trumps left)
outdoor T/H: WH65/WS69 --> WS80 --> WS90 --> WH32
wind: WH65/WS69 --> WS68 --> WS80 --> WS90
rain: WH65/WS69 --> WH40 --> WS90 (where with the latter, with latest console firmware, a traditional rain gauge (WH65/WS69 or WH40) can be synoptically registered and displayed with the WS90 piezo rain)

