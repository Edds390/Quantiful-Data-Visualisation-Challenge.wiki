## Line Graph
![](https://github.com/Edds390/Quantiful-Data-Visualisation-Challenge/blob/master/images/line.png)
After examining the data, the multi-series line graph immediately sprang to mind. It was apparent that the data was multi-series time-series data, thus a line graph was most appropriate to capture potential changes in trends,  seasonality, or cycles that the data may exhibit (regardless of the small time-frame of the given data). Composing the series on the same graph allows for those time-series properties to be compared between multiple different products.

## Stacked Area Graph
![](https://github.com/Edds390/Quantiful-Data-Visualisation-Challenge/blob/master/images/area.png)
Although the proportion of the sales by product can be technically discerned from the line graph, it is much more apparent in a stacked area graph. Additionally, the total sales can be read directly off of the stacked area graph, allowing it to be a more holistic summary of the overall data. The stacked area chart also scales better as the number of different products increases - when composed on a single graph, the graph will suffer from too much clutter. The stacking of the stacked area graph will mitigate this cluttering.

It was decided that a switch component would be used to allow the user to switch between the line and stacked area graphs. The reason being is that one need not directly compare the two graphs, so a side-by-side layout is inefficient (relative to screen real estate) and ineffective. I justify the existence of both by claiming that the line graph is superior when examining a single series, whereas the stacked area graph is superior in examining the overall series.

## Bar Graph
![](https://github.com/Edds390/Quantiful-Data-Visualisation-Challenge/blob/master/images/bar.png)
Through focusing on the different days of the week, the bar graph offers an entirely different perspective on the data compared to the first two plots. It's possible that a company may wish to explore which days they typically perform the best (or worst) in sales, then explore correlates to those days to maximize sales. It was also a neat excuse to explore other parts of Rechart.