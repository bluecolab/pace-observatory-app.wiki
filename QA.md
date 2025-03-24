# Questions and Answers

Questions about life? The guy who is writing this can't answer. Technical ones? Let's talk!

### What is a the tech stack?
The tech stack is list of all the languages, frameworks, UI components etc. we use.

### What is a library?
Libraries are pre-written code that helps you create apps. In this case the main library we use for this app is React. 

#### React
React is the library used to help create the interactive and responsive UIs. It splits the App into components (parts) and if data changes or user interacts it is able to efficiently update them. For the app we m

### What is a framework?
A framework provides additional tools, APIs, and libraries to make development easier.

#### React Native 
React Native builds on top of React. Instead of making components browser based, it instead converts them to components that are native to your phone. By itself it's still bare bones.

#### Expo
Expo builds on top of React Native and handles all of the setup and configuration normally required. It also provides the ability to get camera or location in a much easier fashion. 

It also provides helpful tools lke the Expo Go app or Expo EAS services which help make development easier.

### What is Visualizations?
We need visualizations for the graphically displaying water data.

#### Victory
Victory (Victory-Native) is used to create the line and gauge chart.   

### Styling
Styling helps control how the app looks, make it visually appealing.

#### Tailwind + Nativewind
Tailwind is a way of creating inline styling. Helps condense the amount of CSS you would need to write. Nativewind is the version of Tailwind built for React Native apps.

### What is a bundler?
A bundler is used during the build process. It combines all the JavaScript, assets, and dependencies into one big file.

#### Metro 
Metro is a bundler that was built for React Native apps. Some configuration, such as those for Nativewind can be found on metro.config.js.

### Compiler
A compiler converts any newer JavaScript syntax into JavaScript that's supported by React Native. 

#### Babel
Babel is the compiler used for React Native/Expo apps. Some configurations, such as plugins may be specified here.

### Linting
Linting is a form of static code analysis, checking the code for potential errors without actually running it.

#### ESLint
We use ESLint as our linter for the project. Generally make sure there are no errors. Warning are not ideal but can be kept.

To run a test:
1. Cd into directoy
```bash
cd ./aquawatch_mobile_app
```
2. Run the lint command:
```bash
npm run lint
```



-- add links here too
-- espically to expo docs
