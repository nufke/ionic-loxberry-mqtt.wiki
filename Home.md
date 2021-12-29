# Developers notes

**NOTE**: JSON and MQTT API under development and will change!

Control object (JSON). Fields indicated with '?' are optional

```
{
  topic: string (INTERNAL ONLY, used to track the MQTT topic root name, e.g. /loxberry/app/control/<control-id> )
  name: string (GUI name)
  icon: {
          name: string (ionicons name)
          href?: string (URL to custom SVG icon)
          color?: string (RGB hex notation, e.g. #FFFFFF)
        }
  type: string (type of control, e.g., switch, button, slider, etc. See below)
  room: string (GUI name for Room)
  category: string (GUI name for Category)
  is_favorite?: Boolean (elevate to favorite item/card)
  is_visible?: Boolean (make invisible)
  is_protected?: Boolean (passwd protected control)
  order?: Number (defines order in list box)
  state: {
           value: string or number (e.g. "on", "off", value)
           format: string (sprintf format, also to include pre- and post-text, such as units)
           color?: string (RGB hex notation, e.g. #FFFFFF)
           message?: string (message displayed, composition of value and format)
         }
}
```

Control type, defines style of the button, if any (as string)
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

MQTT equivalent for controls is listed below. The `json` topic-level can be used specify the complete JSON object. The other topic-levels can be used to change individual attributes. Note that the 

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
/loxberry/app/control/<control-id>/priority      -> 1
/loxberry/app/control/<control-id>/state/value   -> "on"
/loxberry/app/control/<control-id>/state/format  -> "%s"
/loxberry/app/control/<control-id>/state/color   -> "#FFFFFF"
/loxberry/app/control/<control-id>/state/message -> "Test 1-2-3 message"

```
