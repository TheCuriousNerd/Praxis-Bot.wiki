The command response syntax allows you to create responses that require the execution of command functions.
However, functions will only be executed if they are contained by parenthesis. You are able to nest parenthesis inside of each other to allow you to have functions that are used as inputs for other functions.

**ie:** <br>
Will **Not** Run Properly:
`#* is equal to $math (#*)`

Will Run Properly:
`(#*) is equal to ($math (#*))`


**Function Name to Execute.** <br>
`$functionName` <br>
<br>
**Passes All Arguments from the command input.** <br>
`#*` <br>
**Passes The First Argument from the command input.** <br>
`#0` <br>
<br>
**(Saved Variables Not Functional Yet)** <br>
`@VarName` <br>
<br>

***


# Default Examples:

## Example 1
**Command:**<br>
&nbsp;&nbsp;&nbsp;_`!convertunit 1 ft in`_<br>
**Command Response String:**<br>
&nbsp;&nbsp;&nbsp;_`(#0) (#1) = ($math_unitConversion (#*)) (#2)`_ <br>
**Processed Response:** <br>
&nbsp;&nbsp;&nbsp;_`1 ft = 12.000000000000002 in`_ <br>
<br>
## Example 2
**Command:**<br>
&nbsp;&nbsp;&nbsp;_`!math 2*3`_<br>
**Command Response String:** <br>
&nbsp;&nbsp;&nbsp;_`(#*) = ($math (#*))`_<br>
**Processed Response:** <br>
&nbsp;&nbsp;&nbsp;_`2*3 = 6`_<br>
<br>


***
