# Algorithm of calculating the frost-free period and the frost dates

The minimum daily temperatures are a necessary variable for determining frost 
dates. The daily minimum is determined to be the lowest value of the hourly temperatures each day. It is also possible to reduce the searching for the minimum temperature 
of the day calculation to the time around sunrise, as usually the lowest daytime temperatures are just after sunrise.[7] The algorithm also allows us to request more hours 
of frost per day to mark a day as the day of frost if we are only interested in more 
hours of frost daily (one hour of frost is negligible for us). We search for the days where 
the minimum is below 0°C. Subsequently the algorithm calculates the last freezing day 
of each year for the spring period and the ﬁrst freezing day for the autumn period. 
The spring period is set as a six-month period from the coldest month, the autumn 
period as 6 months before the coldest month. For the sake of simplicity, the coldest 
month is designated as January for the northern hemisphere and July for the southern 
hemisphere, which is the central month of the meteorologist winter season.

The hemisphere is determined from latitude. The resulting last spring frost date 
and ﬁrst autumn frost date are calculated from the annual frost dates with a corresponding probability. The frost-free period is calculated as the period between the last and the ﬁrst frost date. Similarly, it is possible to calculate the dates for another 
temperature threshold (for example for moderate freeze -2°C). 
There are also occasional frosts in summer in some areas, therefore, by altering 
the input parameters, it is possible to calculate more ﬁrst/last days of frost in a row as 
the last/ﬁrst frost date. The last/ﬁrst frost date with deﬁned probability is calculated 
from all selected years using the normal distribution. Standard deviation and mean 
for the normal distribution is calculated from the frost dates of each year. Frost-free 
period with deﬁned probability is calculated as the diﬀerence between these last/ﬁrst 
frost dates. The scheme of the algorithm is in following ﬁgure.
![](https://github.com/JiriVales/agroclimatic-factors/blob/master/figures/1.png?raw=true)
## Input 
+ Copernicus ERA5-Land hourly data from 1979 to present, variable 2m tempera- 
ture ( NECDF ﬁles by years, selected area) 
+ Parameters of selected years: start year (integer), end year (integer). The al- 
gorithm calculates frost-free periods and frost dates of each year between these 
years and the probability of frost-free period and frost date from all these years. 
+ Parameters of daily hours of minimum temperatures: start hour (integer, values 
between 0 and 23), end hour (integer, values between 0 and 23). It can be set to 
0, 23 or changed to sunrise hours 
+ Parameters of frost day deﬁnition: a deﬁned temperature in °C (integer), for 
example, the already mentioned 0 or -2 °C number of hours with deﬁned temper- 
ature (integer, values between 1 and 24) 
+ Parameters of the last/ﬁrst frost date deﬁnition number of frost days in a row 
considered as the last/ﬁrst frost date (integer, values equal to one or greater) 
+ Parameter of a probability: a deﬁned probability of the frost-free period and frost 
dates from selected years to get results with corresponding probability (integer, 
percent, values between 10 and 90). This probability can be obtained in the case 
of 2 or more calculated years. 
## Output 
Geojson and Shapeﬁle - points with attributes: 
+ The ﬁrst frost date of each year (date) 
+ The last frost date of each year (date) 
+ The frost-free period of each year (integer, days) 
+ The ﬁrst frost date with a deﬁned probability (date) 
+ The last frost date with a deﬁned probability (date) 
+ The frost-free season with a deﬁned probability (integer, days) 
+ Number of frost days of each year (integer, days) 
+ The average number of frost days (integer, days) 
+ The trend of the ﬁrst/last frost dates 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (integer, days) 



# Algorithm of calculating the last fall dates with required soil temperature
The last fall date with required soil temperature is calculated from daily average temperatures. Either the average can be calculated from all hours of the day or the calculation can be simpliﬁed to a lower number of hours (soil temperatures do not have 
signiﬁcant daily variability). We ﬁnd days that are during the fall period and where the 
daily average is above a soil temperature threshold. Subsequently, the searched date 
of each year is the last day of these days. The fall period is set as 6 months before the 
coldest month. For the sake of simplicity, the coldest month is designated as January 
for the northern hemisphere and July for the southern hemisphere, which is the central 
month of the meteorologist winter season.

The last fall date with deﬁned probability is calculated from all selected years using 
the normal distribution. Standard deviation and mean for the normal distribution is 
calculated from the last dates of each year. The scheme of the algorithm is in following 
ﬁgure.

![](https://github.com/JiriVales/agroclimatic-factors/blob/master/figures/2.png?raw=true)

## Input 
+ Copernicus ERA5-Land hourly data from 1979 to present, variable Soil temper- 
ature level 2 (NECDF ﬁles by years, selected area)
+ Parameters of selected years: start year (integer), end year (integer). The al- 
gorithm calculates the last fall date of each year between these years and the 
probability of the fall date from all these years. 
+ Parameters of daily hours with soil temperatures: start hour (integer, values 
between 0 and 23), end hour (integer, values between 0 and 23). It can be set to 
0, 23, or limited to fewer hours if necessary. 
+ Parameter of temperature threshold for fall nitrogen application (integer, degrees 
Celsius, recommended values: 10 or 16) 
+ Parameter of a probability: a deﬁned probability of the last fall date from selected years to get results with corresponding probability (integer, percent, values 
between 10 and 90). This probability can be obtained in the case of 2 or more 
calculated years. 
## Output 
Geojson and Shapeﬁle - points with attributes: 
+ The last fall date of each year (date) 
+ The last fall date with a deﬁned probability (date) 
+ The trend of the last fall dates 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (integer, days)
# Algorithm of calculating information about solar radiation during the year
Daily solar radiation is obtained from the sum of hourly solar radiation. Subsequently, 
weekly solar radiation is calculated from daily values. The weeks do not correspond to 
the weeks in the calendar, but they are seven-day cycles from the beginning of the year 
(or selected another start of the year, eg the start of the growing season). Solar radiation accumulated weekly is then calculated for each year a then there is also calculated 
average value of year accumulation. The accumulated values give information on the 
annual availability of solar radiation for crops. Average weekly radiation is calculated 
from weekly values and is used to provide information on the likely amount of radiation 
available during each week and the trend over the years. The algorithm also calculates 
the annual radiation, the average of the selected years, and the coeﬃcient of the linear 
trend of these values. The scheme of the algorithm is in following ﬁgure.
![](https://github.com/JiriVales/agroclimatic-factors/blob/master/figures/3.png?raw=true)
## Input 
+ Copernicus ERA5-Land hourly data from 1979 to present, variable 
+ Surface net solar radiation (NECDF ﬁles by years, selected area) 
+ Parameters of selected years: start year (integer), end year (integer). The algorithm calculates solar of each year between these years and the average of solar 
radiation from all these years. Average can be obtained in the case of 2 or more 
calculated years. 
+ Parameters of a selected period of the year, start date: start month (integer), 
start day (integer), end date: end month (integer), end day (integer). Solar 
radiation can be calculated for the whole year, growing season, or other selected 
period. 
+ Parameter of units, oﬀered units: J*m , MJ*m , Wh, kWh 
## Output 
Geojson and Shapeﬁle (more ﬁles) - points with attributes: 
+ The annual sum of solar radiation of each year (decimal number) 
+ The average annual sum of solar radiation (decimal number) 
+ The trend of the annual solar radiation 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, selected units) 
+ The accumulated solar radiation weekly of each year (decimal number) 
+ The average accumulated solar radiation weekly (decimal number) 
+ The weekly solar radiation of each year (decimal number) 
+ The average weekly solar radiation (decimal number) 
+ The trend of the solar radiation of each week 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, selected units) 

# Growing degree units, heat stress units, number of growing days, number of days with optimal temperatures for growing
First, the daily temperature average and the daily temperature maximum are calculated from the hourly temperatures. To calculate the HSU, the calculated daily 
maximum temperature is taken and compared with the entered maximum absolute 
temperature threshold of the crop. When a maximum daily temperature is greater 
than a threshold, the diﬀerence is allocated for that day as an HSU value. Similarly, 
the daily GDU value is calculated, based on a comparison of the average daily temperature and the entered minimum absolute temperature for crop growth. The daily 
average is also used to calculate whether each day is suitable for crop growth and 
optimal crop growth. When the daily average temperature is between the absolute 
maximum and the absolute minimum of the plant, the day is assigned to calculate the 
number of growing days. Analogously, it is determined whether the daily average is in 
the speciﬁed optimal thresholds for the plant. 

All these factors calculated for each day (HSU, GDU, growing day, optimal growing day) are then added up weekly. Weeks do not correspond to the calendar, but are 
calculated as seven day cycles from the ﬁrst day (the ﬁrst day of the year or another 
speciﬁed day - the beginning of the growing season). Weekly averages from all years, 
weekly accumulation of factors for each year, average accumulation are calculated. The 
annual sum and average of annual sum from the selected years are also calculated. Annual trends (linear regression) are also calculated for annual sums and week sums, and 
the change of these values for selected period is detected from trend. The calculation 
scheme can be seen in following ﬁgure.
![](https://github.com/JiriVales/agroclimatic-factors/blob/master/figures/4.png?raw=true)
## Input 
+ Copernicus ERA5-Land hourly data from 1979 to present, variable 2m temperature (NECDF ﬁles by years, selected area) 
+ Parameters of selected years: start year (integer), end year (integer). The algorithm calculates GDU, HSU, number of days with growing temperatures, number 
of days with optimal growing temperatures of each year between these years and 
average of these factors from all these years. 
+ Parameters of a selected period of the year, start date: start month (integer), 
start day (integer), end date: end month (integer), end day (integer). These 
factors can be calculated for the whole year, growing season, or other selected 
period. 
+ Parameters of temperature thresholds for crop. The absolute minimum (decimal 
number, degrees of Celsius), the optimum minimum (decimal number, degrees 
of Celsius), the optimum maximum (decimal number, degrees of Celsius), the 
absolute maximum (decimal number, degrees of Celsius) 
## Output 
Geojson and Shapeﬁle (more ﬁles) - points with attributes: 
+ The annual sum of GDU of each year (decimal number) 
+ The annual sum of HSU of each year (decimal number) 
+ The annual sum of days with growing temperatures of each year (decimal number) 
+ The annual sum of days with optimal growing temperatures of each year (decimal 
number) 
+ The average annual sum of GDU (decimal number) 
+ The average annual sum of HSU (decimal number) 
+ The average annual sum of days with growing temperatures (decimal number) 
+ The average annual sum of days with optimal growing temperatures (decimal 
number) 
+ The trend of the annual GDU 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, GDU units) 
+ The trend of the annual HSU 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, HSU units) 
+ The trend of the annual sum of days with growing temperatures 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, days) 
+ The trend of the annual sum of days with optimal growing temperatures 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, days) 
+ The accumulated GDU weekly of each year (decimal number) 
+ The accumulated HSU weekly of each year (decimal number) 
+ The accumulated sum of days with growing temperatures weekly of each year 
(decimal number) 
+ The accumulated sum of days with optimal growing temperatures weekly of each 
year (decimal number) 
+ The average accumulated GDU weekly (decimal number) 
+ The average accumulated HSU weekly (decimal number) 
+ The average accumulated sum of days with growing temperatures weekly (decimal 
number) 
+ The average accumulated sum of days with optimal growing temperatures weekly 
(decimal number) 
+ The weekly GDU of each year (decimal number) 
+ The weekly HSU of each year (decimal number) 
+ The weekly sum of days with growing temperatures of each year (decimal number) 
+ The weekly sum of days with optimal growing temperatures of each year (decimal 
number) 
+ The average weekly GDU (decimal number) 
+ The average weekly HSU (decimal number) 
+ The average weekly sum of days with growing temperatures (decimal number) 
+ The average weekly sum of days with optimal growing temperatures (decimal 
number) 
+ The trend of the GDU of each week 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, GDU units) 
+ The trend of the HSU of each week 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, HSU units) 
+ The trend of the sum of days with growing temperatures of each week 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, days) 
+ The trend of the sum of days with optimal growing temperatures of each week 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, days) 

# Algorithm of calculating amounts of precipitation during the year
Daily rainfall is obtained from hourly precipitation totals. Then weekly and monthly 
totals are calculated. While the monthly totals correspond to the months in the calendar, the weekly totals do not correspond to the calendar weeks, but they are seven-day 
cycles from the ﬁrst calculated day of the year. The start and end of the calculation 
can be the ﬁrst and last day of the year or other entered dates, such as seasonal dates.
 
Rainfall accumulated weekly is then calculated for each year a then there is also 
calculated average values of year accumulation. The accumulated values give information on the annual availability of water for crops. Average weekly rainfall is calculated 
from weekly values and is used to provide information on the likely amount of precipitation available during each week and the trend over the years. The algorithm 
also calculates the annual sums of precipitation, the average sum of the selected years, 
and the coeﬃcient of the linear trend of these values. The scheme of calculation is in 
following ﬁgure.
![](https://github.com/JiriVales/agroclimatic-factors/blob/master/figures/5.png?raw=true)
## Input 
+ Copernicus ERA5-Land hourly data from 1979 to present, variable Total precipitation (NECDF ﬁles by years, selected area) 
+ Parameters of selected years: start year (integer), end year (integer). The algorithm calculates precipitation of each year between these years and the average 
of rainfall from all these years. Average can be obtained in the case of 2 or more 
calculated years. 
+ Parameters of a selected period of the year, start date: start month (integer), 
start day (integer), end date: end month (integer), end day (integer). Rainfall 
can be calculated for the whole year, growing season, or other selected period. 
+ Parameter of units, oﬀered units: m, cm, mm 
## Output 
Geojson and Shapeﬁle (more ﬁles) - points with attributes: 
+ The annual sum of precipitation of each year (decimal number) 
+ The average annual sum of precipitation (decimal number) 
+ The trend of the annual rainfall 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, selected units) 
+ The accumulated rainfall weekly of each year (decimal number) 
+ The average accumulated rainfall weekly (decimal number) 
+ The weekly rainfall of each year (decimal number) 
+ The average weekly rainfall (decimal number) 
+ The trend of the rainfall of each week 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, selected units) 
+ The accumulated rainfall monthly of each year (decimal number) 
+ The average accumulated rainfall monthly (decimal number) 
+ The monthly rainfall of each year (decimal number) 
+ The average monthly rainfall (decimal number) 
+ The trend of the rainfall of each month 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, selected units) 

# Algorithm of calculating amounts of evapotranspiration during the year
The calculation is almost the same as the calculation of precipitation. Daily evapotranspiration is calculated from hourly evapotranspiration. Then weekly and monthly 
sums are calculated. Months correspond to months in the calendar, the weeks do not 
correspond to the calendar weeks, but they are seven-day cycles from the ﬁrst calculated day of the year. The start and end of the calculation can be the ﬁrst and last 
day of the year or other entered dates, eg seasonal dates. 

Evapotranspiration accumulated weekly is then calculated for each year a then 
there is also calculated average value of year accumulation. The accumulated values 
give information about the annual timing of the amount of transpired water. Average 
weekly evapotranspiration is calculated from weekly values and is used to provide information on the likely amount of evapotranspiration available during each week and 
the trend over the years. The algorithm also calculates the annual sum of evapotranspiration, the average of the selected years, and the coeﬃcient of the linear trend of 
these values. The scheme of calculation is in following ﬁgure.
![](https://github.com/JiriVales/agroclimatic-factors/blob/master/figures/6.png?raw=true)
## Input 
+ Copernicus ERA5-Land hourly data from 1979 to present, variable Evaporation 
(NECDF ﬁles by years, selected area)
+ Parameters of selected years: start year (integer), end year (integer). The algorithm calculates the evapotranspiration of each year between these years and the 
average of evapotranspiration from all these years. Average can be obtained in 
the case of 2 or more calculated years. 
+ Parameters of a selected period of the year, start date: start month (integer), 
start day (integer), end date: end month (integer), end day (integer). Evapotranspiration can be calculated for the whole year, growing season, or other selected 
period. 
+ Parameter of units, oﬀered units: m, cm, mm 
## Output 
Geojson and Shapeﬁle (more ﬁles) - points with attributes: 
+ The annual sum of evapotranspiration of each year (decimal number) 
+ The average annual sum of evapotranspiration (decimal number) 
+ The trend of the annual evapotranspiration 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, selected units) 
+ The accumulated evapotranspiration weekly of each year (decimal number) 
+ The average accumulated evapotranspiration weekly (decimal number) 
+ The weekly evapotranspiration of each year (decimal number) 
+ The average weekly evapotranspiration (decimal number) 
+ The trend of the evapotranspiration of each week 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, selected units) 
+ The accumulated evapotranspiration monthly of each year (decimal number) 
+ The average accumulated evapotranspiration monthly (decimal number) 
+ The monthly evapotranspiration of each year (decimal number) 
+ The average monthly evapotranspiration (decimal number) 
+ The trend of the evapotranspiration of each month 
+ + Linear regression coeﬃcient (decimal number) 
+ + Change for the whole period in the trend (decimal number, selected units) 


# Algorithm of calculating changes in water storage during the year
Hourly change in water storage is calculated from the formula: hourly precipitation + hourly evapotranspiration (values of evapotranspiration are with the minus sign) - 
hourly runoﬀ. The sum of all hours of the day is a daily change in storage. Then weekly 
and monthly sums are calculated. Months correspond to months in the calendar, the 
weeks do not correspond to the calendar weeks, but they are seven-day cycles from the 
ﬁrst calculated day of the year. The start and end of the calculation can be the ﬁrst 
and last day of the year or other entered dates, eg seasonal dates. 

Change in storage accumulated weekly is then calculated for each year a then 
there is also calculated average value of year accumulation. The accumulated values 
give information about changes in storage during the year. Average weekly changes in 
storage are calculated from weekly values and are used to provide information on the 
likely amount of changes in storage during each week and the trend over the years. The 
algorithm calculates the annual sum of changes in storage, the average of the selected 
years, and the coeﬃcient of the linear trend of these values. The scheme of calculation 
is in following ﬁgure. 

The algorithm also calculates precipitation, evapotranspiration, and runoﬀ information. The outputs are the same as the descriptive outputs of changes in storage 
(more information about precipitation and evapotranspiration in previous chapters).
![](https://github.com/JiriVales/agroclimatic-factors/blob/master/figures/7-8.png?raw=true)
## Input 
+ Copernicus ERA5-Land hourly data from 1979 to present, variables: 
+ Evaporation, Total precipitation, Runoﬀ (NECDF ﬁles by years, selected area)
+ Parameters of selected years: start year (integer), end year (integer). The algorithm calculates the changes in storage of each year between these years and the 
average of the change in storage from all these years. Average can be obtained 
in the case of 2 or more calculated years. 
+ Parameters of a selected period of the year, start date: start month (integer), 
start day (integer), end date: end month (integer), end day (integer). Change 
can be calculated for the whole year, growing season, or other selected period. 
+ Parameter of units, oﬀered units: m, cm, mm 
## Output 
Geojson and Shapeﬁle (more ﬁles) - points with attributes: 
+ The annual sums of changes in storage, precipitation, evapotranspiration, runoﬀ 
of each year (decimal numbers) 
+ The average annual sums of changes in storage, precipitation, evapotranspiration, 
runoﬀ (decimal numbers) 
+ The trend of the annual changes in storage, precipitation, evapotranspiration, 
runoﬀ 
+ + Linear regression coeﬃcient (decimal numbers) 
+ + Change for the whole period in the trend (decimal numbers, selected units) 
+ The accumulated changes in storage, precipitation, evapotranspiration, runoﬀ of 
each year (decimal numbers) 
+ The average accumulated changes in storage, precipitation, evapotranspiration, 
runoﬀ weekly (decimal numbers) 
+ The weekly changes in storage, precipitation, evapotranspiration, runoﬀ of each 
year (decimal numbers) 
+ The average weekly changes in storage, precipitation, evapotranspiration, runoﬀ 
(decimal numbers) 
+ The trend of the changes in storage, precipitation, evapotranspiration, runoﬀ of 
each week 
+ + Linear regression coeﬃcient (decimal numbers) 
+ + Change for the whole period in the trend (decimal numbers, selected units) 
+ The accumulated changes in storage, precipitation, evapotranspiration, runoﬀ 
monthly of each year (decimal numbers) 
+ The average accumulated changes in storage, precipitation, evapotranspiration, 
runoﬀ monthly (decimal numbers) 
+ The monthly changes in storage, precipitation, evapotranspiration, runoﬀ of each 
year (decimal numbers) 
+ The average monthly changes in storage, precipitation, evapotranspiration, runoﬀ 
(decimal numbers) 
+ The trend of the changes in storage, precipitation, evapotranspiration, runoﬀ of 
each month 
+ + Linear regression coeﬃcient (decimal numbers) 
+ + Change for the whole period in the trend (decimal numbers, selected units) 



