# Allowable Codes

All spatial data is represented in the farm-budgets-data files with one column and a particular code.  The column is called *boundary* and the code is a limited set of codes available for use, and these are shown below: 

* *[ANSI / State Codes](http://www.census.gov/geo/reference/ansi_statetables.html)*  Either the two letter code (ALL CAPS), or two number numeric code are allowed.  The two letter code is preferred.

* *[ANSI / FIPS County Codes](http://www.census.gov/geo/reference/codes/cou.html)* Only the 6 number numeric code is allowed.  

* *[USDA Agricultural Districts] Only a 7 alpha-numeric designation is allowed.  This is a locally defined code.

## Processing 

The following pseudo-code is used for code determination.

 reexp Match | Code type
 --- | ---
 ```/^[A-Z]{2}$/``` | State Code
 ```/^\d{2}$/``` | State Code
 ```/^\d{6}$/``` | County Code
```/^\d{2}ag\d{3}$/``` | Ag District
 