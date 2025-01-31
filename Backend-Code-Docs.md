# Backend Code Documentations

## Tech Stack
-   Languages
    -   [Python 🔗](https://www.python.org/)
-   UI Components
    -   [Shiny 🔗](https://shiny.posit.co/py/)
-   Deploy
    -   [Shiny Apps IO 🔗](https://www.shinyapps.io/)


## Software Requirements
1. Python (3.11.* only) - Language used for the shiny app. Shiny does not yet support Python 3.12.
2. shiny (0.8.1, Winston Chang) - Tool to create interactive web interface for accessing data visualizations. This is where the drop downs come from. 
3. shinywidgets (0.3.1, Carson Sievert) -  Extends Shiny with custom input widgets.
4. plotly (5.20.0, Chris P) - Enables interactive plots and charts.
5. pandas (2.2.1) - Data analysis for Python.
6. dataretrieval (1.0.6) - Library used to access USGS water data.
7. rsconnect_python (1.22.0) - Package used to interact with and deploy to Posit Connect (shinyapps.io).

## Custom Components and Files
| File | Purpose |
| ----- | ------- |
| requirements.txt | Required packages and their versions |
| loader.css | Temporary solution until spinner is added | 
| app.py | Entry file for webapp | 

The rest are as the names suggest.

### Updating Dependencies
- Run `pip install <package_name> -U` for each package listed in the `requirements.txt`.
  - Take a look at the new package version installed and update the `requirements.txt` with the new version.
  - See here for more info: https://stackoverflow.com/a/47071257
- They'll most likely poste updates here: https://github.com/posit-dev/py-shiny/releases
  - Other libraries may update as well but this is the main one to keep track of.
