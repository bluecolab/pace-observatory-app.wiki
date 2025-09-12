# Implemented Workarounds

One workarounds are implemented to fix issues. In the future once these packages are fixed we may be able to remove the patches.

1. Expo-Doctor may throw a `✖ Validate packages against React Native Directory package metadata` error for new dependencies. To add exceptions we[package.json](../blob/main/aquawatch_mobile_app/package.json). The packages are added to expo.doctor.reactNativeDirectoryCheck.exclude list. Add more as follows:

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
