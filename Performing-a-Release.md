1. Update the version number. Edit `gradle.properties` `version` to remove `-SNAPSHOT`. Update `README.md`.

2. Commit and tag the changes:

    ```
    git commit -am "Bump version to <version number>."   
    git tag -a -m "Version <version number>" robolectric-<version number>
    git push --tags
    ```

3. Ensure you have imported the gpg signing keys, and you have signing and release credentials in your `~/.gradle/gradle.properties`:

    ```
    signing.keyId=B408DBD5
    signing.password=********
    signing.secretKeyRingFile=/home/_____/.gnupg/secring.gpg
    systemProp.sonatype-login=********
    systemProp.sonatype-password=********
    ```

4. Perform the actual release build:

    ```
    ./gradlew clean test upload
    ```

5. Update the version number for the next release. Edit `gradle.properties` `version` to bump the version number and reinstate the `-SNAPSHOT` suffix.

6. Commit the new development version number:

   ```
   git commit -am "Bump version to <version number + 1>-SNAPSHOT."
   ```

7. Log into Sonatype and close the staging repository.

8. Use the staging repository URL to test the uploaded artifacts.

9. Once you've confirmed that everything is ok, release the staging artifacts.

10. Download the released Javadocs and check them into the `robolectric.github.io` repository.

11. Bump related projects to use the latest version:
    * https://github.com/robolectric/deckard/blob/master/build.gradle

12. Update the mailing list, Twitter account, and blog.

13. Sit back and have a beer.
