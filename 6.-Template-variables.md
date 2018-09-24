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
