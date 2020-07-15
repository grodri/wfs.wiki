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

These in turn call several *implementation* functions that  are not visible to the end user. However, they can be accessed using the prefix `wfs:::` as shown in the examples below.

### Accessing the archive

We start with `wfs_url(dataset = "")` to return the URL of the data archive. If a dataset is specified we append a survey identifier. This is the country code for all surveys except the second DR survey, for which we use `dr2`. For example: 

    > wfs:::wfs_url("cosr02")
    [1] "https://wfs.dhsprogram.com/co"

Note that these are the URL's used to retrieve the dictionary and data files. The web pages describing each survey are best accessed from a browser using the address https://wfs.dhsprogram.com/index.cfm?ccode=co (substitute the survey identifier for `co`).

The next function is `wfs_get(dataset, filetype, source = "")` to retrieve a dictionary or data file, using the data archive or a local folder. We noticed that R's `readLines()` was very slow over http, but `download.file()` was fast, so we create a temporary local file, download the file there, and *then* use `readLines()`.

__Update_ Code was updated July 15 to allow `mx2` and potentially other second-round surveys.

### The dictionary

The function `wfs_dct(dataset, source = "")` returns a WFS dictionary, which is simply a string vector with a "map" attribute. The function calls `wfs_get()` to get the file, and then removes all comments that start with `*`. Records that start with with `A-Z` are variable definition records and we store their indices in a numeric vector `varlocs`. The actual names are trimmed and converted to lowercase, and then used as names of the vector, which is returned as a "map" attribute. The caller can use `dct[map[varname]]` to retrieve the definition of a variable given its name. There might be a gain in using a true hashtable here, but given the size of the files the simpler code appears to work well enough. 

    > dct = wfs:::wfs_dct("cosr02")
    > map = attr(dct, "map")
    > head(map)
    v001 v002 v003 v004 v005 v006 
      12   13   16   17   18   19
    > dct[map["v001"]]
    [1] "V001        1 16                   Identification                               "

In this example `v001` is defined in line 12 of the dictionary, which tells us it starts in column 1 and takes up 16 columns. The label tells us that this is an identification variable.

The current code here uses `stringr::str_to_lower()` and `stringr::str_trim()`, which introduce a dependency on the `stringr` package. 

### Variable lists

In preparation for data extraction we need to parse a list of variables, which we do with `wfs_varlist(varlist, dct)`. The first argument is a string and the second a WFS dictionary as defined above (a string vector with a map attribute). The function expands the list and returns a map with the locations of the individual variables in the dictionary.

The list of variables is a comma-separated list of names, ranges, wildcards or shortcuts. We first check for "all", which causes us to return the entire map. Otherwise we tokenize the list by splitting on ",".  We then check each token. First we check for the keywords "births" and "unions", which are translated into ranges. Then we process each range using `wfs_range()`, any name with wildcards using `wfs_wild()`, and any plain names directly, adding all as individual variables to the output vector.

    > wfs:::wfs_varlist("v010, v101-v102", dct)
    v010 v101 v102 
      24   98   99 

The function `wfs_range(range, map)` has as first argument a vector with the range boundaries and as second argument a `map`. It checks that the range is non-decreasing and returns the locations of all variables in the range.

    > wfs:::wfs_range(c("v101","v103"), map)
    v101 v102 v103 
      98   99  100

The function `wfs_wild(pattern, map)` takes a pattern and a map, translates `?` and `*` into regular expressions and then calls `stringr:::str_detect()` to match the names in `map` against the pattern. The following example matches the date of union for unions 1 to 8 using the pattern "m??2":

    > wfs:::wfs_wild("m??2", map)
    m012 m022 m032 m042 m052 m062 m072 m082 
      59   70   74   78   82   86   90   94 

Putting all of this together, a call to `wfs_varlist(varlist, dct)` returns a map;  that is, a named numeric vector with the locations of the variables in the dictionary, and the names of the variables as the "names" attribute of the vector. This is the key to access the variable definition records in the dictionary.

### Value labels

The function `wfs_value_labels(varname, dct)` returns a named integer vector with the value labels for a variable, if any. Recall that value label records are found immediately after the variable definition record, but this may contain a back reference to the labels of another variable.  

    > wfs:::wfs_value_labels("v104", dct)
          Married       Widowed      Divorced     Separated Never married 
                1             2             3             4            88 
 
The algorithm has two steps:

1. We build a chain of back references, starting with the variable in question and adding any names found in the back reference field, storing them in a vector, but only if they define (or modify) labels.

2. We traverse the chain starting with the last entry in the vector and ending with the first, thus simulating a stack. For each entry we extract the labels and add them to a named vector of labels with the values as names.

The method takes advantage of the fact that R will replace a vector element if it exists and otherwise add it. 
We store the values as strings to obtain a sparse vector. 

We collected a few test cases to check that the algorithm works: 

- `mysr01`: `v627` -> `v626` -> `v618`, where `v618` is the only one that actually defines value labels

- `drsr03`: `s207` and `s209`  refer to `s204` which refers to `s202`, this defines labels and `s204` adds 88.

- `krsr03`:  `v801` refers to `v703` which refers to `v702`, but `v703` modifies the `v702` labels, while `v801` doesn't add anything

When we are done updating a labelset we create a new integer vector using the labels as names and sort it.

__Update__. We expected all labeled values to be integer codes, but a few dictionaries use `#` or `BLK` to label a blank value. These are always missing values, which in R cannot be labelled anyway. The code was updated to ignore labels associated with non-integer values.

### Data extraction

We are now ready to extract data.  The interface function `wfs_extract(varlist, dataset, source = "", convert.factors = TRUE)` will extract a set of variables from a given dataset using the DHS archive or a local source.

The first thing we need to do is download the data and dictionary, which we do with `wfs_dct()` and `wfs_get()`, creating a variable map. We then parse the variable list using `wfs_varlist()` as described above. The end result is a named
integer vector with the locations of the variables in the dictionary, using the variable names as keys (namely the "names" attribute).  

Variables in a WFS datasets are either integer or string; most take integer codes, but there are a few exceptions, usually for identification variables. We extract all variables as strings, using their location and length as given in the dictionary. We then convert variables that take 8 columns or less to integers, an empirical rule that works for all of these datasets.

__Update__. Well, *almost* all. Turns out some variables that take 8 columns or less include non-numeric values, a case in point being `x804` in `bdsr03`, which has occupation codes `0X00`, `0x10` and `0X99`. At the moment all these values are converted to `NA`. The code that converts numeric codes such as `8888` to `NA` was modified to consider that the variable could have `NA` values already. Another interesting case is `jmhh01`, a household data file, where `REL` codes relationship to the head using codes `H`, `S`, `C`, `B`, `M` `)`, and `F`. At the moment all these values are converted to missing and the value labels are ignored.

Some integer variables define "not applicable" and "special codes". We decided to recode "not applicable" to NA, but leave it up to the analyst to decide how to treat "special codes", which will be added as an attribute to the corresponding variable. More on this below.

__Labels__

An important design decision was what to do with variable and value labels. We decided to use the `labelled` package, which introduces a "labelled" class and can handle both variable and value labels.  This is the same approach used in the `haven` package for converting SAS, SPSS and Stata datasets to R.  

The haven package does not convert labeled vectors to factors, but assumes most users will do so soon after extraction. We thought it would make things easier for users if we did the conversion by default, but we only convert variables to factors when all values other than NA have labels. All others are left as labeled, and we store the value labels by calling the `labelled:val_labels()` function with the variable and the labels extracted as noted above.

Finally we assign variable labels when present by calling the function `labelled:var_label()`. We found that this function must be called *after* conversion to factors for the attribute to stick. A nice side effect is that R Studio's `View()` function will show the variable labels for both factors and labelled variables.

__Update on special codes__. When a variable declares a *special* code we store it as a `"special"` attribute of the variable. Codes equal to or greater than this value require special care in analysis. When the variable is converted to a factor the numeric code changes. For example in `cosr02`, the variable `v505` codes desire for the last pregnancy using `1=wanted`, `2=unwanted`, `3=undecided`, `88=not ev 1+fert preg` and `99=note stated`. Here 88 is declared as `NA` and `99` as special. When the variable is converted to a factor, the `88` becomes `NA` and `99` becomes `4`. At the moment we do not store a special attribute for factors. One possibility is to store the index `4`. A better alternative might be to store the label, but not all special codes are labelled. Also, the special code sometimes defines a range. For example in `cosr02`, the variable `v301` records months of breastfeeding in the open interval using `88=no open interval`, `96=still breastfeeding`, `98=did not breastfeed` and `99=not stated`, and declared `88` as missing and `96` as special. This variable is not converted to a factor because not all values are labelled, so we simply store `96`. Another idea is to add brackets to labels that correspond to special values, for example `<not stated>`, which mimics `<NA>`.

__Update on conversion errors__. The update pushed on July 15 makes the code robust to misaligned integers by trimming each field before conversion. It also allows decimal values, which arise in a community survey from the Philippines. Blanks values are always converted to `NA`.