# Developers notes

**NOTE**: JSON and MQTT API under development and will change!

Control object (JSON)

```
{
  topic: string (MQTT topic root name)
  name: string (GUI name)
  icon: {
          name: string (ionicons name)
          href: string (URL to custom SVG icon)
          color: string (RGB hex notation, e.g. #FFFFFF)
        }
  type: string (enum)
  room: string (GUI name)
  category: string (GUI name)
  is_favorite: Boolean (elevate to favorite item/card)
  is_visible: Boolean (make invisible)
  is_protected: Boolean (passwd protected control)
  priority: Number (defines order in list box)
  state: {
           value: string or number (e.g. "on", "off", value)
           format: string (sprintf format, also to include pre- and post-text, such as units)
           color: string (RGB hex notation, e.g. #FFFFFF)
         }
}
```

MQTT equivalent (example)

```
/loxberry/miniserver1/living_room/light_control/name          -> "Light control"
/loxberry/miniserver1/living_room/light_control/icon/name     -> "md-bulb"   
/loxberry/miniserver1/living_room/light_control/icon/href     -> "http://myserver.org/bulb.svg"
/loxberry/miniserver1/living_room/light_control/icon/color    -> "#CECECE"
/loxberry/miniserver1/living_room/light_control/type          -> "switch"
/loxberry/miniserver1/living_room/light_control/room          -> "Living Room"
/loxberry/miniserver1/living_room/light_control/category      -> "Lighting"
/loxberry/miniserver1/living_room/light_control/is_favorite   -> true
/loxberry/miniserver1/living_room/light_control/is_visible    -> true
/loxberry/miniserver1/living_room/light_control/is_protected  -> false
/loxberry/miniserver1/living_room/light_control/priority      -> 1
/loxberry/miniserver1/living_room/light_control/state/value   -> "on"
/loxberry/miniserver1/living_room/light_control/state/format  -> "%s"
/loxberry/miniserver1/living_room/light_control/state/color   -> "#FFFFFF"
```

Control type, defines style of the button, if any (as string)
```
"link"
"push"
"radio"
"slider"
"switch"
"up_down"
"text" (no button)
```

