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

1. Once you have imported the gpg signing keys, ensure that you have signing and release credentials in your `~/.gradle/gradle.properties`. You can ask a Robolectric maintainer what the password and sonatype login is.

    ```sh
    signing.keyId=B408DBD5
    signing.password=********
    signing.secretKeyRingFile=/home/_____/.gnupg/secring.gpg
    systemProp.sonatype-login=********
    systemProp.sonatype-password=********
    ```

1. You may want to check if the `google` branch is ahead of the `master` branch and if there are any commits you would like to include in the release. Releases are performed from the `master` branch.

## Release

> [!IMPORTANT]
> None of these instructions require a force-push. If you find yourself needing a force push, something went wrong, and you should reset and start over.

> [!IMPORTANT]
> Never release anything (to either MavenCentral or the `git push` commands) until the release has been validated using the MavenCentral staging repository.

1. Ensure that you are on the latest `master` branch of the GitHub repository.

   ```sh
   git fetch origin
   git checkout master
   git pull
   ```

   If there are errors, it usually means you have extra commits in the `master` branch, and you should either save those commits in a new branch, or do `git checkout master && git reset --hard origin/master`.


1. Ensure that a release branch has been created. For instance, for 4.2.x releases, ensure that the branch exists:

    ```sh
    git checkout -b robolectric-4.2.x
    ```

1. If the release branch already exists, ensure that it is updated to the latest version

    ```sh
    git checkout robolectric-4.2.x
    git pull
    ```

   If there are errors, it usually means you have extra commits in the release branch, and you should either save those commits in a new branch, or do e.g. `git checkout robolectric-4.2.x && git reset --hard origin/robolectric-4.2.x`.

1. Update the version number. Edit `gradle.properties` to remove `-SNAPSHOT`. Version strings look like `4.2` or `4.2-beta-1`.
1. Commit and tag the changes:

    ```sh
    versionNumber=___
    git add gradle.properties
    git commit -m "Bump version to $versionNumber."
    ```


1. Assemble all of the release artifacts:

    ```sh
    ./gradlew clean assemble
    ```
1.  Run tests in your local workstation:
    ```sh
    ./gradlew test --parallel -Dorg.gradle.workers.max=4 -Drobolectric.alwaysIncludeVariantMarkersInTestName=true
    ```

1. Upload the artifacts
    ```sh
    ./gradlew publish
    ```

1. Upload the artifacts from the staging area to Central Portal:

    Print the auth token. It should start with `ZFN...`
    ```sh
    echo $(grep 'systemProp.sonatype-login' ~/.gradle/gradle.properties | cut -d'=' -f2):$(grep 'systemProp.sonatype-password' ~/.gradle/gradle.properties | cut -d'=' -f2) | base64
    ```

    Next, list the repository in the staging area, and note the `key`:
    ```sh
    curl -X GET -H "Authorization: Bearer <auth-token>" https://ossrh-staging-api.central.sonatype.com/manual/search/repositories
    ```

    Finally, upload the artifacts:
    ```sh
    curl -X POST -H "Authorization: Bearer <auth-token>" "https://ossrh-staging-api.central.sonatype.com/manual/upload/repository/<key>"
    ```

1. Log into [Central Portal](https://central.sonatype.com/) and ensure that the repositories are validated.

1. Use the staging repository URL to test the uploaded artifacts. Add this to your sample app's `repositories` section.

    Kotlin code:
    ```kt
    import java.util.Base64

    maven {
      name = "MavenCentralStaging"
      url = uri("https://central.sonatype.com/api/v1/publisher/deployments/download/")

      credentials(HttpHeaderCredentials::class) {
        name = "Authorization"
        val user = System.getProperty("sonatype-login") ?: error("System property 'sonatype-login' is not set.")
        val pass = System.getProperty("sonatype-password") ?: error("System property 'sonatype-password' is not set.")
        // Encode credentials for Basic Authentication
        val encodedCredentials = Base64.getEncoder().encodeToString("$user:$pass".toByteArray())
        value = "Basic $encodedCredentials"
      }

      authentication {
        create<HttpHeaderAuthentication>("header")
      }
    }
    ```

    Groovy code:
    ```groovy
    maven {
        name = "MavenCentralStaging"
        url = "https://central.sonatype.com/api/v1/publisher/deployments/download/"

        credentials(HttpHeaderCredentials) {
            name = "Authorization"
            def user = System.getProperty("sonatype-login")
            def pass = System.getProperty("sonatype-password")
            def encodedCredentials = Base64.getEncoder().encodeToString("${user}:${pass}".getBytes())
            value = "Basic ${encodedCredentials}"
        }

        authentication {
            header(HttpHeaderAuthentication)
        }
    }
    ```

1. Go to a sample Android app that contains a Robolectric test. Update the test dependencies to the new (staged) version. Validate that the release has the expected functionality. For instance, if the release supports a new SDK level, ensure that a test can run on that new SDK level. 
    > [!IMPORTANT]
    > It is also important to verify that native functionality (e.g. SQLite and graphics) work on both Linux x86_64 and Mac M1.


1. If everything has worked so far, it's time to actually release the artifacts!

    * Push the commits to the release branch

      ```sh
       git push origin robolectric-4.2.x
       ```
       > [!IMPORTANT]
       > If you encounter an error here, it means your release branch is outdated or contains extra commits. Reset and start over.

    * Tag the new version and push the tag

       ```sh
       git tag -a -m "Version $versionNumber" robolectric-$versionNumber
       git push origin robolectric-$versionNumber
       ```

     * Release the staging artifacts to MavenCentral.

1. Wait for the new version to appear at [Maven Central](https://repo1.maven.org/maven2/org/robolectric/robolectric/).

1. Publish the GitHub release notes. Update the [mailing list](http://groups.google.com/group/robolectric) and [Twitter account](http://twitter.com/robolectric).

1. Switch to the `master` branch. Ensure that the version number is bumped and contains the `-SNAPSHOT` suffix.
1. If it is not, commit the new development version number:

   ```sh
   git commit -m "Bump version to <next version number>-SNAPSHOT."
   ```

1. Bump docs and related projects to point at the latest version:
    * Update [`README.md`](https://github.com/robolectric/robolectric/blob/master/README.md).
    * https://github.com/robolectric/robolectric.github.io/blob/master/mkdocs.yml

## Update docs

1. Assemble and aggregate the Javadocs:
    ```sh
   ./gradlew clean aggregateDocs
    ```

1. Add the updated Javadocs and jsondoc to the [`robolectric.github.io`](https://github.com/robolectric/robolectric.github.io) repository:
    ```sh
    docRepo=../robolectric.github.io
    docVersion=<robolectric_version> # Replace with the new version
    mv build/docs/javadoc $docRepo/docs/javadoc/$docVersion
    ```

1. Update `robolectric.github.io`'s [`mkdocs.yml`](https://github.com/robolectric/robolectric.github.io/blob/master/mkdocs.yml):
    * Update `extra.robolectric.version` to the new version.
    * Add a new entry to `nav.Resources.Javadoc` for the new version.

1. `ln -sfn $docVersion docs/javadoc/latest`
