# Swiss University Degrees (1980–2025)
Some SQL practice (joins, CTEs and window functions) using BFS data on the number of degrees awarded at Swiss universities in the years 1980 to 2025.

## Questions and findings
1. How many master's degrees were awarded at each university in the period 2020-2025? 

![Bar chart showing the number of MSc degrees earned at each university (2020-2025)](plots/Q1.png)

The most were awarded at ETH Zurich with 16068 degrees and the least at the Theological University Chur with 5 degrees. On average, 6571 degrees were awarded per university.

2. What is the change in the number of doctoral degrees awarded between consecutive years at ETH Zurich?
   
On average, there is an increase of 3.68% between consecutive years with a standard deviation of 11.00%. The biggest relative drop of 22.39% occurs between 2012 and 2013. This is followed by the biggest relative increase of 32.82% between 2013 and 2014. We did the same computation but comparing the averages of consecutive 5 year periods. In this case, all changes are positive with an average increase of 16.85% and a standard deviation of 10.80%. The biggest increase of 33.95% occurs between the periods 1985-1989 and 1990-1994.

![Bar chart showing how the number of doctoral degrees awarded changes between consecutive five year periods  (ETH Zurich)](plots/Q2_avg.png)

3. Which three universities have the highest percentage of bachelor's degrees earned in the humanities and social sciences between 2015 and 2025?

The top three are the Theological University Chur (100%), the University of Geneva (53.13%) and the University of Fribourg (48.78%). The Theological University Chur specializes in theology, whereas the other two universities offer degrees in a variety of fields.

4. What is the share of degrees awarded to each sex at every university in 2025?

![Bar chart showing the share of degrees earned by each sex for every university (2025)](plots/Q4.png)

The biggest gap exists at the Swiss Distance Learning University where 70.96% were awarded to females. A close second is EPF Lausanne where 70.03% were awarded to males. On average across all universities 44.87% of degrees were awarded to males.

## Limitations

If a count of a query returned NULL for a university, we excluded that university from the analysis. It could mean that the university awarded no degrees under the selected restrictions or that the dataset contains no data for it.

## Data
Source: Federal Statistical Office (BFS), https://statistik.admin.ch/de/asset/36668692

