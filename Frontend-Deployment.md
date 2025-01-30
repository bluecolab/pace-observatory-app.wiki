# Deploying Frontend
Deployment will handled by [GitHub Actions](https://docs.github.com/en/actions).

## Requirements
- Google Developer Account
  - Additional Requirements (beyond the usual like name, email):
    - Privacy Policy (https://www.freeprivacypolicy.com/live/a7416cc6-daa2-4fef-a9a5-354fd6490016)
    - Website (okaykenji.github.io)
    - Feedback Form (https://docs.google.com/forms/d/1EiEnmUMdi-9sctza0u7vyeFb72yeLmUnjuCL5ABabn0/edit)
- Expo Developer Account 


## Deploying to Android
TBD

## Deploying to iOS
TBD

## Manual Deployment
One time steps:
1. In a command line enter: `npm install -g eas-cli`
2. In a command line enter: `eas login and login. `

Deployment (Android):
1. Update version code in app.json
2. Open terminal in directory of app.
3. In a command line enter: `eas build -p android -profile production. `. 

> [!IMPORTANT]
> In general build times should take about 10 minutes. The queue time varies, late nights queues are much shorter. 

4. Navigate to the link given in the command prompt. Wait for the build to finish.
5. Download the app bundle build once complete. Should be `.aab` file.
6. Play Console: Create a new release, upload the new bundle for it, create a release notes. Submit it for review by Google Play. 

More help:
- https://docs.expo.dev/build/setup/
- https://docs.expo.dev/build-reference/apk/
- https://www.youtube.com/watch?v=oBWBDaqNuws

