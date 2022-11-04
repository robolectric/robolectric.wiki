1. Clone the robolectric repository: `git clone --recurse-submodules https://github.com/robolectric/robolectric`.
1. Check out the branch/commit that you want to run.
1. Run `sudo apt install cmake ninja` if you use Ubuntu or `brew install cmake ninja` if you use macOS to install build-tools used by Robolectric nativeruntime.
1. Run `./gradlew publishMavenJavaPublicationToMavenLocal` in the Robolectric root directory. It is also faster to run `SKIP_JAVADOC=true ./gradlew publishMavenJavaPublicationToMavenLocal`. _If nativeruntime building failed on macOS/Linux with error "missing JAVA_INCLUDE...", you can check [Building failed on macOS with M1 chipset ](https://github.com/robolectric/robolectric/issues/6965) for a workaround._
1. Add `mavenLocal()` to your project's root project build.gradle:
    ```gradle
    allprojects {
      repositories {
        mavenCentral()
        google()
        mavenLocal()
      }
    }
    ```
1. Update your project to use the SNAPSHOT version of Roblectric (4.10-SNAPSHOT at time of writing).
    ```gradle
    dependencies {
        ...
        testImplementation 'org.robolectric:robolectric:4.10-SNAPSHOT'
        ...
    }
    ```
1. Run your project's tests.

