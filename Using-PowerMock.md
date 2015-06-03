## Full working example

Looking for an example? Check out the `PowerMock` and `PowerMockAPI21` branches [here](https://github.com/WonderCsabo/deckard-gradle/tree/PowerMockAPI21).

## Steps to add `PowerMock` to a project which is using `Robolectric`

### Add the dependencies

Make sure to have these dependencies in addition to the standard `Robolectric` dependencies:

```groovy
testCompile "org.powermock:powermock-module-junit4:1.6.2"
testCompile "org.powermock:powermock-module-junit4-rule:1.6.2"
testCompile "org.powermock:powermock-api-mockito:1.6.2"
testCompile 'org.ogce:xpp3:1.1.6'
testCompile 'com.thoughtworks.xstream:xstream:1.4.2'
```

### Create the following class:
```java
package org.powermock.classloading; // this package is intended!

import com.thoughtworks.xstream.XStream;
import com.thoughtworks.xstream.io.xml.Xpp3Driver;

import org.powermock.classloading.spi.DeepClonerSPI;

public class DeepCloner implements DeepClonerSPI {
	private final XStream xStream;

	public DeepCloner(ClassLoader classLoader) {
		xStream = new XStream(null, null, new Xpp3Driver());
		xStream.omitField(ClassloaderExecutor.class, "classloader");
		xStream.setClassLoader(classLoader);
	}

	public <T> T clone(T objectToClone) {
		final String serialized = xStream.toXML(objectToClone);
		return (T) xStream.fromXML(serialized);
	}
}
```

This class is needed to work around issue [#1855](https://github.com/robolectric/robolectric/issues/1855).

### Finally, create your test class:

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

The [`@PowerMockRule`](https://code.google.com/p/powermock/wiki/PowerMockRule) is needed to start `PowerMock` without using it with the `@RunWith` annotation (we already use `RobolectricGradleTestRunner` for that). [`@PowerMockIgnore`](https://code.google.com/p/powermock/wiki/FAQ) is needed because we should not instrument the `Mockito` and `Robolectric` libraries themselves, also the Android classes are already instrumented by `Robolectric`.