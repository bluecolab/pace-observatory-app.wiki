# Building and Deploying App - Android
Building (preparation for deployment) is handled by [GitHub Actions](https://docs.github.com/en/actions).

Deployment (releasing the app) is a manual process.

## Requirements
- Google Developer Account
  - Additional Requirements (beyond the usual like name, email):
    - Privacy Policy (https://bluecolab.github.io/BlueColab_MobileDataViz/, edit the policy [here](../blob/main/website/index.html))
    - Website (okaykenji.github.io)
    - Feedback Form (https://docs.google.com/forms/d/1EiEnmUMdi-9sctza0u7vyeFb72yeLmUnjuCL5ABabn0/edit)
- Expo Developer Account 
- Keys
  - [Expo Personal Access Token](https://expo.dev/settings/access-tokens) with the name `EXPO_TOKEN`. To add tokens to the repo see [here](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions#creating-secrets-for-a-repository).
  - To create your Personal Access Token see here: https://expo.dev/settings/access-tokens.

## Deploying to Android
1. Test locally
2. Open a PR that has frontend changes. Must be in aquawatch_mobile_app directory.
3. Merge the PR into main.
4. Merge main into the brach `app-build-branch`
5. A GitHub workflow should be triggred. 
6. Login into Blue CoLab's Expo account.
7. Navigate to most recent build (it will be there, but may still be building).
8. Download the app bundle build once complete. Should be `.aab` file.
9. Play Console: Create a new release, upload the new bundle for it, create a release notes. Submit it for review by Google Play. 

## Manual Deployment
One time steps:
1. In a command line enter: `npm install -g eas-cli`
2. In a command line enter: `eas login` and login.

Deployment (Android):
1. Update version code in app.json
2. Open terminal in directory of app.
3. In a command line enter: `eas build --platform android`. 

> [!IMPORTANT]
> In general build times should take about 10 minutes. The queue time varies, late nights queues are much shorter. 

4. Navigate to the link given in the command prompt. Wait for the build to finish.
5. Download the app bundle build once complete. Should be `.aab` file.
6. Play Console: Create a new release, upload the new bundle for it, create a release notes. Submit it for review by Google Play. 

More help:
- https://docs.expo.dev/build/setup/
- https://docs.expo.dev/build-reference/apk/
- https://www.youtube.com/watch?v=oBWBDaqNuws

