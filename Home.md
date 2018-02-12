# Getting Started
 
You need is a feature layer in your portal (Online or Enterprise) with at least one point layer in it. This is the layer  on which the QuickCapture app will store your data.
It is strongly recommended (but not mandatory) you create a hosted feature layer so you can have more flexibility configuring symbology.
For your layer/view to be listed in the QuickCapture gallery after you login, you **must tag it with QuickCapture**

Make sure you have a thumbnail configured for the feature service

The app will automatically configure itself  based on the feature service or view:
* If there is more than one layer, a layer group separate will appear on the data capture page
* Buttons are created for each feature template in the layer.
* If templates are grouped as types, then a group separator is automatically added for each feature type with more than one feature template.
* Styling for buttons comes from the symbol associated with the feature template. You may use standard symbols or upload custom images
* Button coloring is controlled by the colors for the symbol (e.g fill color, outline etc).

# Configuration parameters

Optional configuration parameters are specified as comma separated **name=value** following a pair of slashes (**//**).

e.g. 
```
// option1="green", option2=true, "option3=123
```

## Project configuration properties

Project configuration properties are specified in the feature service's (or view's) **Credits (Attribution)** property on the item information page.

* Color values are specified as a color name or rgb value enclused in double quotes (")

### Available properties -

* columns=*&lt;numberOfColumns&gt;*

## Template configuration properties

Template configuration properties are specified in the the template's **description** property

### Available properties -

* color="*&lt;color&gt;*"
* outlineColor="*&lt;color&gt;*"
* outlineWidth=&ltwidthInPoints&gt;
* textColor="*&lt;color&gt;*"
