#Create the path for user defined tracking libs
```sh
mkdir ~/uma
cd ~/uma
mkdir tracking_system
```

#UI
Install Qt5.

Launch Qt Designer and create the UI widget for your tracking lib.

You can generate the UI widget code for Python.
```sh
pyuic5 your_own_widget.ui -o your_own_widget.py
```

