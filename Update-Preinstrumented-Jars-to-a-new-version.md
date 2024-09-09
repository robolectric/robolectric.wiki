## Preparation

1. Ensure you have imported the GPG signing keys, and you have signing and release credentials in your `~/.gradle/gradle.properties`:

    ```shell
    signing.keyId=B408DBD5
    signing.password=********
    signing.secretKeyRingFile=/home/_____/.gnupg/secring.gpg
    systemProp.sonatype-login=********
    systemProp.sonatype-password=********
    ```

    Note, if you do not have the `$HOME/.gnupg/secring.gpg` file, you may be running v2.1+ of GnuPG. If so, you will need to export it using:

    ```shell
    gpg --keyring secring.gpg --export-secret-keys > ~/.gnupg/secring.gpg
    ```

## Update

1. Update `PREINSTRUMENTED_VERSION` inside [`AndroidSdk.kt`](https://github.com/robolectric/robolectric/blob/master/buildSrc/src/main/java/AndroidSdk.kt) to the new version

1. Build the new jars and publish them to your local maven repository

    ```shell
    ./gradlew :preinstrumented:instrumentAll
    PUBLISH_PREINSTRUMENTED_JARS=true ./gradlew :preinstrumented:publishToMavenLocal
    ```

    Make sure that the new jars show up in the repository under `org/robolectric/android-all-instrumented`

1. Update [`DefaultSdkProvider.java`](https://github.com/robolectric/robolectric/blob/master/robolectric/src/main/java/org/robolectric/plugins/DefaultSdkProvider.java) to use the new preinstrumented jar version 
 
    ```java
    public class DefaultSdkProvider implements SdkProvider {

      private static final int RUNNING_JAVA_VERSION = Util.getJavaVersion();

      private static final int PREINSTRUMENTED_VERSION = 6;
    ```

1. Run tests locally to make sure tests pass

    ```shell
    ./gradlew :robolectric:test
    ```

1. Upload the jars to Maven staging

    ```shell
    PUBLISH_PREINSTRUMENTED_JARS=true ./gradlew :preinstrumented:publish
    ```

1. Log into [Sonatype](https://oss.sonatype.org/#stagingRepositories) and close the staging repository.

1. Use the staging repository URL to test the uploaded artifacts. Add this to the `repositories` section in [`settings.gradle.kts`](https://github.com/robolectric/robolectric/blob/master/settings.gradle.kts):

    ```kotlin
    maven(url "https://oss.sonatype.org/content/repositories/orgrobolectric-____")
    ```

1. Once you've confirmed that everything is ok, release the staging artifacts.

1. Wait for the new version to appear at [Maven Central](https://repo1.maven.org/maven2/org/robolectric/android-all-instrumented/)

1. Push the changes to `DefaultSdkProvider.java` and `AndroidSdk.kt` and verify tests pass