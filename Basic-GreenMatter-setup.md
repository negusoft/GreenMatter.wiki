This document explains the steps to use GreenMatter on your project. Remember that this is only valid for projects with a minimum SDK version of 14 (Ice Cream Sandwich 4.0) or higher. 

**PLEASE NOTE: This library currently does not work on Android Marshmallow 6.0+ builds**

This example shows a basic setup, more advanced topics are discussed in other documents.

###  1. Add GreenMatter gradle dependency
GreenMatter is available on jCenter, so you can just add the dependency to your _build.gradle_ file:
```
dependencies {
    repositories {
        jcenter()
    }
    compile 'com.negusoft.greenmatter:GreenMatter:0.7-alpha'
}
```

###  2. Define a theme based on GreenMatter
Let your app theme extend the Theme.GreenMatter theme and set the appropriate attributes:
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="AppTheme" parent="Theme.GreenMatter">
        <item name="matColorPrimary">#ff516635</item>
        <item name="matColorPrimaryDark">#ff3f4f2b</item>
        <item name="matColorAccent">#ff4ac358</item>
    </style>
</resources>
```
Feel free to change the values with your colors.

###  3. Apply the theme in your Manifest
Simply apply the theme to your application like this:
```xml
    <application
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
    ...
    </application>
```

### 4. Extend MatActivity
You have to extend the MatActivity class in stead of activity. For example:
``` java
public class MyActivity extends MatActivity {
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.main);
	}
}
```
You have do this for EVERY ACTIVITY in your app.

You are now ready to run the app. Remember, you can simply change the theme attributes to change the colors.