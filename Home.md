# Getting Started
 
Start with a feature layer in your portal (Online or Enterprise) with at least one point layer in it. This is the layer  on which the QuickCapture app will store your data.

It is strongly recommended (but not mandatory) you create a hosted feature layer so you can have more flexibility configuring symbology.  Configure editing templates in your feature layer. Each feature template will be shown in QuickCapture honoring its symbology.

For your layer/view to be listed in the QuickCapture gallery after you login, you **must tag it with ```QuickCapture```**

Tip: Make sure you have a thumbnail configured for the feature service to make it look nicely in the gallery.

The app will automatically configure itself  based on the feature service or view:
* If there is more than one layer, a layer group separate will appear on the data capture page
* Buttons are created for each feature template in the layer and they will be shown in the same order in which templates where organized.
* If templates are grouped as types, then a group separator is automatically added for each feature type with more than one feature template.
* Styling for buttons comes from the symbol associated with the feature template. You may use standard symbols or upload custom images
* Button coloring is controlled by the colors for the symbol (e.g fill color, outline etc).

![](https://esri.box.com/shared/static/r2rqvb77hpgg74x2bchf91f3s6z2p13d.png)


# Configuration parameters

Optional configuration parameters are specified as comma separated **name=value** following a pair of slashes (**//**).

e.g. 
```
// option1="green", option2=true, option3=123
```

## Project configuration properties

Project configuration properties are specified in the feature service's (or view's) **Credits (Attribution)** property on the item information page.

* Color values are specified as a color name or #RRGGBB value enclosed in double quotes (")

### Available properties -

* columns=*&lt;numberOfColumns&gt;*
* columnSpacing=*&lt;numberOfLogicalPixels&gt;*
* rowSpacing=*&lt;numberOfLogicalPixels&gt;*
* backgroundColor="*&lt;color&gt;*"

## Button configuration properties

Button configuration properties are specified in each corresponding template's **description** property. Specified properties will override default values derived from the corresponding template symbol. 

### Available properties -

* color="*&lt;color&gt;*"
* outlineColor="*&lt;color&gt;*"
* outlineWidth=&lt;widthInPoints&gt;
* textColor="*&lt;color&gt;*"

# Template variables

The following values can be specified in a template as placeholders which are substituted with actual respective values when a feature is created.

### Special template values for numeric attribute fields

* -99990010   - latitude
* -99990020   - longitude
* -99990030   - altitude
* -99990040   - horizontalAccuracy
* -99990050   - verticalAccuracy
* -99990060   - speed - M/S
* -99990061   - speed - KPH
* -99990062   - speed - MPH
* -99990063   - speed - KTS
* -99990070   - verticalSpeed - M/S
* -99990071   - verticalSpeed - KPH
* -99990072   - verticalSpeed - MPH
* -99990073   - verticalSpeed - KTS
* -99990080   - direction
* -99990090   - magneticVariation

### Special template values for string attribute fields

* ${username} - Currently signed in username

