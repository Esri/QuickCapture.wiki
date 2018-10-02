The appearance and behavior of QuickCapture buttons are determined by the configuration of a service's one or more feature templates. You can either create new feature templates (with defined symbology and default attributes) or modify existing. In order to create or modify a feature template you should use the Map Viewer application: ([About feature templates and how to update them](https://doc.arcgis.com/en/arcgis-online/manage-data/manage-feature-templates.htm)). 

For more advanced configuration it is also possible to utilize specific QuickCapture parameters and variables. These can be used to control things like button grouping, mutual exclusivity and positional/senor values coming from the device.

## Button Styling
Button colors and shape are inherited from the symbology defined in the feature template. In order to update a templates symbology, the template can be modified using the **Map Viewer** application and saved.

When re-styling buttons you need to be aware of the following:
* Styling for buttons comes from the [symbol](https://developers.arcgis.com/web-map-specification/objects/symbol/) associated with the feature template. You may use standard symbols or upload custom images
* Button coloring is controlled by the colors for the [symbol](https://developers.arcgis.com/web-map-specification/objects/symbol/) (e.g fill color, outline etc).
* There are two buttons styles -
    * **Text only** - This style is used when a simple marker([esriSMS](https://developers.arcgis.com/web-map-specification/objects/esriSMS_symbol/)) is selected as the symbol *type*. ![image](https://user-images.githubusercontent.com/24929507/38716956-0d1649ac-3f27-11e8-92d8-7d4db0b3fe67.png)
        * The fill color, outline width and outline color are used to style the button.
        * The button's shape is based on the simple symbol's *style* (Point layers only)
            * Circle (**esriSMSCircle**) - Rounded sided buttons <img src="https://user-images.githubusercontent.com/24929507/38716857-5465c572-3f26-11e8-988a-1ebd69449c33.png" height="50px" />
            * Square (**esriSMSSquare**) - Square cornered buttons <img src="https://user-images.githubusercontent.com/24929507/38716879-7832a7e0-3f26-11e8-8068-8e83e44b4555.png" 
height="50px" />
            * Any other - Slightly rounded corners <img src="https://user-images.githubusercontent.com/24929507/38786119-40415684-4169-11e8-938d-dadc4cf6bc33.png" height="50px" />
    * **Image and text** - This style is used if a picture marker ([esriPMS](https://developers.arcgis.com/web-map-specification/objects/esriPMS_symbol/)) is used for the symbol *type* (Point layers only). Picture markers symbols do not have have fill or outline properties. To colourize the button background or outline, use the button configuration properties listed below. 

<img src="https://user-images.githubusercontent.com/24929507/38717181-8623819c-3f28-11e8-9f14-fae6efc7f772.png" height="80px" />



***
