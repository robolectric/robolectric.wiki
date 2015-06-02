Make sure to have these deps in addition to the standard Robolectric + PowerMock deps:

    testCompile 'org.ogce:xpp3:1.1.6'
    testCompile 'com.thoughtworks.xstream:xstream:1.4.2'
    // testCompile "org.powermock:powermock-classloading-xstream:1.6.2" // remove this dep

Create the following class:

    package org.powermock.classloading;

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