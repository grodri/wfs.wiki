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

Note that these are the URL's used to retrieve the dictionary and data files. The web pages describing each survey are best accessed from a browser using the address http://wfs.dhsprogram.com/index.cfm?ccode=co (substitute the survey identifier for `co`).

The next function is `wfs_get(dataset, filetype, source = "")` to retrieve a dictionary or data file, using the archive or a local folder. We noticed that R's `readLines()` was very slow over http, but `download.file()` was fast, so we create a temporary local file, download the file there, and *then* use `readLines()`.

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

In preparation for data extraction we need to parse a list of variables, which we do with `wfs_varlist(varlist, dct)`. The first argument is a string and the second a WFS dictionary as defined above (a string vector with a map attribute). The function expands the list and returns a map with the locations of the individual variables in the dictionary.

The list of variables is a comma-separated list of names, ranges, wildcards or shortcuts. We first tokenize the list by splitting on ",".  We then check for "all", which causes us to return the entire map.  Next we check for "births" and "unions" which are translated into ranges. Then we process each range using `wfs_range()`, any name with wildcards using `wfs_wild()`, and any plain names directly, adding all as individual variables to the output vector.

    > wfs:::wfs_varlist("v010, v101-v102", dct)
    v010 v101 v102 
      24   98   99 

The function `wfs_range(range, map)` has as first argument a vector with the range boundaries and as second argument a `map`, checks that the range is non-decreasing and returns the locations of all variables in the range.

    > wfs:::wfs_range(c("v101","v103"), map)
    v101 v102 v103 
      98   99  100

The function `wfs_wild(pattern, map)` takes a pattern and a map, translates `?` and `*` into regular expressions and then calls `stringr:::str_detect()` to match the names in `map` against the pattern. The following example matches the date of union for unions 1 to 8 using the patter "m??2":

    > wfs:::wfs_wild("m??2", map)
    m012 m022 m032 m042 m052 m062 m072 m082 
      59   70   74   78   82   86   90   94 

Putting all of this together, a call to `wfs_varlist(varlist, dct)` returns a map, that is a named numeric vector with the locations of the variables in the dictionary, and the names of the variables as the "names" attribute of the vector. This is the key to access the variable definition records in the dictionary.

### Value labels

The function `wfs_value_labels(varname, dct)` returns a data frame with the value labels for a variable, if any. Recall that value label records are found immediately after the variable definition record, but this may contain a back reference to the labels of another variable.  

    > wfs:::wfs_value_labels("v110", dct)
      value         label
    1     1          < 15
    2     2         15-17
    3     3         18-19
    4     4         20-21
    5     5         22-24
    6     6         25-29
    7     7          30 +
    8    88 Never married

The algorithm has two steps and essentially uses a stack of references.

1. We build a chain of back references starting with the variable in question, and adding any names found in the back reference field, storing them in a vector.

2. We traverse the chain starting with the last (earliest) entry in the vector and ending with the first (latest). For each entry that actually defines labels we add then to a named vector of labels with the values as names.  

The algorithm takes advantage of the fact that R will replace a vector element if it exists and otherwise add it. It is important to store the values as strings to obtain a sparse vector, otherwise the values 1, 2, 99 would produce a vector with 99 elements, 96 of them NA.

We collected a few test cases to check that the algorithm works: 

- `v627` -> `v626` -> `v618` in `mysr01`, where `v618` is the only one that actually defines value labels

- `s207`, `s209` and `s201` in `drsr03` are similar, they refer to `s204` which refers to `s202` but ony `s202` defines labels

- `in `krsr03` we have `v801` refers to `v703` which refers to `v702` but `v703` modifies the `v702` labels, while `v801` doesn't add anything

__Note__: The above example is based on an earlier version of this function. The code using a stack has not been committed yet. The above examples provide unit tests.