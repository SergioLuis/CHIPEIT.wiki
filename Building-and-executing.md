## Building

To build a whole module and its dependencies, go to src/name-of-the-module from the project root. Run the script called gradlew (whose name stands for 'Gradle Wrapper') with the name of the task ('**build**') as argument:

* On UNIX-like systems like Linux or macOS, use `./gradlew build`, where 'gradlew' is a Bash script.
* On Windows systems use `gradlew.bat build`, where 'gradlew.bat' is a DOS-like batch file.

For example, to build the Android app on a Linux machine you can use:

```
cd path-to-the-project-root # Replace this appropriately.
cd src/android
./gradlew build
```

Note how this will run the tests of the modules in the process.

The Android module will output APK files on src/android/app/build/outputs/apk/build-configuration, where 'build-configuration' is astonishingly the name of the build configuration (currently it can be 'debug' or 'release').

## Executing
