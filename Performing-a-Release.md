1. Update the version number:

    ```
    mvn versions:set -D newVersion=<version number>
    ```

2. Commit and tag the changes:

    ```
    git commit -am "Bump version to <version number>."   
    git tag -a -m "Version <version number>" robolectric-<version number>
    ```

3. Double check that you have the release credentials in your settings.xml:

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

4. Perform the actual release build:

    ```
    ./scripts/deploy-release.sh
    ```

5. Update the version number for the next release:

   ```
   mvn versions:set -D newVersion=<version number + 1>-SNAPSHOT
   ```

6. Commit the new version number:

   ```
   git commit -am "Bump version to <version number + 1>."
   ```

7. Log into Sonatype and close the staging repository.

8. Use the staging repository URL to test the uploaded artifacts.

9. Once you've confirmed that everything is ok, release the staging artifacts.

10. Download the released Javadocs and check them into the `robolectric.github.io` repository.

11. Update the mailing list, Twitter account, and blog.

12. Sit back and have a beer.
