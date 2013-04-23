<hr />
<h1>
Introduction
</h1>
This tip is example to test android alert dialog. 
<h1>
Environment
</h1>
OS: linux <br/>
java: 1.7 <br />
IDE: eclipse <br />
robolectric 2.0 alpha 2
<h1>
Step 1. Create android application by eclipse
</h1>
    Application Name: a4
    Project name: a4
    Package: com.example.a4
<h1>
Step 2. Edit layout with a trigger button to test
</h1>
Edit layout activity_main.xml as following:
<pre>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    >

    <TextView
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="Click on Show Alert Dialog to show the Alert Dialog"
        />

     <Button
        android:id="@+id/button_show_alert_dialog"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:text="Show Alert Dialog" />

</LinearLayout>
</pre>

The simple layout help us test that when we touch button_show_alert_dialog button it will show the dialog.

<h1>
Step 3. Write java code - When we click on button_show_alert_dialog button, the dialog which have 2 button "Cancel" and "OK" appear. Functions of 2 button are "Ok" button for closing program and "CANCEL" button for closing dialog.
</h1>
Edit MainActivity.java
<pre>
package com.example.a4;

import android.app.Activity;
import android.app.AlertDialog;
import android.content.Context;
import android.content.DialogInterface;
import android.os.Bundle;
import android.view.Menu;
import android.view.View;
import android.widget.Button;

public class MainActivity extends Activity {
    final Context context = this;
    
    private Button button;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        button = (Button) findViewById(R.id.button_show_alert_dialog);
        
        button.setOnClickListener(new View.OnClickListener() {
            public void onClick(View v) {
                
                AlertDialog.Builder alert = new AlertDialog.Builder(context);
                alert.setTitle("Alert DIalog With EditText"); // Set Alert
                alert.setMessage("Enter your Name Here"); // Message here
                
                alert.setPositiveButton("OK",
                        new DialogInterface.OnClickListener() {
                            public void onClick(DialogInterface dialog,
                                    int whichButton) {
                                MainActivity.this.finish();
                                
                            }
                        });
                
                alert.setNegativeButton("CANCEL",
                        new DialogInterface.OnClickListener() {
                            public void onClick(DialogInterface dialog,
                                    int whichButton) {
                                dialog.cancel();
                            }
                        });
                AlertDialog alertDialog = alert.create();
                alertDialog.show();
            }
        });
    }
    
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        // Inflate the menu; this adds items to the action bar if it is present.
        getMenuInflater().inflate(R.menu.main, menu);
        return true;
    }
    
}
</pre>
After this step you can run to test app before write unit test.
<h1>
Step 4. Create a unit test
</h1>
Create test folder in root project path. <br />
Create package com.example.a4 in test folder. <br />
Create MainActivityTest class in this package. <br />
<pre>
package com.example.a4;

import static org.junit.Assert.assertEquals;

import org.junit.Assert;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import android.app.AlertDialog;
import android.app.Dialog;
import android.content.Context;
import android.webkit.WebView.FindListener;
import android.widget.Button;

import org.robolectric.Robolectric;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.shadows.ShadowAlertDialog;

@RunWith(RobolectricTestRunner.class)
public class MainActivityTest {
    MainActivity mainActivity;
    Context context = mainActivity;
    Button button;

    @Before
    public void setup(){
        mainActivity = new MainActivity();
        mainActivity.onCreate(null);
        button = (Button) mainActivity.findViewById(R.id.button_show_alert_dialog);

    }

    @Test
    public void pressingButtonShouldShowDialog() throws Exception{
        button.performClick();

        AlertDialog alertDialog = ShadowAlertDialog.getLatestAlertDialog();
        ShadowAlertDialog shadowAlertDialog = Robolectric.shadowOf(alertDialog);

        assertEquals("Result", shadowAlertDialog.getTitle(), "Alert DIalog With EditText");
        assertEquals("Result", shadowAlertDialog.getMessage(), "Enter your Name Here");

    }

    @Test
    public void pressingOkButton() throws Exception{
        button.performClick();
        AlertDialog alertDialog = ShadowAlertDialog.getLatestAlertDialog();
        Button okButton = alertDialog.getButton(Dialog.BUTTON_POSITIVE);

        okButton.performClick();
        Assert.assertTrue(mainActivity.isFinishing());
    }

    @Test
    public void pressingCancelButton() throws Exception{
        button.performClick();
        AlertDialog alertDialog = ShadowAlertDialog.getLatestAlertDialog();
        Button cancelButton = alertDialog.getButton(Dialog.BUTTON_NEGATIVE);

        cancelButton.performClick();
        Assert.assertFalse(alertDialog.isShowing());
    }
}
</pre>
<h1>
Step 5. Configuration and run
</h1>
 - Configurate build path
   - Right click a4 project
   - Select "Refesh"
   - Right click a4
   - Select "Build Path" => "Configure Build Path..."
   - Add JUnit library on library tab
   - Add robolectric-X.X.X-jar-with-dependencies.jar (remember! - using dependencies for this tutor)
   - Add android.jar from <your android install directory>/platforms/android-17/android.jar
   - Add maps.jar from <your android install directory>/add-ons/addon_google_apis_google_inc_17/libs/maps.jar
 - Configurate and run test unit
   - Go to "Run" => "Run Configuration"  
   - Double click "JUnit" (not "Android JUnit Test")
   - Name: a4-test
   - Select the "Run all tests in the selected project, package or source folder:" radio button
   - Click the "Search" button
   - Select "a4"
   - TestRunner: JUnit 4
   - Click on the link "Multiple launchers available Select one…" at the bottom of the dialog
   - Check the “Use configuration specific settings” box
   - Select "Eclipse JUnit Launcher"
   - Click "OK"
   - Click "Run"

<h1>
Source code
</h1>
https://github.com/tyanhly/a4.git