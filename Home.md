# Developers notes

**NOTE**: JSON and MQTT API under development and will change!

Control object (JSON)

```
{
  id: string (used as MQTT topic root name)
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
/<id>/name          -> "Light control"
/<id>/icon/name     -> "md-bulb"   
/<id>/icon/href     -> "http://myserver.org/bulb.svg"
/<id>/icon/color    -> "#CECECE"
/<id>/type          -> "switch"
/<id>/room          -> "Living Room"
/<id>/category      -> "Lighting"
/<id>/is_favorite   -> true
/<id>/is_visible    -> true
/<id>/is_protected  -> false
/<id>/priority      -> 1
/<id>/state/value   -> "on"
/<id>/state/format  -> "%s"
/<id>/state/color   -> "#FFFFFF"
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

