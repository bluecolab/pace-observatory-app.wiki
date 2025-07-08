
## Custom Components and Files
### Files
| File | Purpose |
| ----- | ------- |
| style.js | Global stylesheet for whole app. | 
| styleCard.js | Stylesheet for gradient card. | 
| package.json | Node/NPM Config file | 
| eas.json | EAS config file |
| app.json | Expo Config file | 
| App.js | Entry file - where the app starts | 
| ./screens/ | Folder containing all the screens | 

The following files are unused: `WelcomeScreen.js`, `DataPough/WP/Yonk.js`, and `DataHub.js`.

### Custom Components
**GradientCard** - a better looking [Card](https://reactnativeelements.com/docs/components/card).
GradientCard Params:
- imageSource - source of image
- title - title
- buttonText - text of button
- onButtonPress - event to do when button clicked
- gradientColors - array of two values to form gradient
GradientCard Sample:
```tsx
<GradientCard
        imageSource={require("../../assets/homescreen/PXL_20221014_204618892.png")} // image soruce als idendify URl all u gotta do is "http//something.com" for local images use {require("./something")}
        title="This app is brought to you by Blue CoLab, a program committed to the principle that the human right to clean water requires the right-to-know that water is clean." // Pretty much the text
        buttonText="Learn more..."
        onButtonPress={handleStoryScreenPress}
        gradientColors={['#ffdde1', '#ee9ca7']}
/>
```

**CustomWebView** - a better functioning webview. Wraps the [WebView](https://docs.expo.dev/versions/latest/sdk/webview/) components such that it only allows embedding of aquawatchmobile.shinyapps.io/* and \*.pace.edu/\* sites. If a link takes them to another site, a browser window will open.
CustomWebView Params:
- irl
CustomWebView Sample:
```tsx
<CustomWebView uri="https://bluecolab.blogs.pace.edu/blog-app/" />
```