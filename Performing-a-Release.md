1. Update the version number:

    ```
    mvn versions:set -D newVersion=<version number>
    ```

2. Commit and tag the changes:

    ```
    git commit -am "Bump version to <version number>."   
    git tag -a -m "Version <version number>" robolectric-<version number>
    ```

3. Perform the actual release build:

    ```
    ./scripts/deploy-release.sh
    ```

4. Update the version number for the next release:

   ```
   mvn versions:set -D newVersion <version number + 1>-SNAPSHOT
   ```

5. Double check that you have the release credentials in your settings.xml:

    ```
    <settings>
        <servers>
            <server>
                <id>sonatype-nexus-snapshots</id>
                <username>username</username>
                <password>password</password>
            </server>
            <server>
                <id>sonatype-nexus-staging</id>
                <username>username</username>
                <password>password</password>
            </server>
        </servers>
    </settings>
    ```

6. Log into Sonatype, close and release the staging repository.

7. Download the released Javadocs and check them into the `robolectric.github.io` repository.

8. Update the mailing list, Twitter account, and blog.

9. Sit back and have a beer.
