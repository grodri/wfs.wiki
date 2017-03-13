### Data Extraction

We now have all the elements needed for data extraction. The first step is to download the file, which we do in two steps, using `download.file()` for speedy download and `readLines()` to read the data file into a string vector. The second step is to extract the variables needed, using a list of variables and a dictionary to construct a list of `varlocs` giving the location of the variable definition record in the dictionary, from which we can extract the starting location and length (as well as other things). 

At this point we need to make a decision on data types.  All WFS variables using 1-8 columns in the data files are integers.
Variables that take up 9 or more columns are usually ids and will be kept as strings. On a first pass we extract all variables as strings, and then convert those no longer than 8 characters to integers. If the variable defines a "not applicable" code we recode that value to NA.

The final step is to convert variables to factors unless this option has been turned off. The rule is very simple: we convert a variable to a factor if it defines value labels and *all* values other than NA are labeled. Otherwise we keep the numeric codes.

In addition to the actual data, the returned data frame has two attributes: 

1. a data frame indexed by variable name giving each variable's *special code* if any (otherwise NA) and the name of the *value label* set (otherwise ""), and the variable *label*. 

2. a data frame of value labels indexed by the name of the label set. This includes only variables that were *not* converted to factors. An alternative is to include all variables with value labels, so we have a record of the numeric codes that were used even when the variable is converted to a factor. 

### Reshaping

When a WFS data frame is reshaped from long to wide format we simply collapse `m01j` to `m08j` to `mj` for each of the four union history variables, or `b01j` to `b24j` for each of the five birth history variables. This requires modifying the variable and value attributes.