About the QuickCapture app

This mobile app is designed to help rapid data capture. It allows you to capture the location of assets or incidents as described in a predefined list of GIS feature types. You can use this app, for example, to capture the location of assets along a road while traveling in the passenger seat. 

***

### Video resources

**Project setup workflow:**
https://www.youtube.com/watch?v=yEHrZhbzGMA


### Capturing data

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
