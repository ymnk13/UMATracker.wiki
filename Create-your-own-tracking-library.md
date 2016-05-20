#Create the path for user defined tracking libs
```sh
mkdir ~/uma/tracking_system/your_own_tracking_lib_place
```
#UI Implementation
Install Qt5.

Launch Qt Designer and design the UI widget for your tracking lib.

The UI base widget code for Python can be generated from `.ui` file.
```sh
pyuic5 your_own_widget_base.ui -o your_own_widget_base.py
```

# Tracking algorithm Implementation
UMATracker recognizes the class `Widget` as the tracking lib.

Create the `Widget` class which inherits the UI base widget class created above.

You can use `numpy`, `scipy`, `sklearn`, `networkx`, `shapely` in your code.

The `Widget` class should have the following methods

## estimator_init(self)
Initialize the tracking estimator.
## reset_estimator(self)
Reset the tracking estimator.
## get_name(self)
Return the tracking estimator display name.
## get_tracking_n(self)
Return the number of individuals.
## get_attributes(self)
Return the dictionary.

This defines attributes in tracking results.

Each dictionary element has an attribute as a key and a discription of attributes as a value.

The following attribute keys are acceptable.
### position
`'position' : ('x', 'y')`
### rect
`'rect' : None`
### arrow
`'arrow' : ('x', 'y')`
### polygon
`'polygon' : None`
### path
`'path' : None`
## track(self, original_img, filtered_img) 
Return the tracking results as a dictionary which has items defined at `get_attributes`.
### position
`'position' : [pos_x, pos_y]`
### rect
`'rect' : [[top_left_x, top_left_y], [bottom_right_x, bottom_right_y]]`
### arrow
`'arrow' : [pos_x, pos_y]`
### polygon
`'polygon' : the_list_of_points`
### path
`'path' : the_list_of_points`