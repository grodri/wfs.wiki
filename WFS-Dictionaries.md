An innovative feature of the WFS program was the use of machine-readable dictionaries to describe the data. The data themselves are fixed-format ASCII files. A dictionary is simply an ASCII file that has three types of lines:

+ variable definition records that start with an alphabetic character
+ value definition records that start with a blank
+ comments that start with any other character

Variable definition records have a fixed format:

|Column | Contents          | Remarks|
|------:|:------------------|:-------|
| 1-6   | Variable name     | A name of up to six characters starting with a letter |
| 10-13 | Starting location | Column where the variable starts |
| 15-16 | Length            | Number of position occupied by the variable |
| 17-20 | Minimum           | Lowest value, for numeric variables |
| 21-24 | Maximum           | Highest value other than not applicable or special codes |
| 26-29 | Not applicable    | Code used for not applicable, if any |
| 31-34 | Special code      | Any code equal to or higher than this requires special treatment |
| 36-65 | Variable label    | A string of up to 30 characters describing the variable |
| 67-72 | Value label ref   | Variable shares value labels with earlier var named here |

Value definition records follow immediately after the variable definition and define value labels.
If used in conjunction with a value label reference they can be used to add new labels or redefine
old ones. The have the following fixed format:

|Column | Contents | Remarks|
|------:|:---------|:-------|
| 36-39 | Value    | The code being defined |
| 44-63 | Label    | A string of up to 20 characters, left justified. }

Positions 73-80 of all entries are reserved for a sequence numbers. All numeric values are
right justified and all string values are left justified. Comments usually start with `*`
but some dictionaries use `(` for metadata, `$` for formatting information, and 
'>' for describing birth or union histories in a table style. Our code ignores all comments. 

All dictionaries include a description of the format. 
WFS dictionaries are both human and machine-readable, and often include the WFS logo
using "ASCII art". Here's the description of `v012` in a sample dictionary

<pre>
V012       49  2   1   4           Age <10 yr grps>                             
                                      1    15-24                                
                                      2    25-34                                
                                      3    35-44                                
                                      4    45-49      
</pre>

The `wfs_view(dataset)` command allows viewing a data dictionary and thus selecting the
variables one might want to extract.

