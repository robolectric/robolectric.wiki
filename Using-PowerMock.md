**NOTE:** PowerMock integration is currently broken, but will be fixed with Robolectric 3.3.

## Full working example

Looking for an example? Check out the [`PowerMock`](https://github.com/WonderCsabo/deckard-gradle/tree/PowerMock) branch.

## Steps to add `PowerMock` to a project which is using `Robolectric`

### Add the dependencies

Make sure to have these dependencies in addition to the standard `Robolectric` dependencies:

```groovy
testCompile "org.powermock:powermock-module-junit4:1.6.4"
testCompile "org.powermock:powermock-module-junit4-rule:1.6.4"
testCompile "org.powermock:powermock-api-mockito:1.6.4"
testCompile "org.powermock:powermock-classloading-xstream:1.6.4"
```

### Create your test class:

```java
@RunWith(RobolectricTestRunner.class)
@Config(constants = BuildConfig.class)
@PowerMockIgnore({ "org.mockito.*", "org.robolectric.*", "android.*" })
@PrepareForTest(Static.class)
public class DeckardActivityTest {

    @Rule
    public PowerMockRule rule = new PowerMockRule();

    @Test
    public void testStaticMocking() {
        PowerMockito.mockStatic(Static.class);
        Mockito.when(Static.staticMethod()).thenReturn("hello mock");

        assertTrue(Static.staticMethod().equals("hello mock"));
    }
}
```

The [`PowerMockRule`](https://github.com/jayway/powermock/wiki/PowerMockRule) is needed to start `PowerMock` without using it with the `@RunWith` annotation (we already use `RobolectricTestRunner` for that). [`@PowerMockIgnore`](https://code.google.com/p/powermock/wiki/FAQ) is needed because we should not instrument the `Mockito` and `Robolectric` libraries themselves; also the Android classes are already instrumented by `Robolectric`.

If you have a problem with above approach, you can try following.
Extend following class to create your Robolectric test. [This project](https://github.com/Karumi/HeaderRecyclerView/tree/1.1.0/library/src/test/java/com/karumi/headerrecyclerview) uses following configurations.

```java
    import org.junit.runner.RunWith;
    import org.powermock.core.classloader.annotations.PowerMockIgnore;
    import org.powermock.modules.junit4.PowerMockRunner;
    import org.powermock.modules.junit4.PowerMockRunnerDelegate;
    import org.robolectric.RobolectricTestRunner;
    import org.robolectric.annotation.Config;
    
    
    /**
     * Base class extended by every Robolectric test in this project.
     * <p/>
     * You can use Powermock together with Robolectric.
     */
    @RunWith(PowerMockRunner.class)
    @PowerMockRunnerDelegate(RobolectricTestRunner.class)
    @Config(constants = BuildConfig.class,
            sdk = 21)
    @PowerMockIgnore({"org.mockito.*", "org.robolectric.*", "android.*"})
    public abstract class RobolectricTest {
    
    }
```

Do remember to use Powermock version of Mockito api, or you will get strange errors.

```java
    import static org.powermock.api.mockito.PowerMockito.mock;
    import static org.powermock.api.mockito.PowerMockito.spy;
    import static org.powermock.api.mockito.PowerMockito.when;
```