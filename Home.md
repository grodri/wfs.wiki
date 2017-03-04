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

These in turn call several *implementation* functions that  are not visible to the end user. However, they can be accesses using the prefix `wfs:::` as shown in the examples below.

### Accessing the archive

We start with `wfs_url(dataset = "")` to return the URL of the data archive. If a dataset is specified we append a survey identifier. This is the country code for all surveys except the second DR survey, for which we use `dr2`. For example: 

    > wfs:::wfs_url("cosr02")
    [1] "http://wfs.dhsprogram.com/co"

The next function is `wfs_get(dataset, filetype, source = "")` to retrieve a dictionary or data file, using the archive or a local folder. We noticed that R's `readLines()` was very slow over http, but `download.file()` was fast, so we create a temporary local file, copy the file there and *then* use `readLines()`.

### The dictionary

The function `wfs_dct(dataset, source = "")` returns a WFS dictionary, which is simply a string vector with a "map" attribute. The function calls `wfs_get()` to get the file, and then removes all comments that start with `*`. Records that start with with `A-Z` are variable definition records and we store their indices in a numeric vector `varlocs`. The actual names are trimmed and converted to lowercase, and then use as names of the vector, which is returned as a "map" attribute. The caller can use `dct[map[varname]]` to retrieve the definition of a variable given its name. There might be a gain in using a true hashtable here, but given the size of the files the simpler code appears to work well enough. 

    > dct = wfs:::wfs_dct("cosr02")
    > map = attr(dct, "map")
    > head(map)
    v001 v002 v003 v004 v005 v006 
      12   13   16   17   18   19
    > dct[map["v001"]]
    [1] "V001        1 16                   Identification                               "

In this example `v001` is defined in line 12 of the dictionary, which tells us it is an identification variables
that starts in column 1 and takes up 16 columns. 

The current code here uses `stringr::str_to_lower()` and `stringr::str_trim()`, which introduce a dependency on the `stringr` package. 

### Variable lists

In preparation for data extraction we need to parse a list of variables, which we do with `wfs_varlist(varlist, dct)`. The first argument is a string and the second a WFS dictionary as defined above (a string vector with a map attribute). The function expands the list and returns the locations of the individual variables in the dictionary.

The list of variables is a comma-separated list of names, ranges, wildcards or shortcuts. We first tokenize the list by splitting on ",".  We then check for "all", which causes as to return the entire map.  Next we check for "births" and "unions" which are translated into ranges. Then we process each range using `wfs_range()`, any name with wildcards using `wfs_wild()`, and any plain names directly, adding all as individual variables to the output vector.

    > wfs:::wfs_varlist("v010, v101-v102", dct)
    v010 v101 v102 
      24   98   99 
    > dct[24]
    [1] "V010       45  2  15  49           Age in completed years      

The function `wfs_varlist(range, map)` has as first argument a vector with the range boundaries and as second argument a `map`, checks that the range is non-decreasing and returns the locations of all variables in the range.

    > wfs:::wfs_range(c("v101","v103"), map)
    v101 v102 v103 
      98   99  100

The function `wfs_wild(pattern, map)` takes a pattern and a map, translates `?` and `*` into regular expressions and then calls `stringr:::str_detect()` to match the names in `map` against the pattern. The following example matches the date of union for unions 1 to 8 using the patter "m??2":

    > wfs:::wfs_wild("m??2", map)
    m012 m022 m032 m042 m052 m062 m072 m082 
      59   70   74   78   82   86   90   94 

Putting all of this together, a call to `wfs_varlist(varlist, dct)` returns a map, that is a named numeric vector with the locations of the variables in the dictionary, and the names of the variables as the "names" attribute of the vector. This is the key to access the variable definition records in the dictionary.

