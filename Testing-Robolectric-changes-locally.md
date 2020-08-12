1) Clone the robolectric repository (e.g. `git clone https://github.com/robolectric/robolectric` or a fork).
2) Run `./gradlew install` in the Robolectric root directory. It is also faster to run `SKIP_JAVADOC=true ./gradlew install`.
4) Add mavenLocal() to your project's root project build.gradle:

```gradle
allprojects {
    repositories {
        mavenCentral()
        google()
        jcenter()
	mavenLocal()
    }
}
```

5) Update your project to use the SNAPSHOT version of Roblectric (4.4-SNAPSHOT at time of writing).

```gradle
dependencies {
    ...
    testImplementation 'org.robolectric:robolectric:4.4-SNAPSHOT'
    ...
}
```

6) Run your project's tests

