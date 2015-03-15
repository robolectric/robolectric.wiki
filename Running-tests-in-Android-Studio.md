# Running tests in Android Studio

### Setup
The unit test support added in Android Studio 1.1.0 makes it easier than ever to run Robolectric tests in your IDE. The easiest way to take advantage of this is to use the new `RobolectricGradleTestRunner` that was added in 3.0-SNAPSHOT. Simply apply it to your test and make sure that you supply an `applicationId` and `type` in your `@Config` annotation. For example:

    @RunWith(RobolectricGradleTestRunner.class)
    @Config(applicationId = BuildConfig.APPLICATION_ID, type = BuildConfig.BUILD_TYPE)
    public class FooTest {
    }

If your application makes use of flavors, you can supply the flavor name in the `@Config` annotation as well.

    @Config(flavor = BuildConfig.FLAVOR)

### Notes for Mac
If you are on a Mac, you will probably need to configure the default JUnit test runner configuration in order to work around a bug where IntelliJ / Android Studio does not set the working directory to the module being tested. This can be accomplished by editing the run configurations, `Defaults -> JUnit` and changing the working directory value to `$MODULE_DIR$`