**NOTE**: JSON data model under development and will change!

# JSON data model for controls 

This model is used within the app to manage the properties of the control elements. The elements in the data model match the MQTT topic names.  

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

## Control type (string)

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

# JSON data model for categories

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

# JSON data model for rooms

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
