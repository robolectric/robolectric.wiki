Its possible to test `SharedPreferences` by getting a `SharedPreferences` object by invoking `Robolectric.application.getSharedPreferences` and doing any assertion on data read from the result object.

```
SharedPreferences mPrefs;
mPrefs = Robolectric.application.getSharedPreferences("my_prefs", Context.MODE_PRIVATE);
assertEquals("expected", mPrefs.getString("testKey", null));