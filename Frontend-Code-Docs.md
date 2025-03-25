# Frontend Code Documentations

Questions? Read the [QA](./QA) side by side and it may answer your questions.

## Tech Stack
-   <abbr title="test">Languages</abbr>
    -   [JavaScript](https://www.typescriptlang.org/)
-   Library
    -   [React](https://react.dev)
-   Framework + UI Components
    -   [React Native](https://reactnative.dev/)
    -   [Expo](https://expo.dev/)
-   Visualizations
    -   [Victory](https://commerce.nearform.com/open-source/victory-native/)
-   Styling 
    -   [Tailwind](https://tailwindcss.com/docs/installation/using-vite) + [Nativewind](https://www.nativewind.dev/)
-   Bundler
    -   [Metro](https://metrobundler.dev/)
-   Compiler
    -   [Babel](https://babeljs.io/)   
-   Build
    -   [Expo EAS](https://expo.dev/eas)
-   Linting
    -   [ESLint](https://eslint.org/)

## Software Requirements
1. React/React Native (18.3.1, 0.76.6, Metra Open Source) - Serves as our front end alongside other packages.

2. Expo (52.0.28, 650 Industries, Inc.) - Required as of now to display applications on phones.

3. moment (^2.29.4, JS Foundation) - Used to parse and format dates. 

4. axios (1.6.2) - API Requests

5. node.js/node - Used to manage all packages. 

These are the general software packages to focus on - others may be included through dependencies. The full list is seen in package.json file.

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
- title - tile
- buttonText - Text of button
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
### Updating Dependencies
- See here: https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/. Remember to run `npx expo install --fix`.
- They'll most likely poste updates here: https://expo.dev/blog/
