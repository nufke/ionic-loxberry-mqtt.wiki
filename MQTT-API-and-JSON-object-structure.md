**NOTE**: MQTT topic API and JSON object structure under development and will change!

## MQTT topic API

### MQTT control API

The MQTT topic API for controls is listed below. The `json` topic-level can be used to upload a complete control as JSON object. The other topic-levels can be used to change individual attributes.

```
/loxberry/app/control/<control-id>/json          -> { "name": "Light control", "room": "Living Room", ... }
/loxberry/app/control/<control-id>/name          -> "Light control"
/loxberry/app/control/<control-id>/icon/name     -> "md-bulb"   
/loxberry/app/control/<control-id>/icon/href     -> "http://myserver.org/bulb.svg"
/loxberry/app/control/<control-id>/icon/color    -> "#CECECE"
/loxberry/app/control/<control-id>/type          -> "switch"
/loxberry/app/control/<control-id>/room          -> "Living Room"
/loxberry/app/control/<control-id>/category      -> "Lighting"
/loxberry/app/control/<control-id>/is_favorite   -> true
/loxberry/app/control/<control-id>/is_visible    -> true
/loxberry/app/control/<control-id>/is_protected  -> false
/loxberry/app/control/<control-id>/order         -> 1
/loxberry/app/control/<control-id>/state/value   -> "on"
/loxberry/app/control/<control-id>/state/format  -> "%s"
/loxberry/app/control/<control-id>/state/color   -> "#FFFFFF"
/loxberry/app/control/<control-id>/state/message -> "Test 1-2-3 message"

```

### MQTT category API

```
/loxberry/app/category/<category-id>/json         -> { "name": "Lighting", ... }
/loxberry/app/category/<category-id>/name         -> "Lighting"
/loxberry/app/category/<category-id>/icon/name    -> "md-bulb"   
/loxberry/app/category/<category-id>/icon/href    -> "http://myserver.org/lighting.svg"
/loxberry/app/category/<category-id>/icon/color   -> "#CECECE"
/loxberry/app/category/<category-id>/is_visible   -> true
/loxberry/app/category/<category-id>/is_protected -> false
/loxberry/app/category/<category-id>/order        -> 1
```

### MQTT room API

```
/loxberry/app/room/<room-id>/json         -> { "name": "Living Room", ... }
/loxberry/app/room/<room-id>/name         -> "Living Room"
/loxberry/app/room/<room-id>/icon/name    -> "room"   
/loxberry/app/room/<room-id>/icon/href    -> "http://myserver.org/living_room.svg"
/loxberry/app/room/<room-id>/icon/color   -> "#CECECE"
/loxberry/app/room/<room-id>/image        -> "http://myserver.org/living_room.png"
/loxberry/app/room/<room-id>/is_visible   -> true
/loxberry/app/room/<room-id>/is_protected -> false
/loxberry/app/room/<room-id>/order        -> 1
```

## Data model 

### Control object (JSON)

This model is used within the app to manage the properties of the control elements. The elements in the data model match the topic names.  

Fields indicated with '?' are optional

```
{
  topic: string                      (INTERNAL ONLY, used to track the MQTT topic root name, e.g. /loxberry/app/control/<control-id> )
  name: string                       (GUI name)
  icon: {
          name: string               (e.g. ionicons name)
          href?: string              (URL to custom SVG icon)
          color?: string             (RGB hex notation, e.g. #FFFFFF)
        }
  type: string                       (type of control, e.g., switch, button, slider, etc. See below)
  room: string                       (GUI name for Room)
  category: string                   (GUI name for Category)
  is_favorite?: Boolean              (elevate to favorite item/card)
  is_visible?: Boolean               (make invisible)
  is_protected?: Boolean             (passwd/PIN protected control)
  order?: Number                     (defines order in list box)
  state: {
           value: string or number   (e.g. "on", "off", value)
           format: string            (message format in sprintf notation, can include pre- and post-text, such as units)
           color?: string            (Color in RGB hex notation, e.g. #FFFFFF)
           message?: string          (message displayed in GUI, composition of value and format fields)
         }
}
```

### Control type (string)

The control type is a string (enum) which defines the style of the button.

```
"link"
"push"
"radio"
"dimmer"
"slider"
"switch"
"up_down"
"text" (no button)
```

