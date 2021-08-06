## ━ Element Reference: **window**

## ━ createWindow
API for creating a new blank window which can be further used as a container for other elements.
### **Syntax:** 
```lua
[window : element] createWindow(x : float, y : float, width : float, height : float, title : string, [parent = nil : element], [postGUI = false : bool])
```
- ### **Parameters:**
  - **x** : Absolute x position of the window within the container.
  - **y** : Absolute y position of the window within the container.
  - **width** : Absolute width of the window.
  - **height** : Absolute height of the window.
  - **title** : Title of the window.
  - **parent** : Supported parent element to use as a container for the window. (**Optional**)
  - **postGUI** : States whether the UI will be drawn/over CEGUI. (**Optional**)
- ### **Returns:**
  - **window** : Created window element.
- ### **Example:**
```lua
local sX, sY = guiGetScreenSize()
local window_width, window_height = 600, 300
local createdWindow = beautify.window.createWindow((sX - window_width)/2, (sY - window_height)/2, window_width, window_height, "My First Window", nil, false)
beautify.generic.setUIDraggable(createdWindow, true)
beautify.generic.setUIVisible(createdWindow, true)
```
