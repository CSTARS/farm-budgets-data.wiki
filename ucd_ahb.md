The *UCD-AHB* directory constitutes UC Davis' best effort to formulate crop budgets for the Western US, for the years 2008 thru 2012, in the context of the original ABH project.

## poplar_yield

The poplar_yield data comes from the UCD-AHB project. This project
includes data that predicts poplar yield on a 4km grid.  In order to
calculate the polar yield from this, we compute the pixel fraction for
each county, and then use this to calculate the yield for each county.

```{sql}
create temp table poplar_cnty_yield as
select fips,date,
sum(avg_irrigated_yield*fraction)/sum(fraction) as irrigated_yield,
sum(avg_nonirrigated_yield*fraction)/sum(fraction) as nonirrigated_yield,
sum(avg_irrigation*fraction)/sum(fraction) as irrigation
from m3pgjs.harvest_avg join m3pg.county_pixel_fraction
using (pid)
group by date,fips
order by date,fips;
```

The tables m3pgjs.harvest includes the average value of yields and
irrigation requirements for 8 different models of poplar.  The values
are in dry basis Mg/ha/yr for the yields, and cm/ha/yr for the
irrigation.

At this point we have data at the county level for each year over
which the model was run.  The current model then outputs the yield
data as an average over all harvests.

```{sql}
create temp view poplar_avg_cnty_yield as 
 select fips,
 avg(irrigated_yield)::decimal(6,2) as irrigated_yield,
 avg(nonirrigated_yield)::decimal(6,2) as nonirrigated_yield,
 avg(irrigation)::decimal(6,2) as irrigation
 from poplar_cnty_yield group by fips;
 
\COPY (select * from poplar_avg_cnty_yield ) to ~/poplar_yield.csv with csv header
 ```

## Land Rent 
Irrigated land rent is taken directly from the [USDA's National Agricultural Statistics Service (NASS)][NASS-AG].

## Labor
Labor costs are a subset for the US [Bureau of Labor Statistics][BLS].  There is currently now forecasting model for the labor costs going into the future.


[NASS-AG]: http://www.nass.usda.gov/
[BLS]: http://www.bls.gov/
