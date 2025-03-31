# Dependencies Documentations

## Tech Stack
The tech stack is list of all the languages, frameworks, UI components etc. we use. Hover the &#9432; to learn more. The specific versions of each software (if needed) are listed in the package.json.    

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
-   API Requests 
    -   [Axios](https://axios-http.com/) <abbr title="Axios is a library used to make the API requests.">&#9432;</abbr>
-   Date Handler <abbr title="We use third-party libraries as the built in Date object has quirks and limitations.">&#9432;</abbr>
    -   [Luxon](https://moment.github.io/luxon/#/) <abbr title="Luxon is our way of managing time.">&#9432;</abbr>
-   Local Previewing
    -   [Expo CLI](https://docs.expo.dev/more/expo-cli/) <abbr title="Expo provides many tools to help with testing and previewing.">&#9432;</abbr>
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

## Adding New Dependencies
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd /BlueColab_MobileDataViz/aquawatch_mobile_app/
   ```
2. To install dependencies run the following command:
    ```bash
    npx expo install <package-name>
    ```

> [!NOTE]
> Using `npx expo install <package-name>` is preferable over `npm install <package-name>` because it ensures compatible versions of packages are installed.

## Updating Dependencies
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd /BlueColab_MobileDataViz/aquawatch_mobile_app/
   ```
2. To update dependencies run the following command:
    ```bash
    npx expo install --fix
    ```
3. Alternatively individual packages can be updated via:
     ```bash
    npx expo install <package-name>
    ```

## Major Updates to Dependencies
At times Expo made have major version updates. In that case:
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd /BlueColab_MobileDataViz/aquawatch_mobile_app/
   ```
2. To update expo run the following command:
    ```bash
    npx expo install expo@latest --fix
    ```

## Removing Dependencies
1. Verify you are not using the dependency. Note there are some expo dependencies that we d
2. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd /BlueColab_MobileDataViz/aquawatch_mobile_app/
   ```
2. To update expo run the following command:
    ```bash
    npm uninstall <package-name>
    ```

## Fixing Weird Dependencies Issues
Just getting funky errors with dependencies, you expect it to work but doesn't?
Try step 4 first. If that doesn't work follow 1-4. 
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd /BlueColab_MobileDataViz/aquawatch_mobile_app/
   ```
2.  Remove the node_modules directory. Do it manually or via the command line:
    ```bash
    rm -rf node_modules
    ```
3. Reinstall dependencies:
   ```bash
   npm install
   ```
4. Clear the bundler cache, and start:
   ```bash
   npx expo start -c
   ```
