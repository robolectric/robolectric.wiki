1. Write a blog post detailing changes, like [this one](http://robolectric.blogspot.com/2016/07/robolectric-312-is-released.html). You can find changes using this command:

    ```
    git log --no-merges robolectric-3.1.1..robolectric-3.1.2
    ```
1. Update the version number. Edit `/build.gradle` `version` to remove `-SNAPSHOT`.
1. Update `README.md`.
1. Commit and tag the changes:

    ```
    versionNumber=___
    git commit -am "Bump version to $versionNumber."   
    git tag -a -m "Version $versionNumber" robolectric-$versionNumber
    git push --tags
    ```
1. Ensure you have imported the gpg signing keys, and you have signing and release credentials in your `~/.gradle/gradle.properties`:

    ```
    signing.keyId=B408DBD5
    signing.password=********
    signing.secretKeyRingFile=/home/_____/.gnupg/secring.gpg
    systemProp.sonatype-login=********
    systemProp.sonatype-password=********
    ```

1. Perform the actual release build:

    ```
    ./gradlew clean test upload
    ```
1. Update the version number for the next release. Edit `/build.gradle` `version` to bump the version number and reinstate the `-SNAPSHOT` suffix.
1. Commit the new development version number:

   ```
   git commit -am "Bump version to `expr $versionNumber + 1`-SNAPSHOT."
   ```
1. Log into [Sonatype](https://oss.sonatype.org/#stagingRepositories) and close the staging repository.
1. Use the staging repository URL to test the uploaded artifacts.
1. Once you've confirmed that everything is ok, release the staging artifacts.
1. Download the released Javadocs and check them into the `robolectric.github.io` repository.
1. Bump docs and related projects to point at the latest version:
    * https://github.com/robolectric/robolectric.github.io/blob/source/source/getting-started.md
    * https://github.com/robolectric/deckard/blob/master/build.gradle
1. Wait for the new version to appear at (Maven Central)[https://repo1.maven.org/maven2/org/robolectric/robolectric/].
1. Update the [mailing list](http://groups.google.com/group/robolectric), [Twitter account](http://twitter.com/robolectric), and publish the blog post.
1. Sit back and have a beer.
