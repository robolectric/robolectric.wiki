## Preparation
1. In order to sign release artifacts, you will need to have access to the Robolectric GPG key. Ask a Robolectric maintainer for the Robolectric key. Once you have it, run:
    ```shell
    gpg --import robolectric.asc
    ```

    This will prompt you for the key password (ask an existing Robolectric maintainer what this is).

1. Gradle artifact signing requires the legacy `secring.gpg` file, which is not generated any more when running v2.1+ of GnuPG. If you have not already done this, you will need to export it using:

    ```shell
    gpg --keyring secring.gpg --export-secret-keys > ~/.gnupg/secring.gpg
    ```

    This will prompt you for your user password.

1. Once  you have imported the gpg signing keys, ensure that you have signing and release credentials in your `~/.gradle/gradle.properties`. You can ask a Robolectric maintainer what the password and sonatype login is.

    ```sh
    signing.keyId=B408DBD5
    signing.password=********
    signing.secretKeyRingFile=/home/_____/.gnupg/secring.gpg
    systemProp.sonatype-login=********
    systemProp.sonatype-password=********
    ```

1. Ensure you have access to a GitHub personal access token. This is required to fetch all nativeruntime artifacts from GitHub's CI. Visit https://github.com/settings/tokens to generate one for releasing Robolectric.

1. Make sure you have a green build on `master`!

1. You may want to check if the `google` branch is ahead of the `master` branch and if there are any commits you would like to include in the release. Releases are performed from the `master` branch.

## Release
1. This step is not necessary for -alpha releases. If this is a regular release, ensure that a release branch has been created. For instance, for 4.2.x releases, ensure that the branch exists:

    ```sh
    git checkout master
    git pull
    git checkout -b robolectric-4.2.x
    ```
1. Update the version number. Edit `gradle.properties` to remove `-SNAPSHOT`. Version strings look like `4.2` or `4.2-alpha-1`.
1. Commit and tag the changes:

    ```sh
    versionNumber=___
    git commit -m "Bump version to $versionNumber."   
    ```

1. Visit https://github.com/robolectric/robolectric/actions/workflows/build_native_runtime.yml and find the most recent run that completed successfully in the `master` branch. Click on that run and record the run id (it is part of the URL, e.g. https://github.com/robolectric/robolectric/actions/runs/<run_id>).


1. Assemble all of the release artifacts:

    ```sh
    GITHUB_USER=<github user> GITHUB_TOKEN=<personal access token> NATIVERUNTIME_ACTION_RUN_ID=<run_id> ./gradlew clean assemble
    ```
1.  Run tests in your local workstation:
    ```sh
    ./gradlew test
    ```

1. Upload the artifacts
    ```sh
    ./gradlew publish
    ```

1. Log into [Sonatype](https://oss.sonatype.org/#stagingRepositories) and close the staging repository.

1. Use the staging repository URL to test the uploaded artifacts. Add this to your sample app's `repositories` section.

    ```
    maven {
        url "https://oss.sonatype.org/content/repositories/orgrobolectric-____"
    }
    ```

    Next, update the test dependencies to the new (staged) version. You may also want to run it on Mac M1 to ensure that the native runtime has built properly.

1. If everything has worked so far, tag the new version:
   
   ```sh
   git tag -a -m "Version $versionNumber" robolectric-$versionNumber
   git push origin master && git push origin robolectric-$versionNumber
   ```

1. Once you've confirmed that everything is ok, release the staging artifacts.

1. Wait for the new version to appear at [Maven Central](https://repo1.maven.org/maven2/org/robolectric/robolectric/).

1. Publish the GitHub release notes. Update the [mailing list](http://groups.google.com/group/robolectric) and [Twitter account](http://twitter.com/robolectric).

1. Update the version number for the next release. Edit `/gradle.properties` `thisVersion` to bump the version number and reinstate the `-SNAPSHOT` suffix.
1. Commit the new development version number:

   ```sh
   git commit -m "Bump version to <next version number>-SNAPSHOT."
   ```

1. Bump docs and related projects to point at the latest version:
    * Update [`README.md`](https://github.com/robolectric/robolectric/blob/master/README.md).
    * https://github.com/robolectric/robolectric.github.io/blob/master/_config.yml

## Updating docs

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

