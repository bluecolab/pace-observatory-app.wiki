# Dependencies Documentations

## Adding New Dependencies
1. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd ./aquawatch_mobile_app/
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
   cd ./aquawatch_mobile_app/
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
   cd ./aquawatch_mobile_app/
   ```
2. To update expo run the following command:
    ```bash
    npx expo install expo@latest --fix
    ```

## Removing Dependencies
1. Verify you are not using the dependency. Note there are some expo dependencies that we d
2. Navigate in your terminal to the aquawatch_mobile_app directory:
   ```bash
   cd ./aquawatch_mobile_app/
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
   cd ./aquawatch_mobile_app/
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
