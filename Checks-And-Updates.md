# Checks and Updates
When a PR is opened, several checks run to check the quality of the code:

<img  alt="image" src="https://github.com/user-attachments/assets/e7469a08-e784-4820-987d-201efe411e4e" />

## YAML File
**See**: https://github.com/bluecolab/BlueColab_MobileDataViz/blob/main/.github/workflows/check_build.yml


## Checks
### pr-branch-check
**Purpose**: The `app-build-branch` should never be merged into `main`. The check verifies that the name of the branch isn't `app-build-branch`.

**Local testing**: None

**Resolution**: Please close the PR.

### setup
**Purpose**: Installs dependencies needed for later checks. It does validate to make sure all packages are compatible with each other.

**Local testing**: Run the follow command in the `aquawatch_mobile_app` directory:
```
npm install
``` 

**Resolution**: Please look into the error logs. The most common error is likely when package versions conflict. There is no one solution but experiment with using different versions of the packages. From time to time npm does have errors on their end, check their [status site](https://status.npmjs.org/).






## Spell checks
Learn more: [CSpell](https://cspell.org/about)

Purpose: Check for spelling mistakes.

### Installing check
To install run:
```bash
npm install -g cspell
```

### Running check
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd ./aquawatch_mobile_app/
   ```
2. To run the spell check:
    ```bash
    npx cspell .
    ```
    
### Exceptions
If you are getting false positives, modify [.cspell.json](../blob/main/aquawatch_mobile_app/.cspell.json) in aquawatch_mobile_app directory and add the exception to the ignoreWords list.

## Expo Doctor
Learn more: [Expo Doctor](https://docs.expo.dev/develop/tools/#expo-doctor)

Purpose: This command performs checks and analyzes the project's codebase for common issues in app config and package.json files, dependency compatibility, configuration files, and the overall health of the project.

### Installing check
None, it should already be installed assuming the previous setup functions have been completed.

### Running check
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd ./aquawatch_mobile_app/
   ```
2. To run the spell check:
    ```bash
    npx expo-doctor
    ```

### Fixes
Please follow the instructions given by expo-doctor.

### Exceptions
Most often `✖ Validate packages against React Native Directory package metadata` check may throw errors for new dependencies. To add exceptions modify [package.json](../blob/main/aquawatch_mobile_app/package.json). Add the package to expo.doctor.reactNativeDirectoryCheck.exclude list.
```json
"expo": {
    "doctor": {
      "reactNativeDirectoryCheck": {
        "exclude": [
          "react-native-element-dropdown",
          "moment",
          "react-native-orientation-locker",
          "moment",
          "react-native-navigation-bar",
          "react-navigation",
          "react-navigation-stack",
          "tailwindcss",
          "luxon",
          ...more packages here..
        ]
      }
    }
  },
```

## Package Auditing
Learn more: [npm audit](https://docs.npmjs.com/cli/v10/commands/npm-audit)

Purpose: The audit command checks the dependencies in the project and looks for report of known vulnerabilities. If any vulnerabilities are found, it will give instructions on how to fix.

### Running check
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd ./aquawatch_mobile_app/
   ```
2. To run the audit:
    ```bash
    npm audit
    ```
### Fixes
Please follow the instructions given by the audit. Usually it will be:
```
npm audit fix
```

### Exceptions
Generally speaking it looks nice to not have any vulnerabilities. That said npm audit has its flaws. Just because it is a vulnerability it does not mean we use that code in our project. Read more: [overreacted](https://overreacted.io/npm-audit-broken-by-design/) and it's [discussion](https://www.reddit.com/r/javascript/comments/ofjqwz/npm_audit_broken_by_design/).

## Linting (static code analysis)
Learn more: [eslint](https://eslint.org/)

Purpose: eslint performs [static code analysis](https://en.wikipedia.org/wiki/Static_program_analysis) for mistakes that could break the program.

### Installing check
None, it should already be installed assuming the previous setup functions have been completed.

### Running check
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd ./aquawatch_mobile_app/
   ```
2. To run the spell check:
    ```bash
    npm run lint
    ```

### Fixes
Look at issues and Google fixes.

### Exceptions
The config files is found at [.eslintrc.js](../blob/main/aquawatch_mobile_app/.eslintrc.js) in aquawatch_mobile_app directory.

## Other notes
The above checks will run when someone opens a pull request on the main branch. Check the logs to see if the tests pass. The only check currently that will cause a failure is the cspell. All others will show warnings but not errors.
