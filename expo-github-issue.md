### Bug Report

**Summary**

When attempting to create a local Android development build for a fresh Expo project, the build fails due to a `minSdkVersion` mismatch within the `react-native-reanimated` dependency. The build process seems to ignore the `minSdkVersion` set in the project's Gradle files, consistently defaulting to `22` for the dependency check, even when it is explicitly set to `24`.

**Steps to Reproduce**

1.  Create a new Expo project.
2.  Install the development client:
    ```bash
    npx expo install expo-dev-client
    ```
3.  Generate the native Android project:
    ```bash
    npx expo prebuild --platform android
    ```
4.  Attempt to build and run the app:
    ```bash
    npx expo run:android
    ```

**Expected Behavior**

The Android app should build successfully and launch on the connected device or emulator.

**Actual Behavior**

The build fails with the following error, indicating that `react-native-reanimated` requires `minSdkVersion 24` but the build system is using `22`.

**Error Message**

```
FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':react-native-reanimated:configureCMakeDebug[arm64-v8a]'.
> [CXX1214] /path/to/project/node_modules/react-native-reanimated/android/CMakeLists.txt debug|arm64-v8a : User has minSdkVersion 22 but library was built for 24 [//ReactAndroid/hermestooling]

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights.
> Get more help at https://help.gradle.org.
```

**Additional Information**

- Attempts to manually set `minSdkVersion 24` in `android/app/build.gradle` and `android/gradle.properties` did not resolve the issue.
- Cleaning the Gradle cache (`./gradlew clean`) did not resolve the issue.
- Downgrading `react-native-reanimated` to `2.14.4` resulted in a different error: `Could not get unknown property 'minor' for project ':react-native-reanimated'`.
- Using `expo-build-properties` to set `android.minSdkVersion` to `24` in `app.json` and running `npx expo prebuild --clean` did not resolve the issue.
- The issue seems to stem from the configuration of the `react-native-reanimated` native dependency during the build process, which does not respect the project's `minSdkVersion`.
