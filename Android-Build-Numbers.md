Inside `my-react-app/android/app/build.gradle` add the following near the top of the file:

```gradle
import groovy.json.JsonSlurper

// Get the version number from `app.json` in the project root
// (Note: this file will be executed as if it was in the `android` dir, not the `android/app` dir)
def getNpmVersion() {
    def inputFile = new File("../app.json")
    def packageJson = new JsonSlurper().parseText(inputFile.text)
    return packageJson["version"]
}

// Calculated from git commits to give sequential integers
def getGitVersion() {
    def process = "git rev-list master --first-parent --count".execute()
    return process.text.toInteger()
}
```

Then update the `android` object with the following:

```gradle
def userVer = getNpmVersion()
def googleVer = getGitVersion()

android {
    // ...
    defaultConfig {
        // ...
        versionCode googleVer
        versionName userVer

        ndk {
            // ...
        }
    }
    // ...
}
```

Taken from **[this Stack answer](https://stackoverflow.com/a/39026727/550109)**.