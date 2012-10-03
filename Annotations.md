## Overview

Robolectric provides several annotations in the `com.xtremelabs.robolectric.annotation` package that the `RobolectricTestRunner` honors. 

## Constants

`@WithConstantInt` and `@WithConstantString` allow you to temporarily redefine a `final static` constant for a single test case or entire suite.  These annotations will cause the test runner to redefine the field for the duration of the test and reset it to the original value at the end.  This is useful when you have code conditional based on `android.os.Build` values.

	@Test
	@WithConstantInt( classWithField=Build.VERSION.class, fieldName="SDK_INT", newValue=14 )
	@WithConstantString( classWithField=Build.class, fieldName="MANUFACTURER", newValue="Amazon" )
	public void testSupportedOnKindleFireOriginal() {
		// ...
	}

	@Test
	@WithConstantInt( classWithField=Build.VERSION.class, fieldName="SDK_INT", newValue=15 )
	@WithConstantString( classWithField=Build.class, fieldName="MANUFACTURER", newValue="Amazon" )
	public void testUnsupportedOnKindleFireHD() {
		// ...
	}

### Limitations

   Java 6 only allows a single annotation of each type on a method or class.  The solution for this will be to implement compound annotations, as described on [Stack Overflow]( http://stackoverflow.com/questions/1554112/multiple-annotations-of-the-same-type-on-one-element).  

## Internationalization

### Localized Strings

The `@Values` annotation causes the test runner to load localized strings for the requested locale.  This can be useful if you want to exercise interpolation or other things across a variety of locales.

	@Test
	@Values( locale="es" )
	public void testSpanishInterpolation() {
		testInterpolation();
	}
    
	@Test
	@Values( locale="fr" )
	public void testFrenchInterpolation() {
		testInterpolation();
	}

### Limitations

This effectively reloads all resources and can be a bit of a memory hog as your app and language set grow.

## Internationalization Strict Mode

`@EnableStrictI18n` and `@DisableStrictI18n` allow you to toggle StrictI8N mode on and off.  You can learn more about this feature at [Using Robolectric to Validate Android Internationalization](http://digitaldumptruck.jotabout.com/?p=828)

	@RunWith(RobolectricTestRunner.class)
	@EnableStrictI18n
	public class SeekBarPreferenceTest {

		@Test
		public void testStrict() {
			// ...
		}

		@Test
		@DisableStrictI18n
		public void testRawDataFromServer() {
			// ...
		}

	}
	
