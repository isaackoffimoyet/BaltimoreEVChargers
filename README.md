# BaltimoreEVChargers (Status: IN PROGRESS)
Built a Python project with assistance from Claude that projects areas in Baltimore MSA with highest demand based on demographic characteristics for EV charging infrastructure.

_NOTE: CURRENT NOTEBOOK OUTPUT USES DATA FROM JULY 2026, CERTAIN FIGURES IN THIS README HAVE BEEN UPDATED TO REFLECT DATA FROM NOV 2026. (e.g. number of recommended sites) - Will re-export once complete._

**Key Question:** Where could new DCFC (DC Fast Chargers) go in order to maximize both coverage and return on investment (ROI) in the Baltimore Metro Area. 

This project addresses this by estimating demand, then converting it into cash flows, which are then used to list the tracts where 10-year NPV is positive. 

The majority of this project was built with assistance from Claude. 

**Data:**
1. AFDC Alternative Fuel Stations API - Existing Locations, Types, Pricing
2. ACS 5-Year (2023) - Census Tract Demographic Information
3. Census TIGER - Tract Boundaries
4. LEHD LODES - Jobs and Wages
5. OpenStreetMap - Retail and Office Locations
Other Sources (primarily used for assumptions): BGE Tariffs, DOE Cost Benchmarks, MD EVSE Rebate

**Step 1: Spacial Analysis**

I analyzed existing stations using KDE maps and rejected complete spacial randomness using Ripley's K (pointpats.k_test). This suggests that chargers are clusters around specific locations. 

**Step 2: Demand Model**

Now that it's proven that chargers are clustered around specific locations, I ran two negative binomial regressions for Baltimore City and surrounding Suburban/Rural tracts. I made sure to account for any collinear datapoints like income and home value. 

With these models I inferred that, in Baltimore City, income, population density, median age, job density, and % single-family homes were the strongest predictors of charger locations. In the surrounding suburbs and rural areas income, vehicles per household, population density, median age, and job density were the strongest predictors. 

Overall, job density appear to be the strongest positive signal across tracts and while population density was the strongest negative signal. The latter originally surprised me; however, upon further considerations made sense considering the fact that many EV drivers have access to chargers at home. 

**Step 3: Financial Model**

From here, I constructed a 10-year DCF model with a 10% discount rate. This rate was determined by Claude. I estimated CapEx to be around $90000 per charger for a 4 charger DCFC station, which I reduced after considering Maryland's EVSE rebate (50%, capped at $5000 per charger). I also estimated OpEx after construction to be based on BGE's time-of-use rates, which I uploaded to Claude and had implement into my models.

I projected revenue per station to be capped at physical capacity at each station (40 minute sessions, 20 uptime hours a day) multiplied by the region's median AFDC price (~ $0.48/kWh). 

For context, my original project investigated both L2 (Level 2) and DCFC sites. At this point, I determined that L2 chargers were highly unprofitable for this region, and thus were omitted in the remainder of this project. 

**Step 4: Site Selection**

Using only positive NPV tracts, I removed tracts that my model flagged as outliers based on whether it failed certain indicators such as being well below mean jobs per resident, mean share of high-wage jobs, and mean education. This was implemented primarily because of issues faced with the model highlighting industrial employment zones in East Baltimore. 

From here, I also filtered out tracts with existing stations and placed each new site at a retail or office location indicated by Open Street Maps. Tracts without any such location were dropped. 

My model recommended a total of 22 sites in the region with NPV's ranging from $1.3 million to $7000. I checked all 22 sites individually and confirm that the highest NPV locations were in neighborhoods that it would make sense to have a EV charging station. 

**Step 5: Next Steps**

I am in the process of validating this data against comparable metropolitan areas like St. Louis and Richmond. 

I am also considering limitations of my research, which I will expand on soon. 



