Welcome to the AWK-scripts-for-GAMS- wiki!

### Search for a pattern in text files and print this line plus two lines before and after this line
Rules in awk are executed line by line. If a line causes certain problems, one can print this line. However, the analyst may wish to print this line together with the preceding and succeeding lines in order to better understand the problem and identify a solution. The script below does exactly this.

[Print Line plus 2 preceding and following lines](https://github.com/uwe-schneider/awkingams/blob/master/awk_showline_plusminus2.gms)

### Correct missing quotes in comma separated files
Many large data sets are formatted as comma separated values (csv). The data fields are often enclosed in double quotes to avoid problems with special characters. These data sets can contain several types of errors. 
