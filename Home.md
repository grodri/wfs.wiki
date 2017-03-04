Development Notes
-----------------

If you are not familiar with machine-readable WFS dictionaries you will find a brief
description of the format [[here|Wfs Dictionaries]].

The idea is to have four *interface* functions:

+ wfs_view() to view data dictionaries
+ wfs_extract() to extract variables
+ wfs_reshape() to reshape the union and birth histories
+ wfs_copy() to make local copies of the dictionary and data

All four functions are documented using roxygen. 

These in turn call several *implementation* functions that  are not visible to the end user.

### Accessing the archive

We start with `wfs_url(dataset = "")` to return the URL of the data archive. If a dataset is specified we append a survey identifier. This is the country code for all surveys except the second DR survey, for which we use `dr2`.

The next function is `wfs_get(dataset, filetype, source = "")` to retrieve a dictionary or data file, using the archive or a local folder. We noticed that R's `readLines()` was very slow over http, but `download.file()` was fast, so we create a temporary local file, copy the file there and *then* use `readLines()`.

### The dictionary

The function `wfs_dct(dataset, source = "")` returns a WFS dictionary, which is simply a string vector with a "map" attribute. The function calls `wfs_get()` to get the file, and then removes all comments that start with `*`. Records that start with with `A-Z` are variable definition records and we store their indices in a numeric vector `varlocs`. The actual names are trimmed and converted to lowercase, and then use as names of the vector, which is returned as a "map" attribute. The caller can use `dct[map[varname]]` to retrieve the definition of a variable given its name. There might be a gain in using a true hashtable here, but given the size of the files the simpler code appears to work well enough. 

The current code here uses `stringr::str_to_lower()` and `stringr::str_trim()`, which introduce a dependency on the `stringr` package. 

### Variable lists

In preparation for data extraction we need to parse a list of variables, which we do with `wfs_varlist(varlist, dct)`. The first argument is a string and the second a WFS dictionary as defined above (a string vector with a map attribute). The function expands the list and returns the locations of the individual variables in the dictionary.

The list of variables is a comma-separated list of names, ranges, wildcards or shortcuts. We first tokenize the list by splitting on ",".  We then check for "all", which causes as to return the entire map.  Next we check for "births" and "unions" which are translated into ranges. Then we process each range using `wfs_range()`, and any wildcards using `wfs_wild()`, adding these as well as individual variables to the output vector.
