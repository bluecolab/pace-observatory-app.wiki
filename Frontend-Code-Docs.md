# Frontend Code Documentations

## Tech Stack
The tech stack is list of all the languages, frameworks, UI components etc. we use. Hover the &#9432; to learn more.

-   Languages
    -   [JavaScript](https://www.typescriptlang.org/)
-   Library <abbr title="Libraries are pre-written code that helps you create apps. In this case the main library we use for this app is React. ">&#9432;</abbr>
    -   [React](https://react.dev) <abbr title="React is the library used to help create the interactive and responsive UIs. It splits the App into components (parts) and if data changes or user interacts it is able to efficiently update them.">&#9432;</abbr>
-   Framework + UI Components <abbr title="A framework provides additional tools, APIs, and libraries to make development easier.">&#9432;</abbr>
    -   [React Native](https://reactnative.dev/) <abbr title="React Native builds on top of React. Instead of making components browser based, it instead converts them to components that are native to your phone. By itself it's still bare bones.
">&#9432;</abbr>
    -   [Expo](https://expo.dev/) <abbr title="Expo builds on top of React Native and handles all of the setup and configuration normally required. It also provides the ability to get camera or location in a much easier fashion.It also provides helpful tools lke the Expo Go app or Expo EAS services which help make development easier.">&#9432;</abbr>
-   Visualizations <abbr title="We need visualizations for the graphically displaying water data.
">&#9432;</abbr>
    -   [Victory](https://commerce.nearform.com/open-source/victory-native/) <abbr title="Victory (Victory-Native) is used to create the line and gauge chart.   
">&#9432;</abbr>
-   Styling <abbr title="Styling helps control how the app looks, make it visually appealing.
">&#9432;</abbr>
    -   [Tailwind](https://tailwindcss.com/docs/installation/using-vite) + [Nativewind](https://www.nativewind.dev/) <abbr title="Tailwind is a way of creating inline styling. Helps condense the amount of CSS you would need to write. Nativewind is the version of Tailwind built for React Native apps.">&#9432;</abbr>
-   Bundler <abbr title="A bundler is used during the build process. It combines all the JavaScript, assets, and dependencies into one big file.">&#9432;</abbr>
    -   [Metro](https://metrobundler.dev/) <abbr title="Metro is a bundler that was built for React Native apps. Some configuration, such as those for Nativewind can be found on metro.config.js.">&#9432;</abbr>
-   Compiler <abbr title="A compiler converts any newer JavaScript syntax into JavaScript that's supported by React Native. 
">&#9432;</abbr>
    -   [Babel](https://babeljs.io/) <abbr title="Babel is the compiler used for React Native/Expo apps. Some configurations, such as plugins may be specified here.
">&#9432;</abbr>
-   Build <abbr title="Converts JavaScript to code runnable by device.">&#9432;</abbr>
    -   [Expo EAS](https://expo.dev/eas) <abbr title="Expo provides a free service to build apps.">&#9432;</abbr>
-   Linting <abbr title="Linting is a form of static code analysis, checking the code for potential errors without actually running it.">&#9432;</abbr>
    -   [ESLint](https://eslint.org/) <abbr title="We use ESLint as our linter for the project. Generally make sure there are no errors. Warning are not ideal but can be kept.">&#9432;</abbr>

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



To run a test:
1. Cd into directoy
```bash
cd ./aquawatch_mobile_app
```
2. Run the lint command:
```bash
npm run lint
```
