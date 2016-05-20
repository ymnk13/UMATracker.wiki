#Create the path for user defined tracking libs
```sh
mkdir ~/uma/tracking_system/your_own_tracking_lib_place
```

#UI
Install Qt5.

Launch Qt Designer and create the UI widget for your tracking lib.

You can generate the UI widget code for Python.
```sh
pyuic5 your_own_widget_base.ui -o your_own_widget_base.py
```

UMATracker recognizes the class `Widget` as the tracking lib.