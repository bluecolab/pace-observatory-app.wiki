Welcome to the BlueColab_MobileDataViz wiki!

For general information about the project checkout our main [README.md](https://github.com/bluecolab/BlueColab_MobileDataViz?tab=readme-ov-file#about-the-project). The wiki is intended to give a technical overview of AquaWatch Mobile.

## Prerequisites + Getting Started + Running Locally
For getting started and testing locally please start with the README's:
- For the frontend: [README.md](../blob/main/aquawatch_mobile_app/README.md#Getting-Started)
- For the backend: [README.md](../blob/main/backend_py/README.md#Getting-Started)

## Technical Overview
```mermaid 
flowchart TD
    phone(AquaWatch Mobile App)
    shiny["shinyapps.io ('backend')"]
    bc_api[(Blue CoLab API)]
    usgs[(USGS/HRECOS)]
    openweather[(OepnWeather)]
    wordpress[WordPress]
    grafana[Grafana]

    phone<-- embedded -->shiny
    phone<-- embedded -->grafana
    
    shiny<-- api call -->bc_api
    shiny<-- api call -->usgs
    grafana<-- api call -->bc_api
    phone<-- embedded -->wordpress
    phone<-- api call -->openweather
```
*Figure 1*: Block Diagram, showing basic interfaces. Depicts all the services the AquaWatch Mobile App talks to. 
1. [Grafana](https://grafana.com/) - Service used to host the visualizations for *current* data. 
   1. The site is embedded in the app.
   2. API calls are made from Grafana.
   3. To change the look edit the grafana dashboard.  
2. OpenWeather - Service used to gather current Air Quality Index (AQI).
   1. API calls are made directly from the application
   2. To change the look, edit the corresponding file in [aquawatch_mobile_app](../blob/main/aquawatch_mobile_app).
3. Wordpress - Service to host various screens like the 'About Us' and 'Blue CoLab Blogs' are hosted in Blue CoLab's wordpress.
   1. The sites are embedded in the app.
   2. No API calls are made.
   3. To change the look, edit the following sites:
      1. https://bluecolab.pace.edu/about-us-2/
      2. https://bluecolab.blogs.pace.edu/blog-app/
   4. To edit the sites - please ask Professor Cronin for Wordpress Access.
4. [shinyapps.io](https://www.shinyapps.io/) - Service used to host the backend powering *historic data* visualizations. 
   1. The site is embedded in the app.
   2. API calls are made from the shintapp.io webapp. 
      1. Blue CoLab API - We make API calls to Alan to get information about Choate Pond. For API see here https://colabprod01.pace.edu/.
      2. USGS/HRECOS - API to gather water data for Hudson River locations. For API see https://github.com/DOI-USGS/dataretrieval-python. 
   3. To change the look edit [backend_py](../blob/main/backend_py)

## Diving Into Depths 
- Frontend
  - Overview
  - Code Documentation
  - Deployment
- Backend
  - Overview 
  - Code Documentation
  - Deployment

## List of Resources and Outside Documentation 
### Frontend
- [JavaScript Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript) - Our frontend language
- [Expo Docs](https://docs.expo.dev/) - Framework
- [Android Studio](https://developer.android.com/studio/intro) - App Dev for Android
- [Expo Go](https://expo.dev/go) - App Testing for Android/iOS
- [Google Play Console](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en&ref_topic=3450769&sjid=11159553453248047177-NA) - App Deployment for Android

### Backend
- [Python Docs](https://www.python.org/doc/) - Our backend language
- [Shiny](https://shiny.posit.co/py/docs/overview.html) + [ShinyWidgets](https://shiny.posit.co/py/docs/jupyter-widgets.html) - Helps with interactivity of backend
- [Shinyapps.io](https://docs.posit.co/shinyapps.io/guide/getting_started/#working-with-shiny-for-python) - Hosts backend
- [Plotly](https://plotly.com/python/) - Interactive graphs
- [Pandas](https://pandas.pydata.org/) - Data analysis

### APIs
- Blue CoLab API - we really need one..
- [USGS/HRECOS](https://github.com/DOI-USGS/dataretrieval-python)
- [OpenWeatherMap](https://openweathermap.org/api)