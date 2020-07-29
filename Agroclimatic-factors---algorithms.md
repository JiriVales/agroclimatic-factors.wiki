Pieces of information from my master thesis (Agroclimatic Factors of Pilsen Region).

# Algorithm of calculating the frost-free period and the frost dates

The minimum daily temperatures are a necessary variable for determining frost 
dates. The daily minimum is determined to be the lowest value of the hourly tempera- 
tures each day. It is also possible to reduce the searching for the minimum temperature 
of the day calculation to the time around sunrise, as usually the lowest daytime tem- 
peratures are just after sunrise.[7] The algorithm also allows us to request more hours 
of frost per day to mark a day as the day of frost if we are only interested in more 
hours of frost daily (one hour of frost is negligible for us). We search for the days where 
the minimum is below 0°C. Subsequently the algorithm calculates the last freezing day 
of each year for the spring period and the ﬁrst freezing day for the autumn period. 
The spring period is set as a six-month period from the coldest month, the autumn 
period as 6 months before the coldest month. For the sake of simplicity, the coldest 
month is designated as January for the northern hemisphere and July for the southern 
hemisphere, which is the central month of the meteorologist winter season.[18][24] 
20 
The hemisphere is determined from latitude. The resulting last spring frost date 
and ﬁrst autumn frost date are calculated from the annual frost dates with a corre- 
sponding probability. The frost-free period is calculated as the period between the 
last and the ﬁrst frost date. Similarly, it is possible to calculate the dates for another 
temperature threshold (for example for moderate freeze -2°C). 
There are also occasional frosts in summer in some areas, therefore, by altering 
the input parameters, it is possible to calculate more ﬁrst/last days of frost in a row as 
the last/ﬁrst frost date. The last/ﬁrst frost date with deﬁned probability is calculated 
from all selected years using the normal distribution. Standard deviation and mean 
for the normal distribution is calculated from the frost dates of each year. Frost-free 
period with deﬁned probability is calculated as the diﬀerence between these last/ﬁrst 
frost dates. The scheme of the algorithm is in following ﬁgure

