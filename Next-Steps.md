## Reshaping

The aim here is to provide functions to reshape the birth and union histories in the standard recode files, from wide to long and back. This turned out to be somewhat trickier than anticipated.

### The wide format

The birth history typically allows for up to 24 occurrences of five variables: order within multiple birth, date of birth, sex of child, age at death in completed years, and age at death in completed months. An exception is `drsr21`, which has only four variables, missing age at death in months. The union history allows up to 8 occurrences of four variables: type of union, date of union, status of union and date of dissolution.  

These variables have a prefix `b` for the birth and `m` for the union history, followed by a two-digit occurrence number, followed by a single-digit variable number. The function `wfs:::wfs_wide_names(prefix, maxoccur, nvars)` returns these names. For example `wfs::wfs_wide_names("m", 8, 4)` returns 
`m011, m012, m013, m014, m021, m022, m023, m024, ..., m081, m082, m083, m084`. One of the first things we need to check when we reshape long is that these variables exist.  

Reshaping needs to make allowance for wide files that may not have all 24 or 8 occurrences, which is often the case if we reshape long and then back to wide. Our solution is to `intersect` the wide names with the names in the dataset, to obtain the names of the `varying` variables. As a check that  the result includes at least one instance of each variable, we intersecting the varying names with `wfs:::wfs_wide_names(prefix,1,nvars)`.

### Variable types

R's  built-in `reshape()` function requires all occurrences of a given variable to be the same type, that is, all factors or all labelled vectors. This is not always the case with the histories in the WFS standard recode files. One reason is that the dictionaries did not always document all codes, which prevented conversion to factors. This issue has been solved by editing the dictionaries. Another reason is that occurrences other than the first do not always use a back reference to the value labels for the first occurrence. This is often the case with instances that were not used in a given survey, for example instances 20 and higher in `cosr02`'s birth history. Rather than modify the dictionaries we decided to handle this issue in code.

