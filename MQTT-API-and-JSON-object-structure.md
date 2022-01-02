**NOTE**: MQTT topic API and JSON object structure under development and will change!

## MQTT topic API

### MQTT control API

The MQTT topic API for controls is listed below. Note that the topic string does not include the app-specific topic `loxberry/app`

```
/loxberry/app/control/<control-id>/topic         -> "control/1"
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
/loxberry/app/category/<category-id>/topic        -> "category/1"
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
/loxberry/app/room/<room-id>/topic        -> "room/1"
/loxberry/app/room/<room-id>/name         -> "Living Room"
/loxberry/app/room/<room-id>/icon/name    -> "room"   
/loxberry/app/room/<room-id>/icon/href    -> "http://myserver.org/living_room.svg"
/loxberry/app/room/<room-id>/icon/color   -> "#CECECE"
/loxberry/app/room/<room-id>/image        -> "http://myserver.org/living_room.png"
/loxberry/app/room/<room-id>/is_visible   -> true
/loxberry/app/room/<room-id>/is_protected -> false
/loxberry/app/room/<room-id>/order        -> 1
```

### MQTT settings API

The MQTT settings API is introduced to manage general app settings. It also supports an upload of a single JSON object containing all controls/categories/rooms.

```
/loxberry/app/settings/json     -> { "controls": [ ... ],  "categories": [ ... ], "rooms": [ ... ] }  
```

## Data model 

### Control object (JSON)

This model is used within the app to manage the properties of the control elements. The elements in the data model match the topic names.  

Fields indicated with '?' are optional

```
{
  topic: string                      (used to track the MQTT topic name, e.g. /control/<control-id> )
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

### Category object (JSON)

```
{
  topic: string                      (used to track the MQTT topic name, e.g. /category/<category-id> )
  name: string                       (GUI name)
  icon: {
          name: string               (e.g. ionicons name)
          href?: string              (URL to custom SVG icon)
          color?: string             (RGB hex notation, e.g. #FFFFFF)
        }
  is_visible?: Boolean               (make invisible)
  is_protected?: Boolean             (passwd/PIN protected control)
  order?: Number                     (defines order in list box)
}
```

### Room object (JSON)

```
{
  topic: string                      (used to track the MQTT topic name, e.g. /room/<room-id> )
  name: string                       (GUI name)
  icon: {
          name: string               (e.g. ionicons name)
          href?: string              (URL to custom SVG icon)
          color?: string             (RGB hex notation, e.g. #FFFFFF)
        }
  is_visible?: Boolean               (make invisible)
  is_protected?: Boolean             (passwd/PIN protected control)
  order?: Number                     (defines order in list box)
}
```
