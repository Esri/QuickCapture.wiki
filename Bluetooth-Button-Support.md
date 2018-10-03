Bluetooth devices such as keyboards, submit keystroke events that can be mapped to specific QuickCapture buttons. This means, for example, you can use a keyboard key to press a QuickCapture button and capture a feature. Before configuring your project, please be aware of the current limitations.

* External Bluetootkeyboardrd/button support is not currently working on iOS
* Keycodes can only be applied to point templates (not lines or polygons).
* Flic buttons are not supported, as they require the use of their proprietary app/SDK

## Steps
The first thing you need to do is find out the numeric or hexadecimal keycode for the keyboard key or Bluetooth button that you want to link to a QuickCapture button.

- Once you have paired a Bluetooth device with your phone/tablet, you can go into QuickCapture settings and press and hold on the Settings title. 

![image](https://user-images.githubusercontent.com/24929507/46387142-af543f80-c708-11e8-99b5-b4a46e4025b6.png)

This will reveal a hidden button called: **Press to show key information**. 

- Press the button. This will start the app listening for/displaying the keycode of the keys or buttons you press. 

For example, clicking the A key of a bluetooth keyboard, should return: 
**Key Code 65 (0x41). **

- Make note of the keycodes you want to use (you can record either 65 or 0x41). You will use it to associate it with the QuickCapture button of your choice.

- You assign the keycodes to QuickCapture buttons using a QuickCapture template parameter. 

The parameter format is:  
**// key=65**

Or if using hexdecimal:   
**// key=0x41**

This parameter needs to follow a // (if there are no existing parameters) and be written into the Properties of the feature template that you want to link. 

For more information on updating templates please see the [Wiki page](https://github.com/Esri/QuickCapture/wiki/3.-Configuration-parameters).

- Add the project's feature service to a web map, then click Edit and then Manage. 
- Select the layer you want to edit and the feature templates will display.
 
![image](https://user-images.githubusercontent.com/24929507/46387399-e4ad5d00-c709-11e8-9c45-6b592b667cf2.png)

- For each feature template you want to link to configure; open the properties for the template and type the following into the Description input box (vary the key value as appropriate): 

// key=65

![image](https://user-images.githubusercontent.com/24929507/46387443-158d9200-c70a-11e8-8d6c-d4d1d8bd7c41.png)
 
- Once you have typed in all the required parameter values, save your changes and download (or re-download) the project to the QuickCapture app. You should see that there is an update available once you refresh the project list:
  
![image](https://user-images.githubusercontent.com/24929507/46387484-3a820500-c70a-11e8-8f92-1243d5b2ae18.png)

- Open the updated project and press and hold on the title bar. This will display the keys that are associated with each button:

![image](https://user-images.githubusercontent.com/24929507/46387691-43bfa180-c70b-11e8-89e3-ec9d46af8ad7.png)

 In this example, pressing the A key will capture a Downy Mildew feature on the left and B a Downy Mildew feature on the right.


