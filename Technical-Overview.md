### Technical Overview
```mermaid 
flowchart TD
    phone(AquaWatch Mobile App)
    bc_api[(Blue CoLab API)]
    usgs[(USGS/HRECOS)]
    openweather[(OpenWeather)]
    wordpress[WordPress]
    
    phone<-- api call -->bc_api
    phone<-- api call -->usgs
    phone<-- embedded -->wordpress
    phone<-- api call -->openweather
```
*Figure 1*: Block Diagram, showing basic interfaces. Depicts all the services the AquaWatch Mobile App talks to. 

Outside of the app, we use three different services. Split into two different types (1) Data providers and (2) content provider(s).

Data providers:
1. ***Blue CoLab API*** - Used to fetch data for Choate Pond (from Ada specifically).
   1. API calls are made directly from the application.
   2. To change the look, edit the corresponding file in [aquawatch_mobile_app](../blob/main/aquawatch_mobile_app).

2. [*USGS Waterservices API*](https://waterservices.usgs.gov/docs/dv-service/daily-values-service-details/) - Used to fetch data for non-Choate Pond locations, including but not limited New York City, Piermont, West Point, Poughkeepsite, Albany, Choes, Gowanda, and Botanical Garden/Bronx River. 
   1. API calls are made directly from the application.
   2. To change the look, edit the corresponding file in [aquawatch_mobile_app](../blob/main/aquawatch_mobile_app).

3. *OpenWeather* - Service used to gather current Air Quality Index (AQI).
   1. API calls are made directly from the application
   2. To change the look, edit the corresponding file in [aquawatch_mobile_app](../blob/main/aquawatch_mobile_app).

Content provider:
1. *Wordpress* - Blue CoLab's wordpress is used to host the 'Blue CoLab Blogs' page.
   1. The site is embedded in the app.
   2. No API calls are made.
   3. To change the look, edit the following site:
      1. https://bluecolab.blogs.pace.edu/blog-app/
   4. To edit the sites - please ask Professor Cronin for Wordpress Access.
