## Preparation
1. Ensure you have imported the gpg signing keys, and you have signing and release credentials in your `~/.gradle/gradle.properties`:

    ```sh
    signing.keyId=B408DBD5
    signing.password=********
    signing.secretKeyRingFile=/home/_____/.gnupg/secring.gpg
    systemProp.sonatype-login=********
    systemProp.sonatype-password=********
    ```
    Note, if you do not have `$HOME/.gnupg/secring.gpg` file, you may be running v2.1+ of GnuPG. If so you will need to export it using:

    ```shell
    gpg --keyring secring.gpg --export-secret-keys > ~/.gnupg/secring.gpg
    ```

1. Make sure all GitHub issues/pull requests [targeted at this release](https://github.com/robolectric/robolectric/milestones) are closed; close the release.
1. Update `androidx.test` dependencies to final versions (as appropriate).
1. Write up release notes on the GitHub [Releases page](https://github.com/robolectric/robolectric/releases). You probably want to be doing this as you go. You can find changes using this command:

    ```sh
    git log --no-merges robolectric-3.1.1..robolectric-3.1.2
    ```
1. Use `./gradlew checkForApiChanges` to find deprecation issues.
1. Make sure you have a green build on `master`!

## Release
1. If this is the first -beta of a release, create a release branch. This is not necessary for -alpha releases.

    ```sh
    git co -b robolectric-4.2.x
    ```
1. Update the version number. Edit `/gradle.properties` `thisVersion` to remove `-SNAPSHOT`. Version strings look like `4.2` or `4.2-alpha-1`.
1. Commit and tag the changes:

    ```sh
    versionNumber=___
    git commit -am "Bump version to $versionNumber."   
    git tag -a -m "Version $versionNumber" robolectric-$versionNumber
    git push && git push --tags
    ```
2. Assemble all of the release artifacts:

    ```sh
    ./gradlew clean assemble
    ```
1.  Run tests: `./gradlew test`. If you are seeing OOMs you may need to batch the tests:
    ```sh
    ./gradlew test -Drobolectric.enabledSdks=29,30
    ./gradlew test -Drobolectric.enabledSdks=26,27,28
    ./gradlew test -Drobolectric.enabledSdks=23,24,25
    ./gradlew test -Drobolectric.enabledSdks=19,21,22
    ./gradlew test -Drobolectric.enabledSdks=16,17,18
    ```
1. Upload the artifacts
    ```sh
    ./gradlew publish
    ```
1. Assemble and aggregate Javadocs. Currently the docs only function properly when built using JDK9 or JDK12+ (due to a bug related to links from the search box, https://bugs.openjdk.java.net/browse/JDK-8215291):
    ```sh
    PATH="/path/to/jdk9/bin:$PATH" ./gradlew clean aggregateDocs
    ```
    or
    ```sh
    PATH="/path/to/jdk14/bin:$PATH" ./gradlew clean aggregateDocs
    ```
1. Add updated javadoc and jsondoc to the `robolectric.github.io` repository:

    ```sh
    docRepo=../robolectric.github.io
    docVersion=__
    rm -rf $docRepo/javadoc/$docVersion $docRepo/assets/json-docs
    mv build/docs/javadoc $docRepo/javadoc/$docVersion
    mv build/docs/json $docRepo/assets/json-docs
    ```
1. Update the version number for the next release. Edit `/gradle.properties` `thisVersion` to bump the version number and reinstate the `-SNAPSHOT` suffix.
1. Commit the new development version number:

   ```sh
   git commit -am "Bump version to <next version number>-SNAPSHOT."
   ```
1. Log into [Sonatype](https://oss.sonatype.org/#stagingRepositories) and close the staging repository.
1. Use the staging repository URL to test the uploaded artifacts. Add this to Deckard's `repositories` section:

    ```
    maven {
        url "https://oss.sonatype.org/content/repositories/orgrobolectric-____"
    }
    ```
1. Once you've confirmed that everything is ok, release the staging artifacts.
1. Bump docs and related projects to point at the latest version:
    * Update [`README.md`](https://github.com/robolectric/robolectric/blob/master/README.md).
    * https://github.com/robolectric/robolectric.github.io/blob/master/_config.yml
    * https://github.com/robolectric/deckard/blob/master/build.gradle
1. Wait for the new version to appear at [Maven Central](https://repo1.maven.org/maven2/org/robolectric/robolectric/) and [JCenter](http://jcenter.bintray.com/org/robolectric/robolectric/).
1. Publish the GitHub release notes. Update the [mailing list](http://groups.google.com/group/robolectric) and [Twitter account](http://twitter.com/robolectric).
1. Sit back and enjoy a refreshing beverage.
