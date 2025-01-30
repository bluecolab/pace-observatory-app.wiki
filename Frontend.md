# Frontend

The following section dives into screens. Communicates what the app is supposed to do - not how to do it (i.e. functional requirements).

## Screen Overviews
``` 
AquaWatch Mobile App
└─[1] Tabs
       ├─ [2] Home Screen
       │        ├─ [3] Our Story
       │        ├─ [4] Animal Life
       │        ├─ [5] Weather
       │        ├─ [6] Blogs
       │        └─ [7] Attribution Page
       ├─ [8] Real Time Data (Grafana)
       └─ [9] Historic Data Hub (Shiny)
                  ├─ Choate Pond Water Quality Data
                  ├─ West Point Water Quality Data
                  ├─ Poughkeepsie Water Quality Data
                  └─ Yonkers Water Quality Data
```

The primary interface used by users is the AquaWatch Mobile app. The app is organized into subsections for (3) Our Story (4) Animal Life (5) Weather (6) Blogs (7) Attributions (8) Real Time Data (9) Historic Data Hub.

Within (8) 4 secondary interfaces via drop downs show different options on which water source to look at. 3 of these options are different points in the Hudson River while one of them looks at Choate Pond on the Pace University campus.


### [1] Tabs

<img height='500' src="./tabs.png">

[1] The main sections are accessed via the bottom tabs. The [2] Home Screen [8] Real Time Data and [9] Historic Data Hub.

### [2] Home

<img height='500' src="./home.gif">

The  Home Screen gives access to the follow screens:
```
[2] Home Screen
       ├─ [3] Our Story
       ├─ [4] Animal Life
       ├─ [5] Weather
       ├─ [6] Blogs
       └─ [7] Attribution Page
```

### [3] Our Story

<img height='500' src="./about_us.gif">

Provides the background info on Blue CoLab. It is a website that’s embedded into our app. The contents of which can be found here: https://bluecolab.pace.edu/about-us-2/. 

### [4] Animal Life

<img height='500' src="./wildlife.gif">

Displays what animal life will be doing at the time of year user views the page.

### [5] Weather

<img height='500' src="./weather.gif">

Live weather AQI.

### [6] Blogs

<img height='500' src="./blogs.gif">

Displays Blue CoLab blogs.  It is a website that’s embedded into our app. The contents of which can be found here: https://bluecolab.blogs.pace.edu/blog-app/

### [7] Attribution Page

<img height='500' src="./attrib.png">

Contains appropriate attributions to teams and APIs used. 

### [8] Real Time Data (Grafana)

<img height='500' src="./current.gif">

Realtime data via Grafana.

### [9] Historic Data Hub (Shiny)

<img height='500' src="./historic.gif">

Historic Data showing monthly water quality data summaries of the following locations:Historic Data 
 
[8] Data Hub (Shiny)
      ├─ Choate Pond Water 
      │     Quality Data
      ├─ West Point Water Quality 
      │     Data
      ├─ Poughkeepsie Water 
      │     Quality Data
      └─ Yonkers Water Quality 
             Data
 
[8] Data Hub (Shiny)
      ├─ Choate Pond Water 
      │     Quality Data
      ├─ West Point Water Quality 
      │     Data
      ├─ Poughkeepsie Water 
      │     Quality Data
      └─ Yonkers Water Quality 
             Data