## Full working example

Looking for an example? Check out the [`PowerMock`](https://github.com/WonderCsabo/deckard-gradle/tree/PowerMock) branch.

## Steps to add `PowerMock` to a project which is using `Robolectric`

### Add the dependencies

Make sure to have these dependencies in addition to the standard `Robolectric` dependencies:

```groovy
testCompile "org.powermock:powermock-module-junit4:1.6.2"
testCompile "org.powermock:powermock-module-junit4-rule:1.6.2"
testCompile "org.powermock:powermock-api-mockito:1.6.2"
testCompile "org.powermock:powermock-classloading-xstream:1.6.2"
```

### Create your test class:

```java
@RunWith(RobolectricGradleTestRunner.class)
@Config(constants = BuildConfig.class, sdk = 21)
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

The [`PowerMockRule`](https://github.com/jayway/powermock/wiki/PowerMockRule) is needed to start `PowerMock` without using it with the `@RunWith` annotation (we already use `RobolectricGradleTestRunner` for that). [`@PowerMockIgnore`](https://code.google.com/p/powermock/wiki/FAQ) is needed because we should not instrument the `Mockito` and `Robolectric` libraries themselves, also the Android classes are already instrumented by `Robolectric`.

Known issue: when you use Mockito.spy() , you will get a java.lang.IllegalAccessError exception