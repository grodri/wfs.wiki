Development Notes
-----------------

The idea is to have four *interface* functions:

+ wfs_view() to view data dictionaries
+ wfs_extract() to extract variables
+ wfs_reshape() to reshape the union and birth histories
+ wfs_copy() to make local copies of the dictionary and data

All four functions are documented using roxygen. 

These in turn call several *implementation* functions that  are not visible to the end user.


