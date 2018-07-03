# About the QuickCapture app

This mobile app is designed to help rapid data capture. It allows you to capture the location of assets or incidents as described in a predefined list of GIS feature types. You can use this app, for example, to capture the location of assets along a road while traveling in the passenger seat. 

***
# Getting Started

**Box link**: https://esri.app.box.com/file/279080912225

## Video Resources

**Project setup workflow:**
https://www.youtube.com/watch?v=yEHrZhbzGMA

## Downloading and accessing the app

* App is available on iOS via TestFlight. Also available for testing on Android, Mac and Windows devices. Email QuickCapture@esri.com to be granted access to the app
* The mobile app requires you to login. You can use the settings wheel button in the top-right corner of the OAuth dialog to define a connection to ArcGIS Enterprise. By default, the login dialog is hooked to Online
* After you login, the project gallery will display feature layers tagged as ```QuickCapture``` that have been shared with your account.
* It is assumed the logged-in user has read-write privileges on those feature layers

## Capturing data

* Tap on a button to add a point with the feature template associated with your button
* New points are kept locally in the device.  The number of points captured is represented in the top-right corner.
* Tap on the upload button (top-right corner) to upload to your service (only available if connected) 

![](https://github.com/ArcGIS/QuickCapture/blob/master/Pages/images/upload-data.png)

* Tap and hold over the coordinates at the bottom to open a small map centered at your location (works only while online)
* The Delete Last Point... deletes the last point captured
* The mobile app beeps when you add or delete a point

## Configuring your feature service

The QuickCapture app makes use of the information contained within a feature service's editing templates (i.e. _feature templates_), with each feature template in the service being shown in QuickCapture as a new button. Template style and attribute properties determine how the button displays and behaves. For more information on feature templates see: ([About feature templates and how to update them](https://doc.arcgis.com/en/arcgis-online/manage-data/manage-feature-templates.htm)). 

Start with a feature layer in your portal (Online or Enterprise) with at least one point, polyline or polygon layer in it. This is the layer on which the QuickCapture app will store your data. Multiple layers are also supported, they may be of the same or different geometry types.

It is strongly recommended (but not mandatory) you create a hosted feature layer view so you can have more flexibility in configuring symbology. When creating a view, ensure that you enable editing in the item settings.  

For your layer/view to be listed in the QuickCapture gallery after you login, you **must tag it with ```QuickCapture.```** To do this you need to navigate to the AGOL/Portal layer/view item and update the tag accordingly.

![tag](https://user-images.githubusercontent.com/24929507/38716134-74655c10-3f22-11e8-9abf-6eb09251fc4a.png)

**Tip:** Make sure you have a thumbnail configured for the feature service item. This will appear in the project view of the app.

Once the service item is tagged with QuickCapture you can sign into the app and do a refresh of projects (pull/drag down in the project list). The service item should appear as a project in the table of contents:

<img src="https://user-images.githubusercontent.com/24929507/38787322-a5407270-4170-11e8-96ac-54ccf684a452.png" height="500px" />

After tapping on the project to download it to the device - the project will open up and automatically create groups and buttons based on the templates configured within the feature service or view. A button is created for each feature template in the layer and the following will occur:

1. If templates are grouped as types, then a group separator is automatically added for each feature type with more than one feature template.
2. Templates will be shown in the same order in which templates are organized in the service.
3. If there is more than one layer, a separate layer group will appear on the data capture page.

![](https://esri.box.com/shared/static/r2rqvb77hpgg74x2bchf91f3s6z2p13d.png)
_Examples of 1,2,3 in order._

Note that the default button behaviors and appearances can be customized using parameters and variables. Please see the appropriate sections below.



## Point, line and polygon behavior

Tapping on a button will result in different behavior depending on whether the source layer is a point, line or polygon. Please note the following:

* Line and polygon capture differs slightly from points, where points are captured when a respective point feature button is pressed, line and polygon capture is togged on/off.
* Points may be captured at any time, even if there is line or polygon capture in progress.
* When a line or polygon capture is in progress, the respective button flashes to indicate it is active. 
* The red circle inside a line or polygon capture button blinks each time a point is captured for the respective feature.
* Multiple line and polygons may be captured simultaneously.
* The default behavior is for line or polygon buttons within a group to operate mutually exclusively. That is when a new feature is started, the previous feature is automatically completed.
* Mutual exclusivity within a group may be turned off on a per button basis using the **exclusive** and groups can be defined using **group** property. Both properties are described in the **Configuration parameters** section below.

***

# Project Configuration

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

## Configuration parameters

Beyond basic button styling, QuickCapture also supports custom parameters that can be used to change the behavior of the app. These parameter numbers/strings can be written into the service item properties, template groups, or individual feature templates. 

**It is important to note the following:**
1. In all case configuration parameters must be entered as comma separated **name=value** pairs following a pair of slashes (**//**) 

2. Color values must be specified as a [color name](https://www.w3schools.com/colors/colors_names.asp) or [#RRGGBB](https://en.wikipedia.org/wiki/Web_colors) value enclosed in double quotes (")

e.g. 
```
// option1="green", option2=true, option3=123
```
Where you write the parameter will vary depending on the parameter in question and whether it needs to be applied to the layer/view, template group, or template. 
Please see the following sections for more information.

## Project configuration parameters (Item level)

Project configuration properties are specified in the feature service's (or view's) **Credits (Attribution)** property on the item's information page:

![credits](https://user-images.githubusercontent.com/24929507/38716041-fed11e58-3f21-11e8-8e61-02a4237ae520.png)

The following for the parameters can be written into the item:

**Project parameters:**
* columns=*&lt;numberOfColumns&gt;* (Defines the number of columns buttons are organised over - default is 2)
* columnSpacing=*&lt;numberOfLogicalPixels&gt;* (Defines the spacing between button columns in pixels)
* rowSpacing=*&lt;numberOfLogicalPixels&gt;* (Defines the spacing between button rows in pixels)
* backgroundColor="*&lt;color&gt;*" (Defines the background color for the project)
* showMap=true (Determines whether of not an overview map is displayed in the project - default is false)
* coordinateFormat="*&lt;format&gt;*" (This is for display - Default is DDM (degrees decimal minutes), other options are below)

           * DD (decimal degrees)
           * DMS (degrees minutes seconds)
           * DDM (degrees decimal minutes)
           * UTM
           * USNG
           * MGRS

<img src="https://user-images.githubusercontent.com/24929507/38905535-9986e2e0-42f4-11e8-8921-00489a321b61.png" height="200px" />

## Button configuration parameters (Template level)
Button configuration properties can be specified in each feature template's **description** property. 

![image](https://user-images.githubusercontent.com/24929507/38791967-0e01ed80-418e-11e8-99f0-433487a2b967.png)

The following properties will override the default styling defined by the actual feature template symbology and apply to point, line and polygon layer types: 

**General parameters:**
* color="*&lt;color&gt;*" (Button color)
* outlineColor="*&lt;color&gt;*" (Button outline color)
* outlineWidth=&lt;widthInPoints&gt; (Button outline thickness)
* textColor="*&lt;color&gt;*" (Button text color)

**Polyline and polygon specific parameters:**
* group="*&lt;group name&gt;*"   (Default group is determined by template type grouping. Adding a common group property to a number templates will create a new group and override the default behavior.)
* exclusive=*&lt;boolean&gt;* (Default is **true**) Exclusive=true means that you can't collect multiple templates in the same group, at the same time. 
* distance=*&lt;meters&gt;*  (Default is 0m) (The minimum movement distance in meters from the last vertex captured, before a new feature can be captured) 
* interval=*&lt;seconds&gt;*  (Default is 0s) (The minimum time interval in seconds from the last vertex, before are new feature can be captured)

**Other parameters**
* captureImage=true (Adds image capture capability to the button. Default is false)

To enable image capture you must enable attachments on the feature service and once enabled you will see a camera icon the button:
<img src="https://user-images.githubusercontent.com/24929507/38905329-5d4e659c-42f3-11e8-9e93-7fe735c18e8c.png" height="100px" />

***

## Template variables
If you want to be able to automatically populate attribute with values from the device (e.g speed or time) you can utilize variables in your templates. These special variables act as placeholders and are substituted with values captured from the device. Variables must be entered into the template value of the attribute you want to update: 

![image](https://user-images.githubusercontent.com/24929507/38786805-93897778-416d-11e8-8c4e-9444bdd61c77.png)

If the device is unable to provide a value, then the attribute will be populated with a null value when the feature is created.

**List of numeric template variables (Point features only)**
* -99990010   - latitude (Decimal degrees)
* -99990020   - longitude (Decimal degrees)
* -99990030   - altitude (Meters)
* -99990040   - horizontalAccuracy (Meters)
* -99990050   - verticalAccuracy (Meters)
* -99990060   - speed - M/S (Meters per second)
* -99990061   - speed - KPH (Kilometers per hour)
* -99990062   - speed - MPH (Miles per hour)
* -99990063   - speed - KTS (Knots)
* -99990070   - verticalSpeed - M/S
* -99990071   - verticalSpeed - KPH
* -99990072   - verticalSpeed - MPH
* -99990073   - verticalSpeed - KTS
* -99990080   - direction (Degrees)
* -99990090   - magneticVariation (Degrees)

Ensure that you use the variables above to update numeric fields.

**List of string template variables**
* ${username} - Currently signed in username
* ${tag} - Currently tag value

Ensure that you use the variables above to update text fields.

**List of date template variables**
* 7/20/1969 - Current position timestamp ([Apollo 11 Moon Landing](https://en.wikipedia.org/wiki/Moon_landing))
* 7/16/1969 - Start date & time of line/polygon capture ([Apollo 11 Launch](https://en.wikipedia.org/wiki/Apollo_11))
* 7/24/1969 - End date &time of line/polygon capture ([Apollo 11 Landing](https://en.wikipedia.org/wiki/Apollo_11))

Ensure that you use the variables above to update date fields.

*** 

# Other options
## Managing projects

* Tap on the Info button in the project gallery to upload all features at once, delete locally stored data or delete the project from device
* Pull down the list to refresh projects from the server.

## Configuring capture feedback

Clicking on the settings icon will launch the capture feedback configuration page.

<img src="https://user-images.githubusercontent.com/24929507/38905000-10500040-42f1-11e8-9c7b-a9383e852c41.png" height="80px" />

You can choose from the following options on feature collection:


**Audio**
* No sound (No sound will play)
* Beep (This will play a beep)
* Text to speech (This will read out the template label) 

**Sound**
* Vibrate (Where your device supports it)

<img src="https://user-images.githubusercontent.com/24929507/38905041-5e9f6542-42f1-11e8-9cd2-823d11521368.png" height="250px" />

# Using QuickCapture with ArcGIS Enterprise
Quick capture requires ArcGIS Enterprise 10.5 or later - earlier versions of Portal for ArcGIS or ArcGIS Server are not supported.

## How to add QuickCapture as a registered application to Portal for ArcGIS
QuickCapture does not have a pre-registered App ID in Portal for ArcGIS. Use the following steps to add QuickCapture's App ID to your own Portal. 

**A. Add and share the QuickCapture app**

1. Open the ArcGIS Portal Directory sharing application and login as a member with administrative privileges. The URL format is:

   https://webadaptorhost.domain.com/arcgis/sharing/rest

2. Navigate to the administrative user’s content

   http://webadaptorhost.domain.com/arcgis/sharing/rest/content/users/<username>

3. Under Supported Operations, choose Add Item.
4. In the Add Item form, enter:
   - Title: quickcapture
   - Type: Application
   - Type Keywords: Application
   - Tags: quickcapture

5. Click Add Item.
6. On the User Item page, under Supported Operations, click Share Item.
7.  On the Share Item page, set Share with Everyone to True.
8.  Click Share Item.

**B. Register the QuickCapture app**

1. On the User Item page, select and copy the ID value.
2. Under Related Operations, click Register App.
3.  On the Register App page, enter:
    - Item ID: This is the ID copied in Section B, step 1.
    - App Type: Select multiple from the dropdown
    - Redirect URIs: Enter ["urn:ietf:wg:oauth:2.0:oob"] - This value allows the successful authentication response to be sent to the portal URL.

4. Click Register App. The Registered App page displays the App ID.
5. On the Registered App page, copy the App ID value.

**C. Change the QuickCapture App ID**

1. Open the ArcGIS Portal Directory admin application and login as a member with administrative privileges. The URL format is:

   https://webadaptorhost.domain.com/arcgis/portaladmin

2. Navigate to Home > Security> OAuth > Change App ID.
3. On the Change App ID page, enter:
  - Current App ID: This is the App ID copied in step 5, Section B.
  - New App ID: Enter szPLpbtSx4esGX0X

4. Click Change App ID.

You will now be able to successfully use QuickCapture against your Organisational portal
