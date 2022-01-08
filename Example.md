## Small example how to configure and use the App to send and respond to MQTT topics.

The following simple structure is deployed to the App:
* 4 rooms: living room, kitchen, bedroom and bathroom
* 4 categories: heating, audio, sensors and lighting
* 4 controls per room: music, thermostat, room temperature and a light switch

### Connect to MQTT broker

To be able to send and receive messages through the MQTT broker, you need to register first. The App prototype does not contain a configuration window yet, so please update the MQTT settings in the file [app.module.ts](https://github.com/nufke/ionic-loxberry-mqtt/blob/main/src/app/app.module.ts):
* ip: MQTT broker IP address
* username: MQTT broker username
* password: MQTT broker password
* port: WebSocket port of MQTT broker (often 9001)
* path: path to MQTT broker (often empty, then enter '')

### Loading default structure

For this, we create a JSON object with the following content:

```json
{
    "controls": [
        {
            "topic": "control/1",
            "name": "Lamp couch",
            "icon": {
                "name": "bulb-outline"
            },
            "type": "switch",
            "room": "Living Room",
            "category": "Lighting",
            "is_favorite": true,
            "order": 1,
            "state": {
                "value": 0,
                "format": "%s"
            }
        },
        {
            "topic": "control/2",
            "name": "Lamp dining table",
            "icon": {
                "name": "bulb-outline"
            },
            "type": "switch",
            "room": "Kitchen",
            "category": "Lighting",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 0,
                "format": "%s"
            }
        },
        {
            "topic": "control/3",
            "name": "Lamp mirror",
            "icon": {
                "name": "bulb-outline"
            },
            "type": "switch",
            "room": "Bathroom",
            "category": "Lighting",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 0,
                "format": "%s"
            }
        },
        {
            "topic": "control/4",
            "name": "Bed lamp left",
            "icon": {
                "name": "bulb-outline"
            },
            "type": "switch",
            "room": "Bedroom",
            "category": "Lighting",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 0,
                "format": "%s"
            }
        },
        {
            "topic": "control/5",
            "name": "Temperature",
            "icon": {
                "name": "thermometer-outline"
            },
            "type": "text",
            "room": "Living Room",
            "category": "Sensors",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 22.2,
                "format": "%s °C"
            }
        },
        {
            "topic": "control/6",
            "name": "Temperature",
            "icon": {
                "name": "thermometer-outline"
            },
            "type": "text",
            "room": "Kitchen",
            "category": "Sensors",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 22.3,
                "format": "%s °C"
            }
        },
        {
            "topic": "control/7",
            "name": "Temperature",
            "icon": {
                "name": "thermometer-outline"
            },
            "type": "text",
            "room": "Bathroom",
            "category": "Sensors",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 22.1,
                "format": "%s °C"
            }
        },
        {
            "topic": "control/8",
            "name": "Temperature",
            "icon": {
                "name": "thermometer-outline"
            },
            "type": "text",
            "room": "Bedroom",
            "category": "Sensors",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 21.8,
                "format": "%s °C"
            }
        },
        {
            "topic": "control/9",
            "name": "Thermostat",
            "icon": {
                "name": "knob-solid"
            },
            "type": "plusminus",
            "room": "Living Room",
            "category": "Heating",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": "Automatic",
                "format": "%s"
            }
        },
        {
            "topic": "control/10",
            "name": "Thermostat",
            "icon": {
                "name": "knob-solid"
            },
            "type": "plusminus",
            "room": "Kitchen",
            "category": "Heating",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": "Automatic",
                "format": "%s"
            }
        },
        {
            "topic": "control/11",
            "name": "Thermostat",
            "icon": {
                "name": "knob-solid"
            },
            "type": "plusminus",
            "room": "Bathroom",
            "category": "Heating",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": "Automatic",
                "format": "%s"
            }
        },
        {
            "topic": "control/12",
            "name": "Thermostat",
            "icon": {
                "name": "knob-solid"
            },
            "type": "plusminus",
            "room": "Bedroom",
            "category": "Heating",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": "Automatic",
                "format": "%s"
            }
        },
        {
            "topic": "control/13",
            "name": "Musicplayer",
            "icon": {
                "name": "music-solid"
            },
            "type": "radio",
            "room": "Living Room",
            "category": "Audio",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 0,
                "format": "%s",
                "states": [
                    "channel 1",
                    "channel 2",
                    "channel 3"
                ]
            }
        },
        {
            "topic": "control/14",
            "name": "Musicplayer",
            "icon": {
                "name": "music-solid"
            },
            "type": "radio",
            "room": "Kitchen",
            "category": "Audio",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 0,
                "format": "%s",
                "states": [
                    "channel 1",
                    "channel 2",
                    "channel 3"
                ]
            }
        },
        {
            "topic": "control/15",
            "name": "Musicplayer",
            "icon": {
                "name": "music-solid"
            },
            "type": "radio",
            "room": "Bathroom",
            "category": "Audio",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 0,
                "format": "%s",
                "states": [
                    "channel 1",
                    "channel 2",
                    "channel 3"
                ]
            }
        },
        {
            "topic": "control/16",
            "name": "Musicplayer",
            "icon": {
                "name": "music-solid"
            },
            "type": "radio",
            "room": "Bedroom",
            "category": "Audio",
            "is_favorite": false,
            "order": 1,
            "state": {
                "value": 0,
                "format": "%s",
                "states": [
                    "channel 1",
                    "channel 2",
                    "channel 3"
                ]
            }
        }
    ],
    "categories": [
        {
            "topic": "category/1",
            "name": "Lighting",
            "icon": {
                "name": "bulb-outline"
            },
            "image": "no-image.jpg",
            "order": 2
        },
        {
            "topic": "category/2",
            "name": "Sensors",
            "icon": {
                "name": "map-marker-solid"
            },
            "image": "no-image.jpg",
            "order": 1
        },
        {
            "topic": "category/3",
            "name": "Audio",
            "icon": {
                "name": "music-solid"
            },
            "image": "no-image.jpg",
            "order": 1
        },
        {
            "topic": "category/4",
            "name": "Heating",
            "icon": {
                "name": "home-heating-solid"
            },
            "image": "no-image.jpg",
            "order": 1
        }
    ],
    "rooms": [
        {
            "topic": "room/1",
            "name": "Living Room",
            "icon": {
                "name": "couch-solid"
            },
            "image": "living-room.jpg",
            "order": 1
        },
        {
            "topic": "room/2",
            "name": "Kitchen",
            "icon": {
                "name": "utensils-solid"
            },
            "image": "kitchen2.jpg",
            "order": 1
        },
        {
            "topic": "room/3",
            "name": "Bathroom",
            "icon": {
                "name": "shower-solid"
            },
            "image": "bathroom.jpg",
            "order": 1
        },
        {
            "topic": "room/4",
            "name": "Bedroom",
            "icon": {
                "name": "bed-outline"
            },
            "image": "no-image.jpg",
            "order": 1
        }
    ]
}
```
This object is sent (once) as MQTT topic `/loxberry/app/settings/set` (at the moment, this topic name is hard-coded be will be configurable in the App at a later stage.

The App will use the JSON structure to build its internal data model to visualize the rooms, categories and controls. In addition, it will register the topic names for the elements based on the [MQTT API](./MQTT-API).

To make updates to the structure, you can resend a new JSON object as MQTT message and the App will perform an **incremental** update. This means items cannot be removed, only added. To flush all elements and the internal App database, an empty message (string) should be sent to `/loxberry/app/settings/set`. 

**NOTE 1**: Make sure this message is a retained MQTT message> In this way, restarting the App will reload the initial structure.

**NOTE 2**: In this example, default state values are given (e.g. temperature), but these fields could be an empty string, which can be overridden by sending a dedicated MQTT topic, see next section. 

**NOTE 3**: The App will not interact with MQTT devices directly. The MQTT API defined for this App enables the control of the App-specific elements. To program hardware devices using this app, you need to run an MQTT-to-MQTT topic translator at a central location (e.g. Raspberry Pi).

## Sending element-specific updates via MQTT

Each individual element in a category, room or control can be changed by sending an update to the corresponing MQTT topic. More details can be found in the [MQTT API](./MQTT-API). 

For example, the temperature in the bedroom can be updated by sending the following MQTT topic:

```
loxberry/app/control/8/state/value  21.8
```

### Current limitations

At the moment the App only implements some basic functionality. The following capabilities are **NOT** implemented yet: 
* using the images
* changing the colors of icons or text
* references to custom icon (svg) files
* detailed control pages

### Screenshots

See README.md for screenshots


 