Welcome to the svyKeyListener wiki!

# Introduction
svyKeyListener is a simple service to send key strokes from the browser to a callback method executing on the server
This allows a developer to handle keystroke events inside the servoy environment.

Table of contents
* [svyKeyListener API](#svykeylistener-api)

# svyKeyListener API

| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| [addKeyListener](#addkeylistener) | callbackKey:string,callback:Function | | Registers the listener on the components which have the "keylistener" attribute with the given callbackKey value, to call the given callback |

## addkeylistener

Registers the listener on the components which have the "keylistener" attribute with the given callbackKey value, to call the given callback.
**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| RuntimeComponent| element | The element to listen to. | Required|
| Function| callback| The function will be called and passed [string value, JSEvent event, number keyCode, boolean altKey, boolean ctrlKey, boolean shiftKey, boolean capsLock] | Required|

**Returns** void

### example

`function onKey(value, event, keyCode, altKey, ctrlKey, shiftKey, capsLock){...}`