# Standard library - `editorTypes`

Since PR 1020.

```
module editorTypes

// binding directions
case input
case output
type direction = input | output

def revDirection : direction -> direction

// visual (editor) types
case vty_bool
case vty_card
case vty_color
case vty_data
case vty_date
case vty_email
case vty_event
case vty_icon
case vty_image
case vty_list(data)      // recursion would be helpful here
case vty_location
case vty_number
case vty_object
case vty_ref
case vty_string
case vty_token
case vty_url
type visualType =
    vty_bool | vty_card | vty_color | vty_data | vty_date | vty_email
  | vty_event | vty_icon | vty_image | vty_list | vty_location | vty_number
  | vty_object | vty_ref | vty_string | vty_token | vty_url

def isEvent : visualType -> bool
def isList : visualType -> bool
def exportVisualType : visualType -> data
def importVisualType : data -> result(string, visualType)

module end
```