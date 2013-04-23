<hr />
<h1>
Introduction
</h1>
This tip show you an example for testing services.
<h1>
Environment
</h1>
OS: linux
java: 1.7
IDE: eclipse
robolectric 2.0 alpha 2
<h1>
Step 1. Create android application by eclipse
</h1>
    Application Name a2
    Project name a2
    Package: com.example.a2
<h1>
<hr />
<h1>1. Create android service project to test</h1>
See http://marakana.com/forums/android/examples/60.html for this example

<h1>
Step 2. Create test unit for service
</h1>
Create test folder in root project path. <br />
Create package com.example.a2 in test folder. <br />
Create MainActivityTest class in this package. <br />
<pre>
package com.example.a2;
import org.junit.Assert;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.Robolectric;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.shadows.ShadowActivity;
import org.robolectric.shadows.ShadowIntent;

import android.content.Intent;
import android.widget.Button;

@RunWith(RobolectricTestRunner.class)
public class MainActivityTest {
    MainActivity mainActivity;
    Button btnStart;
    Button btnStop;
    @Before
    public void setup(){
        mainActivity = new MainActivity();
        mainActivity.onCreate(null);
        btnStart = (Button) mainActivity.findViewById(R.id.buttonStart);
        btnStop = (Button) mainActivity.findViewById(R.id.buttonStop);
    }

    @Test
    public void testStart(){
        btnStart.performClick();
        ShadowActivity sa = Robolectric.shadowOf(mainActivity);
        Intent intent = sa.getNextStartedService();
        ShadowIntent si = Robolectric.shadowOf(intent);
        Assert.assertSame(si.getComponent().getClassName(), MyService.class.getName());
    }

    @Test
    public void testStop(){
        btnStart.performClick();
        btnStop.performClick();
        ShadowActivity sa = Robolectric.shadowOf(mainActivity);
        Intent intent = sa.getNextStoppedService();
        ShadowIntent si = Robolectric.shadowOf(intent);
        Assert.assertEquals(si.getComponent().getClassName(), MyService.class.getName());
    }
}
</pre>
<h1>
Step 5. Configuration and run
</h1>
 - Configurate build path
   - Right click a2 project
   - Select "Refesh"
   - Right click a2
   - Select "Build Path" => "Configure Build Path..."
   - Add JUnit library on library tab
   - Add robolectric-X.X.X-jar-with-dependencies.jar (remember! - using dependencies for this tutor)
   - Add android.jar from <your android install directory>/platforms/android-17/android.jar
   - Add maps.jar from <your android install directory>/add-ons/addon_google_apis_google_inc_17/libs/maps.jar
 - Configurate and run test unit
   - Go to "Run" => "Run Configuration"  
   - Double click "JUnit" (not "Android JUnit Test")
   - Name: a2-test
   - Select the "Run all tests in the selected project, package or source folder:" radio button
   - Click the "Search" button
   - Select "a2"
   - TestRunner: JUnit 4
   - Click on the link "Multiple launchers available Select one…" at the bottom of the dialog
   - Check the “Use configuration specific settings” box
   - Select "Eclipse JUnit Launcher"
   - Click "OK"
   - Click "Run"
