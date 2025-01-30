# Backend (shinyapps.io)

The following section dives into backend screens. Communicates what the app is supposed to do - not how to do it (i.e. functional requirements).

```
 Data Visualization Interactive UI (Water)
 ├─ [1]  Interactable Graph
 ├─ [2]  Monthly Summaries and WQI
 └─ [3]  Interface
        ├─ Water Parameters Dropdown
        ├─ Location 1 Location Dropdown (required)
        ├─ Location 1 Year Dropdown (required)
        ├─ Location 1 Month Dropdown (required) 
        ├─ Location 2 Location Dropdown (optional)
        ├─ Location 2 Year Dropdown (optional)
        └─ Location 2 Month Dropdown (optional)
```
The above gives the general requirements of the interface of our data visualizations. 

### Data Viz

<img height='500' src="./screen.png">

The data viz should show the following noted on the right. The graph shows the daily min, max, and average of the day’s data in that month. 

*title* - title 

*description of data *- Display what data is being displayed 

*the actual data* - whether it be for two months/location or one month, display the data as a line graph

*ribbons* - ribbons indicate the min and max, i.e. the range of the parameter for a particular day. The line is the average. 

*x/y-axis labels* - indicate units and dates 

~~error points - indicate if data is out of range~~

### WQI

<img height='500' src="./wqi.png">

Shows the summary of the month’s data overall WQI.

### Interface

<img height='500' src="./select.png">

Interface to control the above displays. 

One dropdown for the parameter chosen. 

Location #1 - Drop down for the location #1, where, what year, what month. 

Location #2 - Drop down for the location #2, where, what year, what month. 
