# Standard library - `embed`

(Since PR 639.)

```
module embed
  def show : appstate -> string -> string -> appViewRequest -> (data -> null) -> data*
  def hide : appstate -> string -> null
  def toggle : appstate -> string -> string -> appViewRequest -> (data -> null) -> option(data*)
  def placeholderStream : null -> data*
module end
```

This module is an extension of the general embedder that is accessible via `viewstack`. It manages embedded screens by name, and is in particular useful for dropdown menus and tabbed designs.

Embedding still works by receiving DOM data from the embedded viewstack, and including it into the main view at the right place.

## Concepts

 - instance: this is a concrete invocation of an embedded screen at a certain place
 - group: only one instance of a group can show a screen - e.g. imagine only one dropdown is shown on the page, and a previously visibly dropdown is hidden before the new one is displayed
 - request: the screen name and the screen parameters of the embedded screen
 - onclose callback: a function that is called back after a regular close of the embedded screen (using `viewstack.close`), giving the main screen the possibility to receive a return value. This function is not called back when the embedded screen is hidden or terminated.

## Functions

`let messages = show(appstate, group, instance, req, onclose)`: This function
 - hides any other embedded screen for the given `group` (see `hide` below)
 - creates a new viewstack and loads the screen identified by `req`
 - assigns the screen the `instance` identifier
 - arranges that `onclose` is called back like `onclose(retval)` when the screen is closed with return value `retval`
 - arranges that the stream `messages` receives any DOM coming from the screen

`hide(appstate, group)`: This function hides any embedded screen for the given `group`. This means that the associated viewstack is terminated. There is no return value from the screen, and `onclose` functions are not called.

`let messages = toggle(appstate, group, instance, req, onclose)`: This function shows or hides depending on the circumstances:
 - If there is no visible screen for `group` it creates a new one like `show`
 - If there is a visisble screen for `group` but for a different instance than `instance`, it hides the other screen, and create a new one like `show`
 - If there is a visible screen for `group` and the same `instance`, the existing screen is hidden.

**How to create a request**: Remember there are two ways:
 - static: e.g. request a screen `S` with parameters `p1` and `p2` via the expression `appView S(p1,p2)`
 - dynamic: e.g. request a screen given by the string `name` with parameters `p1` and `p2` via the expression `viewstack.dynamicAppView(name, [p1,p2])`

## Example: Dropdown menus

Step 1: Create the embedded screen rendering the menu

In this example, the screen is assumed to have the name `menu`, here with one string parameter `p`. The screen just produces the DOM for the menu, e.g. a vertical stack of buttons. We also arrange that a button click calls `viewstack.close(r)` with a return value `r` (usually the name of the button, plus any data from `p` that needs to be passed throught, like record IDs etc.).

Note that the menu will be wrapped into a new viewstack. If you push and pop, this only affects this new viewstack but not the main screen (i.e. you cannot directly navigate the main screen from the menu screen). It is also not possible to reset or refresh the main screen from the menu screen. In order to do these actions, you need to pass back a value that identifies the action via `viewstack.close`, and catch and process this with an `onclose` handler. You can, however, save data to the db.

The builder screen looks like:
```
+--------------+             +---------------------------+
| In params:   |------------>| Screen:                   |               +----------------------------+
| p : string   |             |   BUTTON                  |---(ontap)---->| Action:                    |
+--------------+             |   BUTTON                  |               | viewstack.close(           |
                             |   BUTTON                  |               |   {which:"Button1", id:p}) |
                             +---------------------------+               +----------------------------+

```

Step 2: Show the menu in the main screen

First, you need to create a function node that will receive the DOM messages. The output type of the node is "card". One the left side, declare a live cell:
```
live cell msgToEmbed : data
```

The expression of the function is something like
```
if (msgToEmbed.cellvalue === null)
  placeholder
else
  msgToEmbed.cellvalue
```
Here, `placeholder` is an input parameter of type "card" that is displayed while the menu is hidden. This could be e.g. a DOM group without children.

Second, the output of this function node is connected to a card with a container. That way, the received DOM material is injected into the main screen. Put the card at the place where the menu shall open.

For an overlay menu use these CSS values:
 - parent of the container: "position: relative"
 - container: "position: absolute". Use the "top" and "left" properties to shift the menu.
 - container: "zIndex: 1" (or higher, if needed)

The builder screen then looks like:
```
      +------------------------------+
      | in: placeholder:card         |          +------------------------+
      |                     out:card |--------->| container              |
      | function tile                |          +------------------------|
      +------------------------------+

```

Third, you need a custom action to invoke the menu (here as toggle menu). Declare on the left side:
```
import viewstack
import stream
import co
import embed

var cell effStream = embed.placeholderStream()
live cell msgToEmbed = co.consumeWithActions(effStream)

var cell closeValue = null
```
The expression of the action looks like:
```
let req = appView menu(p);
let onclose(value) = do {
  closeValue = value;
  ... // any other stuff to be done when the value comes back
};
switch (embed.toggle(appstate, group, instance, req, onclose)) {
  case null:
    effStream = embed.placeholderStream()
  case some(domStream):
    effStream = domStream
}
```
The question is what to do in `onclose`. The builder currently does not allow it to have a second output parameter of type "event" that we could directly invoke here, so we have to work around. For example, you can create a "set-value" action as tile 9, and then invoke it with `viewstack.invoke(actions_9[0], null)`.

In order to get the `closeValue` just create another function tile, and
 - declare the cell on the left side: `var cell closeValue : data`
 - access the cell on the right side: `closeValue`

Builder:
```
     +-------------------+       +-------------------+             
     | button       ontap|------>| action calling    |
     +-------------------+       | embed.toggle      |
                                 +-------------------+

     +--------------------+      +-------------------+
     | function returning |      | tile 9: set-value |
     | closeValue.        |----->| value             |
     +--------------------+      +-------------------+
```