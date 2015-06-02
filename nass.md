The NASS data comes almost exclusively from another github project, https://github.com/CSTARS/nass-summary.  The idea was that the NASS summary are useful for other projects as well, though this is questionable :)  Even so, the NASS section is pretty complicated.

## commodity_price

The commodity_price table includes all the recent survey data on commodity prices.  The original NASS quickstats data is used, and any price related dataitems are parsed to determine the units, and which subcommodities are referenced.  As in the production tables, when missing, higher level subcommodities are added together.  This can be confusing with prices however, as for example the yields between processsing and market tomatoes are so different they really shouldn't be added together.  No items with different units are combined, so in that case you have price values for each unit type of the commodities. 

## commodity_county_yield

The commodity_county_yield data provides an estimate of the yields for all commodities and all counties in our region. Although there are a large number of columns, it's a simple table.  Unlike the other tables, this does not have a ```location``` column, as there are three locations for each row.  ```fips``` is the county, ```adc``` is the Agricultural Domain code, and ```state``` is the state fips code.  There are 7 yield estimates, one at the county level, one at the adc level, and 4 at the state level.  The ```county_yield, ad_yield, st_yield``` are all determined from harvested acres vs production from census data (averaged from census data from 2002-2012),  The ```st_irrigated, st_partial, st_none``` are from the _survey_ and are directly reported yields, and full, partial and no irrigation levels.  

The ```yield``` column is the best estimate, and prioritizes by county, adc, st.  Note however, the since we only have production levels at the county level, we can't assign both an irrigated and non-irrigated value within a county without some additional assumptions.


