## Crop Budget Regions

Currently data is reported on three regions; the county, the AG district, and the State.  When a user requests a price, they get back as description of where the price came from.  We move from most to least specific; that is we go from county-> district-> state -> national based on the input.  We use FIPS codes for 

## Using the farm budget data for SWAP Modeling

One of the main purposes for the (farm-budgets-data) is to provide support for the creation of regional budgets that can be input into economic models like SWAP.  SWAP in particular needs budgets divided into a small number of categories; Land Rent, Labor, Supplies, and Water.  To that end, we will include a function that reports budgets per acre, which include the above breakdown. 

In order to calculate this for the AHB-PNW Crop management Zones, we run the budget application for each county in each CMZ, we then weight the budgets by the number of acres that exist for each commodity and for each pixel within the AHB grid.  

So, we create a table as so: 


